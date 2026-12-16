# CRD field enumeration (live CRD read and the offline evidence chain)

## Purpose
Establish, per ACK Kind, which spec fields exist, which are required, which are immutable and
what the status shape is — the live cluster is authoritative for all four. Terraform
attributes and AWS SDK parameters are a different set from CRD fields. Whether the API server
reports an unknown field depends on the field-validation level: `Strict` rejects the request,
`Warn` (the server default) accepts it with a warning, `Ignore` drops the field silently; kubectl
selects the level with `--validate` (current default `strict`). So always pass
`--validate=strict` to a dry-run AND compare spec keys with the CRD schema explicitly
(`references/validate-all.md`). Inside an RGD template kro fails with
`schema not found for field <name>`.

## When to run
Before migration (pre-migration), at the end of Phase 1 once the Kind list is known; consult
the saved file before writing each CR (Phase 2) and each RGD template (Phase 3).

## Preconditions
- Preflight reported `CLUSTER_OK`. Otherwise use the evidence chain below (offline-crd-snapshot.json gives plurals for the Kinds it covers).
- CRD names known: `<plural>.<group>` from `migrate-set.json` → `cluster.ack_crds[].plural`/`group`
  (never pluralize by hand while a cluster is reachable; offline fallback: the Known CRD Plurals
  table in `references/ack/aws-to-ack-mappings.md`, marked unverified).

## Procedure
1. Read every needed CRD in ONE call and keep the file (each kubectl start-up is costly and
   one `-o json` pass carries spec, required, validations and status together):
   ```bash
   kubectl get crd \
     dbinstances.rds.services.k8s.aws \
     secrets.secretsmanager.services.k8s.aws \
     roles.iam.services.k8s.aws \
     policies.iam.services.k8s.aws \
     podidentityassociations.eks.services.k8s.aws \
     -o json > /tmp/crds.json
   ```
   Expected: exit 0. A `NotFound` names a CRD that is not installed → that TF type is
   unsupported on this cluster (record it) or needs web verification.
2. Parse it:
```bash
python3 - /tmp/crds.json <<'PY'
import sys, json
for c in json.load(open(sys.argv[1]))["items"]:
    v = next((v for v in c["spec"]["versions"] if v.get("storage")), c["spec"]["versions"][0])
    props = v["schema"]["openAPIV3Schema"]["properties"]
    spec, status = props["spec"], props.get("status", {})
    p = spec.get("properties", {})
    print("==", c["spec"]["names"]["kind"], v["name"])
    print("  required :", spec.get("required", []))
    print("  immutable:", [k for k in p if p[k].get("x-kubernetes-validations")])
    print("  spec     :", sorted(p))
    print("  status   :", sorted(status.get("properties", {})))
PY
```
3. Answer later "is field X on Kind Y?" questions from `/tmp/crds.json`, not with new
   round trips. Nested fields: drill into `p[<field>]["properties"]`.
4. Single-Kind variant (when only one CRD changed):
   ```bash
   kubectl get crd <plural>.<group> \
     -o jsonpath='{.spec.versions[0].schema.openAPIV3Schema.properties.spec.properties}' \
     | python3 -c "import sys,json; print(sorted(json.load(sys.stdin)))"
   ```
   `versions[0]` is right for single-version ACK CRDs; otherwise pick the `storage: true` version.
5. Dry-run in bulk: pass a directory or repeated `-f` flags to one
   `kubectl apply --dry-run=server --validate=strict` instead of one call per file.

## Evidence chain for CRD field names (no cluster)
Take each field NAME from the first tier that settles it (binding rule:
`authoring-contract.json` → `pre_write_crd_field_check.offline_rule`). Never guess a CRD field
name by transforming a Terraform attribute name (`aws_internet_gateway` `vpc_id` is `spec.vpc`,
not `vpcID`); use this chain instead.

**Tier 1 — authoritative, written.**
1. **Live CRD** (`/tmp/crds.json`, above) — whenever a cluster is reachable; it overrides the rest.
2. **Shipped snapshots** — `references/offline-crd-snapshot.json` (per-Kind plural, required,
   immutable, spec fields with types, status fields and source URL, read from the upstream
   main-branch `helm/crds` YAML: lambda `Function`/`EventSourceMapping`, sqs `Queue`,
   secretsmanager `Secret`, sns `Topic`, ec2 `VPC`/`Subnet`/`InternetGateway`/`NATGateway`/
   `RouteTable`/`SecurityGroup`/`ElasticIPAddress`, iam `Role`/`Policy`, rds `DBSubnetGroup`,
   cloudwatchlogs `LogGroup` — open the file for the current list); the contract's
   `verified_nested_shapes`, `known_openapi_required_by_kind`, `known_absent_fields` and
   `known_immutable_fields`. **Fields listed in the snapshot ARE written** when the Terraform
   input sets them — a Lambda Function keeps `handler`, `runtime`, `role`, `memorySize`,
   `timeout`, `environment.variables`; a Queue keeps `redrivePolicy`, `visibilityTimeout`; an
   InternetGateway attaches with `vpc` (not `vpcID`) and takes `tags`; a NATGateway takes
   `allocationID` and `subnetID`; a LogGroup takes `retentionDays` (not `retentionInDays`). Mind
   the types: integers are bare numbers, every SQS Queue attribute is a string
   (`visibilityTimeout: "30"`), LogGroup and Lambda tags are maps. A `"partial": true` Kind
   confirms only the listed fields; its other fields continue down the chain. Snapshot Kinds
   need only the §8 version note.
