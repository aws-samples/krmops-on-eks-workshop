# Web verification (controllers, Kinds, adoption keys, consolidation, drift)

## Contents
1. Division of labour — live cluster vs web vs contract
2. Procedure: contract-first lookup
3. Controller and Kind existence (Phase 1)
4. Consolidation, adoption keys, version drift
5. CRD field schema and KRO syntax (Phases 2–3)
6. Failure handling
7. External URL patterns

## Purpose / when to run
Before migration (pre-migration, Phase 1) for every TF type whose Kind, adoption key or
consolidation is not already settled by `references/authoring-contract.json` or the live CRDs.
Local catalogs (`controllers-catalog.md`, `aws-to-ack-mappings.md`) are convenience snapshots and
can be stale; never mark a type "no ACK equivalent" from them alone.

## 1. Division of labour

| Question | Authoritative source |
|---|---|
| Is the Kind installed? | live cluster (`cluster.ack_crds`) |
| Spec fields, required set, immutability, status shape | live cluster (`references/crd-field-enumeration.md`) |
| `adoption-fields` lookup keys and their casing | 1st `authoring-contract.json` → `adoption_fields_by_kind`; only if absent: controller source `pkg/resource/<r>/resource.go` → `PopulateResourceFromAnnotation` (`fields["…"]`), corroborated by `test/e2e/tests/test_<r>.py` → `ADOPTION_FIELDS` |
| Is a TF type consolidated into a parent Kind? | `consolidation_rules`; else controller `helm/crds` filenames + `pkg/resource/` listing |
| Does a field exist upstream but not on this cluster? | compare upstream CRD with `cluster.ack_crds` (version drift) |

Two facts invisible to a live CRD and the reason the web half matters: IAM Policy is adoptable
only by `arn` (GetPolicy has no name lookup, so `{"name":…}` stays NotFound); Secrets Manager
`Secret.spec.recoveryWindowInDays` exists upstream (≥ v1.6.0) but not on older controllers.

## 2. Procedure: contract-first lookup
```bash
python3 - <<'PY'
import json
c = json.load(open('references/authoring-contract.json'))['adoption_fields_by_kind']
need = ["rds.services.k8s.aws/DBInstance", "iam.services.k8s.aws/Role"]   # <group>/<Kind> for every adoptable type
hit = [k for k in need if k in c]; miss = [k for k in need if k not in c]
print("IN CONTRACT:"); [print("  ", k, "->", c[k]) for k in hit]
print("WEB-VERIFY:");  [print("  ", k) for k in miss]
PY
```
Expected: every Kind lands in one list. If `WEB-VERIFY` is empty, state "no web verification
needed — all keys from contract" in the Phase 1 Decision_Summary. The contract's lookup keys are
stable controller-API facts; if an adopted CR later sits in `NotFound` or reports
`required field missing`, re-verify that Kind and correct the contract once.

The contract does not replace the live-CRD read (installed Kinds, required/immutable fields,
tag shape) or consolidation checks for TF types absent from `consolidation_rules`.

## 3. Controller and Kind existence
For every discovered TF type — listed locally or not:
1. Derive the service from the TF prefix (`aws_lambda_*` → `lambda`); try variations.
2. Find the repo: `https://github.com/aws-controllers-k8s/<service>-controller`, or search
   `aws-controllers-k8s <service>-controller`; for v1/v2 services check both
   (`apigateway-controller`, `apigatewayv2-controller`).
3. Fetch `.../tree/main/helm/crds` once per service: filenames list every Kind
   (`apigateway.services.k8s.aws_restapis.yaml` → `RestAPI`). Group TF types by service so each
   repo is read once; consolidation is only visible with the whole service in view.
4. Trust the web over a local "no equivalent"/"Alpha" note. Only after all strategies fail,
   mark the type unsupported. A Kind upstream but not installed → unsupported on this cluster.
5. Conflicting answers for the same TF type → escalate at the Phase 1 checkpoint.

| TF prefix | Wrong guess | Correct controller |
|---|---|---|
| `aws_api_gateway_*` | "no controller" | `apigateway-controller` |
| `aws_apigatewayv2_*` | same as above | `apigatewayv2-controller` |
| `aws_db_*` | `db-controller` | `rds-controller` |
| `aws_lb_*` / `aws_alb_*` | `lb-controller` | `elbv2-controller` |
| `aws_cloudwatch_log_*` | `cloudwatch-controller` | `cloudwatchlogs-controller` |
| `aws_sfn_*` | `stepfunctions-controller` | `sfn-controller` |

