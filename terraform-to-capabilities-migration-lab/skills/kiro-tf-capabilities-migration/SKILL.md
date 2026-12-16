---
name: kiro-tf-capabilities-migration
description: >-
  Migrates Terraform-managed AWS resources to ACK (AWS Controllers for Kubernetes) custom
  resources and KRO ResourceGraphDefinitions (RGDs). Two capabilities: Adopt_Path reads
  terraform.tfstate and emits ACK adoption CRs (adoption-policy/adoption-fields annotations,
  deletion-policy retain) plus a parameterized adopt RGD for zero-downtime takeover;
  Create_Path reads .tf HCL and emits full-spec ACK CRs with no adoption annotations plus a
  self-serve RGD developers instantiate. Produces rgd.yaml, instance.yaml, resources/*.yaml,
  MIGRATION-NOTES.md and report.html, validated at every checkpoint with the validate-all
  reference procedure (kubectl/python3 command templates). Use when asked to migrate, adopt or import Terraform/tfstate
  into ACK or KRO, convert .tf to ACK CRs or RGDs, or build a self-serve KRO API from
  Terraform. AWS/ACK only; kubernetes/helm provider resources are listed as out of scope.
---

# Terraform to ACK/KRO Migration Skill

## Objective

- **Adopt_Path (Class B)** — `terraform.tfstate` → ACK adoption CRs (adoption annotations, `deletion-policy: retain`) + an adopt RGD parameterized on AWS IDs. Zero-downtime takeover of resources Terraform already manages.
- **Create_Path (Class C)** — `.tf` HCL → full-spec ACK CRs (no adoption annotations) + a self-serve RGD parameterized on Terraform variables, which platform teams publish and developers instantiate.

## Scope

- **In:** every Terraform resource of the `aws` provider that has (or might have) an ACK equivalent.
- **Out (but still classified and listed):** Terraform `kubernetes_*` / `helm_*` provider resources (native Kubernetes, stays in Terraform/kubectl), Helm chart conversion, Kustomize conversion. These need SSA plus `terraform state rm`, which conflicts with Constraint 2 — see `references/known-limitations.md` (future extensions).
- **Class A (Adopt_Path only):** foundation infrastructure (VPCs, subnets, the EKS cluster itself) is retained in Terraform and excluded from generation. **Class A does NOT apply to the Create_Path:** a provisioning blueprint includes every resource with an ACK equivalent, VPCs and EKS clusters included.
- Does NOT recreate adopted resources, does NOT need the Terraform CLI, does NOT touch Terraform state. It never modifies source `.tf` files or the repository's build/test configuration, and never installs or emulates `terraform`; a repository command that needs the terraform CLI says nothing about the generated output.

## Constraints

1. **You author every YAML file.** The reference procedures only parse (`references/discover.md`), validate (`references/validate-all.md`) and render (`references/render-report.md`; `references/render-resources.md` re-renders review-only `resources/*.yaml` from your `rgd.yaml`); you run their command templates yourself. Read the tfstate only through the redacted `migrate-set.json`.
2. **Never modify Terraform state** (no writes, no `terraform state rm`). `terraform.tfstate` stays a valid rollback backup; Terraform and ACK coexist.
3. **Never apply anything to a live cluster while migrating.** Allowed read-only calls: `kubectl version`, `kubectl get crd`, `kubectl get rgd`, `kubectl apply --dry-run=server --validate=strict`. Applying CRs and waiting for `ACK.ResourceSynced` is an operator-run step after review (`references/grounding-and-report.md` §6), never part of generating output.
4. **Never print secret values or tfstate contents.** Work from the redacted `migrate-set.json`; never put secret values in `instance.yaml`, MIGRATION-NOTES.md or report.html.
5. **Never guess CRD fields or invent values.** Field names come from the tiered evidence chain in `references/crd-field-enumeration.md`: tier 1 (written) live CRD, `references/offline-crd-snapshot.json`, contract snapshots, upstream `helm/crds` YAML when reachable; tier 2 (written, marked unverified, listed under Needs Attention and §8) a name in a shipped example or a shape confirmed on same-controller sibling Kinds (ec2 tags); tier 3 omit, list under "Unsupported TF attributes" with candidates in MIGRATION-NOTES §8. Never guess a CRD field name by transforming a Terraform attribute name. Values come from tfstate (adopt) or HCL (create). With no tfstate, never invent IDs or ARNs.
6. **Annotation invariants.** Adopt CRs carry `services.k8s.aws/adoption-policy`, `services.k8s.aws/adoption-fields` and `services.k8s.aws/deletion-policy: retain` (plus `services.k8s.aws/region` for regional resources). Create CRs carry NONE of the three adoption annotations — finding one is a hard failure.
7. **Full coverage.** Every resource block in the input is classified (mapped / consolidated into a parent / Class A retained / unsupported with reason / out of scope). Nothing is silently dropped.
8. **Keep the generated API stable.** Use the canonical `schema.spec` names from `authoring-contract.json` → `naming_conventions`; renaming a schema field is a breaking change for every instance.
9. **Follow every Phase_Checkpoint** and resolve every `severity: error` finding before passing it.
10. `references/authoring-contract.json` is binding for all phases.

## Path Selection (Router)

| Input | Goal | Path | Behavior |
|---|---|---|---|
| `tfstate` (+ optional `.tf`) | adopt | **Adopt_Path** | ACK adoption CRs + adopt RGD |
| `.tf` HCL | create | **Create_Path** | Full-spec ACK CRs + self-serve RGD |
| `.tf` HCL only | adopt | **Create_Path** | HCL has no runtime IDs to adopt against; say so |
| `tfstate` (+ optional `.tf`) | create | **Create_Path** from state attributes | Runtime IDs ignored |
| `tfstate` (+ optional `.tf`) | unspecified | **Both** (default) | Adopt + Create from one migrate-set; override with `--mode adopt\|create\|both` |
| unrecognized | any | **Reject** | List supported inputs: `tfstate` (JSON version 4), `.tf` HCL |
| Class A resource targeted | adopt | **Exclude** | Report it is retained in Terraform |

When both paths are requested but no tfstate exists, run the Create_Path, and state in the Phase 1 Decision_Summary and in MIGRATION-NOTES.md that the Adopt_Path was not run because there was no tfstate.

## Key Principles

1. Adopt, never recreate — zero downtime. 2. `deletion-policy: retain` on every adopt CR. 3. TF state is the source of truth for IDs, ARNs and policy documents. 4. Dependencies (state `dependencies`, `cross_refs`) drive RGD ordering. 5. One TF module → one RGD (split into several RGDs only along logical units). 6. `adoption-policy: adopt` means `spec: {}` unless the CRD's OpenAPI `required` list forces a minimum. 7. Never modify Terraform state. 8. Alert on IAM permission gaps; never generate IAM policy JSON — policy documents are copied verbatim from tfstate/HCL into `Policy.spec.policyDocument` (JSON string), never authored or widened. 9. `ownerReferences` is an open item: the rollback-safe default is to omit it (see `references/kro/adoption/instances.md`).

## Workflow

### Phase 0 — Preflight, load references

The three mechanical procedures (discover, validate-all, render-report) each start by writing a
small python3 program from the reference file to `/tmp/tfmig/` (outside the skill and `<out>/`)
and then running it; nothing needs installing beyond `python3` and PyYAML.

**Environment preflight (MANDATORY)** — record the result in the Phase 1 Decision_Summary:

```bash
ls <source-dir>/*.tfstate <source-dir>/*.tf 2>/dev/null   # list names only — never cat a tfstate
python3 -c "import yaml" && echo PYYAML_OK
command -v kubectl && kubectl version --request-timeout=5s && kubectl get crd --request-timeout=5s | grep -c services.k8s.aws
```

| Result | Consequence |
|---|---|
| no tfstate | Do not run the Adopt_Path; do not invent IDs. State it in Phase 1 and MIGRATION-NOTES. |
| no kubectl, or cluster unreachable | **Offline mode:** field names via the evidence chain (Constraint 5); `references/offline-crd-snapshot.json` covers only the Kinds it lists — their fields ARE written. validate-all then prints `DEGRADED` and one static "no offline CRD snapshot" warning per Kind (raise it once under Needs Attention, not at every checkpoint); its exit 0 does NOT prove CRD-field validity — fill MIGRATION-NOTES §8. |
| no PyYAML and cannot install | validate-all §6 grep fallback; report.html not rendered; both recorded in §8. |
| cluster reachable | Full grounding; pass `--context` to discover and validate-all, plus `--crds /tmp/crds.json` to validate-all. |

Details and a decision record template: `references/environment-preflight.md`. If the repository ships its own output checker or fixtures pinning the expected classification, read them now, including regexes, and satisfy the stricter of their rules and this skill's; run it on drafted MIGRATION-NOTES too and re-run it after every phase that edits `rgd.yaml` or decisions.json (test-suite invocation: `references/environment-preflight.md`). A mid-phase failure that only concerns final-phase artifacts is expected until those exist.

**Load references** — read `references/ack/README.md` and `references/kro/README.md` first, then only what the current phase needs (see Reference Dispatch).

### Phase 1 — Discover and classify (both paths)

Build the inventory with `references/discover.md` (write `/tmp/tfmig/discover.py` from it once, then):

```bash
python3 /tmp/tfmig/discover.py --tf-path <source-dir> \
  [--state <path/to/terraform.tfstate>] [--context <ctx>|current] --out /tmp/migrate-set.json
```

Pass `--state` whenever a tfstate exists outside `<source-dir>` (Adopt_Path needs it; Create_Path uses it to cross-check defaults). Without `--context`, `cluster.ack_crds` is empty and mapping availability is "unknown — offline". A non-zero exit (tfstate version ≠ 4, malformed JSON) is a hard stop reported at Checkpoint 1.

1. Confirm parsing: adopt → `source.state_location` set and `resources[]` populated (state version 4); create → `hcl.resources/variables/outputs/locals/data` populated.
2. Map each TF type to an ACK Kind. A Kind exists iff a `*.services.k8s.aws` CRD with that Kind is installed (`cluster.ack_crds`); `references/ack/aws-to-ack-mappings.md` is a hint. Offline, use the mappings file and mark the classification unverified.
3. **Contract first:** check each Kind against `authoring-contract.json` → `adoption_fields_by_kind`; web-verify only Kinds missing from it (procedure: `references/web-verification.md`).
4. **Consolidation:** check `consolidation_rules` first; for any TF type not listed, the controller's `helm/crds` filenames plus its `pkg/resource/` listing settle it (no matching Kind or package ⇒ it folds into a parent; record the parent field).
5. **Version drift:** read the installed controller version first; check only fields you will write against `cluster.ack_crds`. Do not walk release tags.
6. **Read all needed CRDs in one call** (`kubectl get crd <name1> <name2> … -o json`) and keep the file: `references/crd-field-enumeration.md`.
7. Destructive-reconcile-on-omit is already resolved in `authoring-contract.json` → `rgd_template_rules.omission_is_not_destructive`; do not re-audit controller sync code.
8. **Classify every resource block**, including `kubernetes_*`/`helm_*` and TF-only pseudo-resources (`random_password`, `null_resource`, `time_sleep`, `aws_default_*`, see `tf_only_pseudo_resources`):

| Class | Examples | Where it is listed |
|---|---|---|
| Mapped (Class B adopt / Class C create) | `aws_db_instance` → `DBInstance` | resources/*.yaml |
| Consolidated into a parent CR | `aws_iam_role_policy_attachment` → `Role.spec.policies` | parent CR + decisions |
| Class A retained in Terraform (Adopt only) | VPC, subnets, EKS cluster | decisions.json `class_a`, notes §6 |
| Unsupported (no ACK Kind installed/available) | `random_password` | decisions.json `unsupported` + reason, notes §6 (no resources/*.yaml) |
| Out of scope: native Kubernetes | `kubernetes_deployment`, `helm_release` | decisions.json `unsupported` with reason "out of scope: native Kubernetes (stays in Terraform/kubectl)", notes §6 |

`moved {}` `from` addresses get no CR; `import {}` targets are classified like any resource and noted (`hcl.moved[]`, `hcl.imports[]`). Do not re-derive what discover computed: dependency edges are `cross_refs[]` — resource, data and module-call bodies (`source: hcl-module`); sort them and find cycles with `references/validate-all.md` §10 (module-prefix resolution, data hops and omitted consolidations are handled there; its exit 1 means "cycles exist: record them"). If a module-only root shows no module→module edges, read the root module blocks. Plurals are `cluster.ack_crds[].plural` (offline: the Known CRD Plurals table in `references/ack/aws-to-ack-mappings.md`, marked unverified), redacted fields are `resources[].sensitive_fields`, module attribution is `resources[].module`. Several modules or RGDs: `references/rgd-contracts.md` §8.

Fix every resource id now (Kind → camelCase, or the `same_kind_multiples` role token) so Phase 2 CEL already uses the Phase 3 ids.

**Phase_Checkpoint 1** — report: preflight result; resources discovered (type, module, identifiers or variables); the classification table above; inferred dependency order; consolidations. ⚠️ Needs Attention: any type with no clear ACK equivalent; any path skipped for lack of input.

### Phase 2 — Author ACK CRs

Binding contract sections: `adoption_fields_by_kind`, `rgd_template_rules.spec_field_values`, `rgd_template_rules.pre_write_crd_field_check`, `naming_conventions.cr_metadata_name` (adopt: `<migration-name>-<kind-kebab-case>`; Create_Path templates: `${schema.spec.<nameField>}-<kind-kebab-case>`, rendered with the instance example), `naming_conventions.resource_filename` (`<kind-kebab-case>.yaml`), `naming_conventions.same_kind_multiples` (several CRs of one Kind: one role token shared by schema field, id, CR name and filename — `references/rgd-contracts.md` §7), `consolidation_rules`.

**Both paths:**
- Enumerate the live CRD spec fields before writing any field (`references/crd-field-enumeration.md`). Terraform attributes, AWS SDK parameters and CRD fields are different sets. Whether a dry-run reports an unknown field depends on the field-validation level (`Strict` rejects it, `Warn`/`Ignore` accept it and drop it), so pass `--validate=strict` and also check spec keys against the CRD schema explicitly (validate-all `--crds`). Omit absent fields and record them.
- Decide each CR's full shape (tags from `tags_all`, consolidated children, literal vs `${schema.spec.*}`) before writing it, then write it to `resources/<kind-kebab-case>.yaml` immediately.
- Tags use the shape the CRD defines (most Kinds `[{key: K, value: V}]`, some EKS Kinds a map, S3 Bucket `tagging.tagSet` — tag table in `references/ack/aws-to-ack-mappings.md`); policy documents are JSON strings (`|` block); `aws_iam_role_policy_attachment` → `policy_arn` in the parent `Role.spec.policies` (never a separate CR, never skipped). A sibling Policy CR in the same RGD → `policies: ["${<policyId>.status.ackResourceMetadata.arn}"]` (default, not cluster-verified); use `policyRefs` only when the operator asks for it, and always flag the binding under ⚠️ Needs Attention.
- Offline, a nested shape the skill requires (e.g. a password SecretKeyReference) but no CRD source confirms is tier 2: written from the standard ACK shape, marked unverified and listed under Needs Attention and §8 (`references/crd-field-enumeration.md`); SG rule and RouteTable route items are CRD-sourced (`verified_nested_shapes`).
- Never write a literal `${` in annotation, label, `description=` or other prose: validators (and, by the depends-on premise, kro) parse every `${…}` as CEL, so quoted HCL like `${var.app_name}` fails as `UNKNOWN-ID 'var'`. Paraphrase it (`var.app_name + -data`); validate-all §5 flags it from Phase 2 on (`references/rgd-contracts.md` §4).
- Gate each CR directory right after writing it with the validate-all command (§ Validation); fix every error and re-run until exit 0. Before `rgd.yaml`/`instance.yaml` exist, missing-file and `CHECK_NOT_RUN` warnings with exit 0 pass this gate; only `severity: error` blocks.

**Adopt_Path rules** (`references/ack/adoption/adoption-patterns.md`):

| Policy | `spec` | Use |
|---|---|---|
| `adopt` (default) | `{}`, or only the CRD OpenAPI `required` fields with tfstate values plus the CRD-required-minimum note (a comment on files of ~2 KB or more, else the `rekoncile.io/tf-attributes` annotation; once per `rgd.yaml`, not per template) | Brownfield import; ACK backfills spec from live state |
| `adopt-or-create` | fully populated; must enumerate live rules and tags | Only when create-if-missing is intended; never backfills |

- `adoption-fields` keys come verbatim from `adoption_fields_by_kind` (e.g. IAM Policy is `{"arn": …}` only; Secrets Manager Secret needs both `name` and `id`).
- EKS Kinds other than `Cluster` (PodIdentityAssociation, Addon, Nodegroup, AccessEntry) may ignore adoption annotations depending on the eks-controller version (`references/known-limitations.md`). Author them as adopt CRs, and raise the version question under ⚠️ Needs Attention at Checkpoint 2 (the known-limitations workaround is recreate-instead-of-adopt; a CR without adoption annotations under `adopt/` is a validate-all error, so that choice needs the operator).
- `known_openapi_required_by_kind` lists Kinds whose CRD rejects `spec: {}` (Role, Policy, Bucket, DBInstance…); confirm per Kind against the live CRD. Required fields bind on the Create_Path too.
- Guards: fail and require manual intervention when a resource's state prevents clean adoption (conflicting config, missing prerequisite); do not generate CRs if a required output file cannot be created.

**Create_Path rules** (`references/ack/creation/creation-patterns.md`):
- Populate the full spec from Terraform variables/attributes (variable type/default/description preserved).
- No `adoption-policy`, `adoption-fields` or `deletion-policy` annotation (default delete behavior is correct for resources ACK creates).
- `aws_secretsmanager_secret_version` folds into the parent Secret's `spec.secretString` — on upstream main a SecretKeyReference `{name, namespace, key}` to a Kubernetes Secret; confirm it on the installed CRD, omit if absent, and never inline the value.

**Phase_Checkpoint 2** — report: TF type → Kind/apiVersion per resource; merged resources; adopt: lookup key chosen, policy, `retain`, required-minimum fields; create: which variables fed which spec fields and confirmation that no adoption annotation is present. ⚠️ Needs Attention: unresolved types; ambiguous variable→spec mappings.

### Phase 3 — Author the RGD

Binding contract rules (`rgd_template_rules`, `naming_conventions`):

| Rule | Requirement |
|---|---|
| Resource `id` | Kind → camelCase (`DBInstance` → `dbInstance`); becomes the `kro.run/node-id` label |
| Status fields | `<id>ARN`, e.g. `roleARN`; Create_Path also maps TF `output` blocks to CEL status fields |
| Schema field names | canonical names; rgd.yaml schema fields, resource ids and instance.yaml keys must agree exactly |
| `namespace` | every template's `metadata.namespace: ${schema.metadata.namespace}` |
| Template top-level keys | only `apiVersion`, `kind`, `metadata`, `spec` (+ `data`/`stringData`/`type` for native Secret/ConfigMap, `rules` for RBAC); labels/annotations nest under `metadata` |
| `readyWhen` | references only the resource's own `id`; ordering comes from `${sibling.status.*}` in template fields |
| Sibling identifiers | reference the sibling (`${dbSubnetGroup.spec.name}`), never recompute its name/ARN as a literal — kro infers ordering only from references. Exception: if the references would form a cycle (kro's static analysis rejects cycles per its docs [cite: https://kro.run/docs/concepts/rgd/static-type-checking/]; not observed here), build ONE side's name-deterministic ARN from `schema.spec` with `.format()` (untested on a live kro; flag it); shared edges, opaque-ID cycles and gated siblings: `references/kro/rgd-reference.md` § Breaking a reference cycle, § Conditional Creation |
| YAML quoting | every value containing `${…}` is quoted, in `rgd.yaml` AND `resources/*.yaml`: double-quoted with escaped inner quotes by default; a single-quoted outer scalar is allowed for JSON-text values (both offline-validated only). List types with markers use one outer quote pair and a bare type token (`references/kro/rgd-reference.md` § YAML Quoting Rules, § Types) |
| `adoption-fields` CEL | `${schema.spec.*}` inside the annotation is intended; never a sibling's status |
| Immutable ACK fields | see below |

```yaml
# ✓ readyWhen references only itself; ordering comes from the template interpolation
- id: iamPolicy
  readyWhen:
    - ${iamPolicy.status.?ackResourceMetadata.arn.orValue("") != ""}
# ✗ kro rejects: references unknown identifiers: [secret]
- id: iamPolicy
  readyWhen:
    - ${secret.status.ackResourceMetadata.arn != ""}
```

A resource with no natural sibling reference that must still wait for one gets an annotation such as `rekoncile.io/depends-on-role: ${role.status.ackResourceMetadata.arn}` — never a `readyWhen` change.

**Immutable ACK fields** (`x-kubernetes-validations: self == oldSelf`, e.g. `Secret.spec.name`, `DBInstance.spec.dbInstanceIdentifier`; enumerate per CRD): same-for-every-instance → literal; per-instance identifier → `${schema.spec.<field>}` (alone or concatenated) whose `description` says create-time-only, with instance.yaml and MIGRATION-NOTES stating that a change means delete and recreate; never a sibling's status or a derived value; no immutability marker (kro enforcement unverified). Before/after example: `references/rgd-contracts.md` §3.

**Path contracts** (full YAML shapes and traceability tables: `references/rgd-contracts.md`):
- Adopt RGD `<rgd-name>-adopt`, Kind `<Name>Adopt`: `schema.spec` holds one string per adopted AWS ID plus `region`; `adoption-fields` interpolate them; `instance.yaml` holds the tfstate literals, so another account/region only needs a new instance.
- Create RGD `<rgd-name>-create`: `schema.spec` holds one field per Terraform variable (type, default, description preserved); `instance.yaml` holds example values satisfying every required field.
- Traceability: RGD labels `rekoncile.io/source-type: terraform`, `rekoncile.io/source-path` (every `/` replaced with `-`), `rekoncile.io/mode`; template/CR labels `rekoncile.io/tf-type`, `rekoncile.io/rgd`, `rekoncile.io/mode`; CR annotations `rekoncile.io/from-tf-address` and `rekoncile.io/tf-attributes`. Never put a raw TF address in a label.
- Every RGD carries the one-line kro-version header `# Generated for kro <api> (target controller image: kro <v>)`; the VERIFY/Detect lines are added only when a version-dependent primitive is emitted (`references/kro/rgd-reference.md` § Required header comment).

**Comment budget:** comments ≤ 10% of bytes (header included) in `rgd.yaml`, each `resources/*.yaml` and every `instance*.yaml`; files under 2 KB get zero comments besides the one-line header (one note there measured 10.5–16.2%), and a mandated note there goes into an annotation, `description=` or `needs_attention` instead. Binding rule: `authoring-contract.json` → `rgd_template_rules.comment_budget`; where each note goes and the measurement: `references/comment-budget-check.md` (re-measure with that pinned procedure after every comment edit).

Gate: re-run validate-all now that `rgd.yaml` exists (adds template keys, `readyWhen` scope, canonical schema names, labels and comment ratio) and the §10b RGD-level reference check (`references/validate-all.md`: unknown ids, RGD-level cycles, gated references); fix and re-run until both exit 0.

**Phase_Checkpoint 3** — report: schema spec derivation (inputs, or variables with type/default); status derivation (outputs/ARNs); template mapping; dependency wiring; immutable fields and how each is sourced; reconciliation choices (`group:` default `kro.run`, `externalRef`, `forEach` form, `omit()` vs `includeWhen` with the `CELOmitFunction` feature-gate note); one decisions.json entry per CEL-sourced immutable field (`references/decisions-json.md`). ⚠️ Needs Attention: ambiguous mappings; decisions with no clear precedent in the kro docs.

### Phase 4 — Instance, notes, grounding, report

1. **instance.yaml** (and any `instance-<env>.yaml`) — adopt: tfstate literals; create: example values (variable defaults where present). No secret values. Note create-time-only fields. Same comment budget; under ~2 KB zero comments, provenance in the schema `description=`.
2. **MIGRATION-NOTES.md** — copy `references/migration-notes-skeleton.md` (eight sections, ending after §8; one file for several RGDs) and fill its markers. Operator-actionable content only: apply order, verification commands, required ACK controllers, IAM permission alerts (`references/ack/controller-permissions.md`), KRO Kubernetes RBAC note (EKS access entry or ClusterRole/Binding for the ACK API groups in use), unsupported attributes/resources, rollback, validation limitations. Do not re-narrate the phase decisions; link `report.html`.
3. **decisions.json** (`/tmp/decisions.json`, never under `<out>/`) — append one `checkpoints[]` entry per phase as you go, rewriting the whole file each time; schema and pitfalls: `references/decisions-json.md`.
4. **Render, then ground** — regenerate `resources/*.yaml` from `rgd.yaml` + `instance.yaml` with `references/render-resources.md`; then run the validate-all command (§ Validation) over every requested mode plus §10b and §9, read findings, fix, re-run until exit 0:
   - Its exit 0 counts as CRD-field evidence **only** when it prints `VALIDATION MODE: full`. A check that could not run is not a pass.
   - Otherwise list every `CHECK_NOT_RUN` line — with the full-mode re-run command — under MIGRATION-NOTES `## 8. Validation limitations`.
   - Only top-level spec keys are compared with the CRD; nested names rely on the CRD enumeration.
   - Diagnosing `instance.yaml` dry-run errors and stale RGD CRDs: `references/grounding-and-report.md` §3.
5. **Sweep, clean the tree, then render report.html** with `references/render-report.md` (pre-render sweep of decisions.json and MIGRATION-NOTES, backup sweep, render, post-render greps — a wrong decisions.json key renders an empty section with exit 0).

**Phase_Checkpoint 4** — report: instance values and their sources; permission gaps; KRO RBAC note and API groups; validation mode (full or degraded) and its limitations; adopt: `ownerReferences` state. ⚠️ Needs Attention (adopt, ALWAYS): `ownerReferences` cascade-delete warning — if set and the instance is deleted, garbage collection deletes the ACK CRs and, without `retain`, the live AWS resources; the default is omit. Create: deleting the instance deletes the AWS resources (no retain), so rollback is destructive.

**Optional, operator-run after review (Adopt_Path):** write the apply-and-wait commands from `references/grounding-and-report.md` §6 (`kubectl apply` then `kubectl wait --for=condition=ACK.ResourceSynced=True …` per `adopted_resources[]` entry) into MIGRATION-NOTES for the operator; never run them while generating output. Terraform state is never touched; afterwards do not run `terraform apply/destroy` on adopted resources.

## Output Layout

```
<out>/                      # e.g. migration-output/
├── report.html
├── MIGRATION-NOTES.md
├── adopt/<rgd-name>/{rgd.yaml, instance.yaml, resources/<kind-kebab-case>.yaml}
└── create/<rgd-name>/{rgd.yaml, instance.yaml, resources/<kind-kebab-case>.yaml}
```

- `rgd.yaml` is the source of truth; `resources/*.yaml` are review-only renders written only by `references/render-resources.md` (Phase 2 drafts keep `${schema.spec.*}` text, which the render resolves): `schema.spec`/`schema.metadata` resolved against instance.yaml, sibling `.status`/`.spec` references kept as CEL text (an assumption; the alternative of keeping all CEL verbatim was not chosen). Edit the template, then re-render with `references/render-resources.md`.
- Adopt and Create produce separate RGDs; a single-mode run has only that mode's directory (pass validate-all `--modes <mode>` so no empty sibling `findings.json` is written).
- A module may split into several RGDs along logical units (network/data/app), not by AWS service. Cross-RGD wiring and modules called more than once: `references/rgd-contracts.md` §8.
- The final tree contains only mandated files plus validator `findings.json` — no `*.bak`, `*~`, `*.orig`.

## Phase Decision Checkpoints

At the end of every phase: (1) emit the Decision_Summary listed in that phase; (2) put low-confidence or open items first under "⚠️ Needs Attention"; (3) pause for the operator. Responses: **Confirm** (proceed), **Correct / Override** (apply, re-summarize, pause again), **Proceed without further check-ins** (finish autonomously and report a combined summary). Never pass a checkpoint silently. Record each checkpoint in decisions.json when it is confirmed, including one line per validation failure fixed during the phase (wrong spec field, annotation mistake, unsupported Kind, validator gap) with its cause and fix.

## Version Adaptability

Read the installed kro version (`kubectl get deployment -n kro kro-controller-manager -o jsonpath='{.spec.template.spec.containers[*].image}'`) and the ACK controller versions (`aws eks list-capabilities --cluster-name <c> --region <r>` for managed capabilities; controller deployment images otherwise). Emit syntax for that version (`forEach` form, `omit()` feature gate) and mark each version-dependent primitive with a one-line `# VERIFY` comment (files under ~2 KB: the `rekoncile.io/tf-attributes` annotation instead). Offline, target the version in `references/kro/rgd-reference.md` and record it as an assumption.

## Reference Dispatch

| Signal / phase | Load |
|---|---|
| Always first | `references/ack/README.md`, `references/kro/README.md`; `references/authoring-contract.json` (binding) |
| Offline (no cluster) | `references/offline-crd-snapshot.json`; `references/crd-field-enumeration.md` § Evidence chain |
| Phase 0 | `references/environment-preflight.md` |
| Phase 1 adopt / create | `references/discover.md`; `references/tf-state-schema.md` / `references/tf-hcl-schema.md`; `references/ack/aws-to-ack-mappings.md`; `references/web-verification.md`; `references/crd-field-enumeration.md` |
| Phase 2 adopt | `references/ack/adoption/adoption-patterns.md`, `references/ack/adoption/examples.md`; `references/validate-all.md` |
| Phase 2 create | `references/ack/creation/creation-patterns.md`, `references/ack/creation/examples.md`; `references/validate-all.md` |
| Phase 3 | `references/kro/rgd-reference.md`, `references/kro/building-abstractions.md`, `references/rgd-contracts.md` (§7 naming, §8 multi-module/multi-RGD); adopt `references/kro/adoption/examples.md`; create `references/kro/creation/hcl-to-rgd.md`, `references/kro/creation/examples.md`; `references/comment-budget-check.md` |
| Phase 4 | adopt `references/kro/adoption/instances.md`; create `references/kro/creation/examples.md`; `references/render-resources.md`; `references/ack/controller-permissions.md`, `references/migration-notes-skeleton.md`, `references/decisions-json.md`, `references/grounding-and-report.md`, `references/render-report.md` |
| Controller catalog / core concepts | `references/ack/controllers-catalog.md`, `references/ack/core-concepts.md`, `references/kro/overview.md` |
| Unsupported / future paths, pod identity, RBAC errors | `references/known-limitations.md` |

## Reference Procedures

The procedures below describe mechanical transforms and verification sweeps the agent performs on demand using standard shell commands — the agent reads each procedure and issues the commands directly. Three of them (discover, validate-all, render-report) have the agent write a short python3 program from the reference into `/tmp/tfmig/` and run it; the others (coverage, dependency and RGD checks, render-resources) run a python3 heredoc directly. No working copy goes into the skill or `<out>/`.

- **Pre-migration procedures** run BEFORE any file-by-file migration work.
- **Post-batch procedures** run AFTER each batch of related changes.
- **Post-migration procedures** run AFTER all code changes are complete.

- **`references/environment-preflight.md`** — Detects tfstate, python3/PyYAML/cel-python, kubectl and cluster reachability; selects full vs offline validation. Patterns: `*.tfstate`, `kubectl version`, `kubectl get crd`. When to run: before migration (pre-migration).
- **`references/discover.md`** — Builds the redacted `/tmp/migrate-set.json` (state resources, HCL blocks, `cross_refs`, ACK CRD inventory). Patterns: `terraform.tfstate`, `*.tf`, `*.services.k8s.aws` CRDs. When to run: before migration (pre-migration).
- **`references/crd-field-enumeration.md`** — One batched `kubectl get crd … -o json > /tmp/crds.json` read plus a parser for required, immutable, spec and status fields; offline, the ordered evidence chain (snapshot file, upstream CRD, omit-and-list). Patterns: `*.services.k8s.aws` CRDs. When to run: before migration (pre-migration), re-read before writing each Kind.
- **`references/web-verification.md`** — Contract-first adoption-key lookup, controller/Kind existence, consolidation, version drift. Patterns: TF types missing from `adoption_fields_by_kind` or `cluster.ack_crds`. When to run: before migration (pre-migration).
- **`references/validate-all.md`** — The checkpoint validator (preceded by the stray-backup `find … -delete` sweep): adoption-annotation invariants, quoted HCL interpolation (`${var.…}`) in prose, spec fields vs CRD schema, template keys, `readyWhen`/CEL, labels, canonical names, comment ratio, stray files, strict server dry-run; writes `<mode>/findings.json`; grep-only fallback; §9 coverage diff (module-resolved addresses and state data sources vs decisions.json), §10 HCL-level dependency/cycle discovery and §10b RGD-level reference check (the pass gate for cycles). Patterns: `services.k8s.aws/adoption-*`, `spec.resources[].template`, `${…}`, `cross_refs`. When to run: after each batch of changes (post-batch) at Phases 2–3 (§10 before writing `rgd.yaml`, §10b after), and after all migration work (post-migration) at Phase 4 (§9, §10b); the phase fails while any error remains.
- **`references/comment-budget-check.md`** — Pinned comment-byte measurement for generated YAML (10% limit; files under 2 KB: only the one-line kro header). Patterns: `#` comments in `rgd.yaml`, `resources/*.yaml`, `instance*.yaml`. When to run: after each batch of changes (post-batch).
- **`references/grounding-and-report.md`** — Phase 4 grounding loop, degraded grounding and §8, dry-run error triage, stray-file cleanup, operator-run adoption verification commands. Patterns: `findings.json`, `*.bak`, `GraphAccepted=False`. When to run: after all migration work (post-migration).
- **`references/render-resources.md`** — Regenerates review-only `resources/*.yaml` from `rgd.yaml` + `instance.yaml` (schema refs resolved, sibling CEL kept, resolvable `forEach` lists expanded); `--dry-run` preview with a diff; exits 1 on `ERROR unresolved` or `STALE` files, plus a mandatory leftover-`${schema.` grep gate. Patterns: `spec.resources[].template`, `${schema.spec.*}`. When to run: after all migration work (post-migration), and after every `rgd.yaml`/`instance.yaml` edit.
- **`references/render-report.md`** — Pre-render sweep of decisions.json/MIGRATION-NOTES, then writes the self-contained report.html and asserts it. Patterns: `decisions.json`, `findings.json`, `No checkpoints recorded`. When to run: after all migration work (post-migration).

## Validation

Run → check → fix → repeat. **At every Phase_Checkpoint that produced YAML, run validate-all (`references/validate-all.md`) and fix every error before passing the checkpoint.** The one validate-all command (sweep stray backups immediately before every run; record it with the absolute `--contract` path; omit `--crds`/`--context` when the preflight found no reachable cluster):
```bash
find <out> \( -name '*.bak' -o -name '*~' -o -name '*.orig' \) -delete
python3 /tmp/tfmig/validate_all.py --output <out> --modes <adopt|create|adopt,create> \
  --contract <skill-root>/references/authoring-contract.json [--crds /tmp/crds.json --context <ctx>]
```

1. Phase 2: validate-all over the mode after each `resources/` directory → exit 0.
2. Phase 3: validate-all again with `rgd.yaml` present → exit 0; comment budget within limits; §10b RGD-level reference check → exit 0 (no unknown ids, no cycles; each `GATED-REF:` resolved per `references/kro/rgd-reference.md` § Referencing an includeWhen-gated resource, kept ones recorded in §8).
3. Phase 4: validate-all over every requested mode → exit 0, and `VALIDATION MODE: full`, or every `CHECK_NOT_RUN` recorded in MIGRATION-NOTES §8 with its re-run command.
4. Invariant sweeps (must return nothing):
   ```bash
   grep -rlE 'services.k8s.aws/(adoption-policy|adoption-fields|deletion-policy):' <out>/create/   # create: no adoption annotations
   python3 -c "import sys,yaml; [print('MISSING retain:',f) for f in sys.argv[1:] for d in yaml.safe_load_all(open(f)) if d and ((d.get('metadata') or {}).get('annotations') or {}).get('services.k8s.aws/deletion-policy') != 'retain']" <out>/adopt/*/resources/*.yaml
   find <out> \( -name '*.bak' -o -name '*~' -o -name '*.orig' \)
   test $(( $(grep -c '^```' <out>/MIGRATION-NOTES.md) % 2 )) -eq 0 || echo 'FAIL: unbalanced code fence'
   ```
5. Coverage: every resource address in `migrate-set.json` appears in a CR, a parent consolidation, `class_a`, or `unsupported` with a reason — run the coverage diff in `references/validate-all.md` §9 → exit 0 (`missing=[]`, `extra=[]`, no bare module tokens). Quote counts only from its output.

Success: all of the above clean, report.html renders with checkpoints, and every gap (no tfstate, no cluster, unverified field, check not run) is stated in MIGRATION-NOTES §8 rather than hidden. A check that could not run is never reported as passed.

## Tips

- [2026-12] An exit 0 without a cluster is not evidence of CRD-field validity: trust validate-all only when it prints `VALIDATION MODE: full`, and pass `--validate=strict` to every `kubectl apply --dry-run=server` (the server's default `Warn` level accepts unknown fields).
- [2026-12] Self-serve RGDs need per-instance identifiers; immutable fields may use `${schema.spec.*}` with a create-time-only description, never sibling status.
- [2026-12] Stacks often mix `aws_*` with `kubernetes_*` resources in separate files; classify the latter as out of scope instead of omitting them.
- [2026-12] The report renderer exits 0 with empty sections when decisions.json uses wrong keys; always grep the rendered HTML.
- [2026-12] IAM Policy adoption resolves only by `arn`; Secrets Manager Secret needs both `name` and `id` (full ARN).
- [2026-12] Line-based repository checkers read one line at a time: keep each `terraform state rm|apply|destroy` phrase on the same physical line as its negation, and never quote the report's empty-section sentinel or secret-marker strings in decisions.json/MIGRATION-NOTES prose (describe them).
- [2026-12] Module-sourced resources are addressed `module.<call>.<type>.<name>`; a coverage check that ignores `hcl.modules[]` reports every module resource as missing.
- [2026-12] Count matches in report.html with `grep -o … | wc -l`; `grep -c` counts lines and the HTML may be one long line.