3. **Upstream CRD, when the network is reachable** — read
   `https://raw.githubusercontent.com/aws-controllers-k8s/<service>-controller/main/helm/crds/<group>_<plural>.yaml`
   (e.g. `.../ec2-controller/main/helm/crds/ec2.services.k8s.aws_internetgateways.yaml`) once per
   Kind, take spec `properties`, `required` and `x-kubernetes-validations`, and record the Kind in
   MIGRATION-NOTES §8 as "upstream main, installed version may differ". This is the web
   verification the skill requires before writing fields of a Kind steps 1–2 do not cover. A
   fetch refused by the environment's tool policy counts as "network unreachable": record the
   step as `blocked` (so the operator re-runs it elsewhere) and do not retry it with other tools.

**Tier 2 — written, marked unverified.** A field name shown in a shipped example code block
(`references/ack/*/examples.md`, `references/kro/*/examples.md` — examples supply names, never
values), a field shape confirmed on sibling Kinds of the same controller (ec2 `tags`
`[{key, value}]` is CRD-read on VPC, Subnet, NATGateway, RouteTable, SecurityGroup,
InternetGateway and ElasticIPAddress, so it applies to another ec2 Kind with no snapshot), and the
skill-mandated nested shapes below. Write it, mark it unverified (a `# VERIFY` comment on files of
~2 KB or more, else the `rekoncile.io/tf-attributes` annotation), and list it under
decisions.json `needs_attention` and MIGRATION-NOTES §8. *(Assumption: tiering chosen over strict
omit-and-list, because omitting a well-attested shape such as ec2 tags produced non-functional
CRs that a repository checker rejected; it keeps the guard against transformed attribute
names.)*

**Tier 3 — omitted and listed.** Anything with no support in tiers 1–2: omit the field, list it
under "Unsupported TF attributes", put the candidate field list in MIGRATION-NOTES §8 so the
operator can paste it after running `kubectl get crd <plural>.<group> -o json`, and add a Needs
Attention entry saying the CR may be non-functional until verified (a tags-only InternetGateway
applies cleanly and attaches to nothing). The `expected_unverified` entries in the snapshot file
are candidates only, never a licence to write.

Kinds with no snapshot entry: validate-all prints one "no offline CRD snapshot" warning per Kind
and mode. It is static, so raise it once per Kind as a Needs Attention item (with the candidate
field list in §8), not again at every checkpoint.

Conflicting inputs: repository prose (a README listing "expected omissions") does not override
this chain; an executable repository checker does bind — satisfy it and record any
discrepancy under Needs Attention. A narrower field list given explicitly by the operator is
honoured and flagged. A user or task request to write a field that steps 1–3 cannot confirm is
surfaced under Needs Attention with the verify command instead of written when it has no tier 1
or tier 2 support. All snapshots
describe a version that may differ from the installed controller — say so in §8.

Cross-resource values are never dropped for being "computed": a `redrivePolicy` JSON holding the
DLQ ARN or an environment variable holding a queue URL is written as a mixed-text template or
CEL concatenation of the sibling's status (`references/rgd-contracts.md` §6), so the kro
ordering edge survives.

- `pre_write_crd_field_check.verified_nested_shapes` holds nested shapes sourced from the
  upstream CRD (S3 `Bucket.spec.encryption.rules[]`, SecurityGroup `ingressRules`/`egressRules`
  items, RouteTable `routes[]` items); write those as listed.
- **Skill-mandated nested shapes without a CRD source** (a DBInstance password as a
  SecretKeyReference, AccessEntry access policies): write the standard ACK shape, mark it
  unverified (a short `# VERIFY` comment on files of ~2 KB or more, otherwise the
  `rekoncile.io/tf-attributes` annotation), and list it under decisions.json `needs_attention`
  and MIGRATION-NOTES §8. Never write such a shape silently, and never add an unsourced shape to
  the contract as if verified.
- CRD-required fields bind on both paths. Kinds absent from both `known_openapi_required_by_kind`
  and the snapshot `required` lists (e.g. EKS `Addon`) have unknown required fields offline;
  validate-all warns on each — raise it as a Needs Attention item. When a required field is
  redundant by AWS semantics (a read-replica DBInstance's `engine`), derive it from the source
  or sibling value and flag it.

## Asserting a field is absent
Parse the YAML and check keys; never grep raw text — a correct file may mention an omitted
field in a comment:
```bash
python3 -c "import sys,yaml; d=yaml.safe_load(open(sys.argv[1])); print(sys.argv[2] in (d.get('spec') or {}))" <file> <field>
```

## Verification
Every spec key written in `resources/*.yaml` and in RGD templates appears in the parsed
`spec` list (or, offline, came from steps 2–3 of the evidence chain); `references/validate-all.md` run with
`--crds /tmp/crds.json` reports no `does not exist in the live CRD` errors. Offline, validate-all
reports no `has no offline CRD snapshot` or `spec holds only` warning that lacks a matching Needs
Attention entry. Re-running the read overwrites `/tmp/crds.json` with identical
content.