## 4. Consolidation, adoption keys, version drift
- **Consolidation stop line:** the `helm/crds` filenames plus the `pkg/resource/` package list
  answer "does X fold into a parent?". Neither has a match → it consolidates; report the parent
  field path with casing from `apis/v1alpha1/types.go`. Status-only lookalikes exist (a
  `SecurityGroupRule` Go type is read-only `SecurityGroup.status.rules[]`, not a Kind).
- **Destructive reconcile is not a research question.** A controller sync path that deletes
  live-minus-desired (detach, revoke, untag) is only half a destructive claim; it also needs
  something that persistently presents the field as empty desired state. Neither
  `adoption-policy: adopt` (spec backfill) nor KRO (server-side apply never claims unmentioned
  fields) does — see `authoring-contract.json` → `rgd_template_rules.omission_is_not_destructive`.
  Enumerate tags and consolidated children anyway; do not report omission as destructive.
- **Version drift, bounded:** read the installed versions first —
  ```bash
  aws eks list-capabilities --cluster-name <cluster> --region <region>      # EKS managed capabilities
  kubectl get deploy -A -o jsonpath='{range .items[*]}{.metadata.name}{"="}{.spec.template.spec.containers[*].image}{"\n"}{end}' | grep -i controller
  ```
  then ask only "is any field I will write absent from `cluster.ack_crds` but present
  upstream?". If yes, omit it (strict field validation rejects it; other validation levels drop it) and name the version that adds it. Do not
  bisect release tags to date a mechanism the installed version already clears.

## 5. CRD field schema and KRO syntax
- Field schema: the `helm/crds` YAML
  (`https://raw.githubusercontent.com/aws-controllers-k8s/<service>-controller/main/helm/crds/<group>_<plural>.yaml`)
  or `https://aws-controllers-k8s.github.io/community/reference/<service>/v1alpha1/<kind>/`. This is
  tier 1, step 3 of the evidence chain in `references/crd-field-enumeration.md` (after the live CRD and
  `references/offline-crd-snapshot.json`); record what it gave as "upstream main, installed
  version may differ". ACK names follow AWS SDK Go camelCase, not Terraform snake_case;
  nesting differs (Lambda code lives under `spec.code.s3Bucket`/`s3Key`, not `source_code_hash`);
  prefer `*Ref` fields (`roleRef`) for in-namespace ACK references. The live CRD wins.
- KRO: verify `forEach`, `omit()` and other version-dependent primitives and CEL optional
  patterns (`?`, `.orValue()`) at `https://kro.run/docs/concepts/rgd/`.

## 6. Failure handling
- No result for a CRD schema → fall back to the service's AWS API reference as a hint
  (`CreateFunction` → Lambda `Function` spec); a name it suggests is written only once the live
  or upstream CRD confirms it, otherwise omit and list (tier 3 of the evidence chain).
- Web name differs from a local reference → use the verified name and note the discrepancy.
- Network unavailable — including a fetch refused by the environment's tool policy, recorded as
  `blocked` so the operator re-runs it elsewhere (no retries with other tools) → proceed with
  local references only (tiers 1–2 of the evidence chain in
  `references/crd-field-enumeration.md`: live CRD, shipped snapshots and examples) and mark each
  resource whose field names come from examples or other local references (snapshot Kinds were
  read upstream and need only the §8 version note) "field names not web-verified" — a `# VERIFY: field names not web-verified`
  comment on files of ~2 KB or more, otherwise the same text in the `rekoncile.io/tf-attributes`
  annotation (comment budget) — and list it in MIGRATION-NOTES §8. A field no local reference
  shows is omitted, listed under "Unsupported TF attributes" with its candidate name in §8, and
  raised under Needs Attention (the CR may be non-functional until verified).

## 7. External URL patterns
| Need | URL pattern |
|---|---|
| ACK API reference | `https://aws-controllers-k8s.github.io/community/reference/<service>/v1alpha1/<kind>/` |
| ACK examples | `https://github.com/aws-controllers-k8s/<service>-controller/tree/main/test/e2e/resources` |
| ACK CRD schemas | `https://github.com/aws-controllers-k8s/<service>-controller/tree/main/helm/crds` |
| ACK docs | `https://aws-controllers-k8s.github.io/docs/` |
| KRO AWS examples | `https://github.com/kubernetes-sigs/kro/tree/main/examples/aws` |
| KRO docs | `https://kro.run/docs` |

## Verification
Every TF type in `migrate-set.json` has a recorded Kind, parent consolidation, or unsupported
reason, and every adoptable Kind has a lookup key from the contract or a cited controller file.
