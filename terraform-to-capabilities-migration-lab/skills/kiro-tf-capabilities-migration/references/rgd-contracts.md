# RGD contracts (Adopt_Path and Create_Path) and traceability labels

## Contents
1. Adopt_Path RGD contract (brownfield)
2. Create_Path RGD contract (greenfield)
3. Immutable ACK fields in RGD templates
4. Traceability labels and annotations
5. Comments in instance files
6. Dependency wiring and YAML quoting in resources/*.yaml
7. CR names, ids and filenames (single and same-Kind multiples)
8. Multi-module and multi-RGD stacks

## 1. Adopt_Path RGD contract
The adopt RGD is **parameterized on the AWS resource IDs**; `instance.yaml` supplies them. One
adopt RGD can migrate the same stack shape in another account or region with a new instance.

```yaml
# Generated for kro kro.run/v1alpha1 (target controller image: kro <version>)
apiVersion: kro.run/v1alpha1
kind: ResourceGraphDefinition
metadata:
  name: <rgd-name>-adopt
  labels:
    rekoncile.io/source-type: terraform
    rekoncile.io/source-path: <relative-tf-dir-with-slashes-replaced-by-dashes>
    rekoncile.io/mode: adopt
spec:
  schema:
    apiVersion: v1alpha1
    kind: <PascalCaseName>Adopt
    spec:
      # one string per adopted resource (the AWS ID/ARN the adoption-fields lookup uses)
      dbIdentifier: string | required=true description="create-time-only; changing it requires delete and recreate"
      iamRoleName: string | required=true
      iamPolicyARN: string | required=true
      region: string | required=true
    status:
      dbInstanceARN: ${dbInstance.status.ackResourceMetadata.arn}
      roleARN: ${role.status.ackResourceMetadata.arn}
  resources:
    - id: dbInstance
      template:
        apiVersion: rds.services.k8s.aws/v1alpha1
        kind: DBInstance
        metadata:
          name: <migration-name>-db-instance
          namespace: ${schema.metadata.namespace}
          labels:
            rekoncile.io/tf-type: aws_db_instance
            rekoncile.io/rgd: <rgd-name>-adopt
            rekoncile.io/mode: adopt
          annotations:
            services.k8s.aws/adoption-policy: adopt
            services.k8s.aws/adoption-fields: '{"dbInstanceIdentifier":"${schema.spec.dbIdentifier}"}'
            services.k8s.aws/deletion-policy: retain
            services.k8s.aws/region: ${schema.spec.region}
            rekoncile.io/from-tf-address: aws_db_instance.this
        spec:   # adopt: CRD-required minimum
          dbInstanceIdentifier: ${schema.spec.dbIdentifier}
          engine: postgres
          dbInstanceClass: db.t4g.micro
```
`engine`/`dbInstanceClass` above are tfstate values identical for every instance of this
stack shape; parameterize them too if they vary between environments.

**Adopt instance.yaml** — literal values from tfstate; comments optional and short (ratio applies):
```yaml
apiVersion: kro.run/v1alpha1
kind: <PascalCaseName>Adopt
metadata:
  name: <name>
  namespace: <namespace>
  labels:
    rekoncile.io/source-type: terraform
    rekoncile.io/source-path: <relative-tf-dir-with-slashes-replaced-by-dashes>
spec:
  dbIdentifier: webapp-rds   # create-time-only
  iamRoleName: webapp-rds-app
  iamPolicyARN: arn:aws:iam::<acct>:policy/webapp-rds-db
  region: us-west-2
```

## 2. Create_Path RGD contract
The create RGD is a **self-serve blueprint parameterized on Terraform variables**, not AWS IDs.
Developers set a name plus optional knobs; the RGD provisions from scratch.

```yaml
apiVersion: kro.run/v1alpha1
kind: ResourceGraphDefinition
metadata:
  name: <rgd-name>-create
  labels:
    rekoncile.io/source-type: terraform
    rekoncile.io/source-path: <relative-tf-dir-with-slashes-replaced-by-dashes>
    rekoncile.io/mode: create
spec:
  schema:
    apiVersion: v1alpha1
    kind: <PascalCaseName>
    spec:
      # one field per Terraform variable; type, default and description preserved
      appName: string | required=true description="create-time-only; used in AWS resource names"
      dbInstanceClass: string | default="db.t4g.medium"
      dbAllocatedStorage: integer | default=20
    status:
      dbEndpoint: ${dbInstance.status.?endpoint.?address.orValue("")}
      dbInstanceARN: ${dbInstance.status.ackResourceMetadata.arn}
  resources:
    - id: dbInstance
      template:
        apiVersion: rds.services.k8s.aws/v1alpha1
        kind: DBInstance
        metadata:
          name: ${schema.spec.appName}-db-instance
          namespace: ${schema.metadata.namespace}
          labels:
            rekoncile.io/tf-type: aws_db_instance
            rekoncile.io/rgd: <rgd-name>-create
            rekoncile.io/mode: create
          annotations:
            rekoncile.io/from-tf-address: aws_db_instance.this
        spec:
          dbInstanceIdentifier: ${schema.spec.appName}-rds
          dbInstanceClass: ${schema.spec.dbInstanceClass}
          allocatedStorage: ${schema.spec.dbAllocatedStorage}
          engine: postgres
```
No `services.k8s.aws/adoption-*` or `deletion-policy` annotations on any create template.

**Create instance.yaml** — example values that satisfy every required field:
```yaml
apiVersion: kro.run/v1alpha1
kind: <PascalCaseName>
metadata:
  name: <name>
  namespace: <namespace>
  labels:
    rekoncile.io/source-type: terraform
    rekoncile.io/source-path: <relative-tf-dir-with-slashes-replaced-by-dashes>
spec:
  appName: greenfield   # create-time-only
  dbInstanceClass: db.t4g.medium
```

## 3. Immutable ACK fields in RGD templates
Fields with `x-kubernetes-validations: self == oldSelf` (e.g. `Secret.spec.name`,
`DBInstance.spec.dbInstanceIdentifier`, `DBInstance.spec.availabilityZone`; enumerate per CRD):

| Source of the value | Allowed? |
|---|---|
| literal, same for every instance | yes |
| `${schema.spec.<f>}` alone or concatenated with literals / other `schema.spec` fields, where `<f>`'s `description` says create-time-only and instance.yaml + MIGRATION-NOTES state that a change means delete and recreate | yes (both paths) |
| sibling status (`${x.status.…}`) or any derived/mutable value | never |

Changing such an instance field later is rejected by the ACK CRD. Whether kro can enforce
immutability on the instance schema itself is unverified; do not emit an immutability marker.
This holds on both paths; on the Adopt_Path the literal comes from tfstate via instance.yaml.

```yaml
# before (breaks reuse: every instance would collide on one identifier)
dbInstanceIdentifier: webapp-rds
# after
schema:
  spec:
    dbIdentifier: string | required=true description="create-time-only; changing it requires delete and recreate"
...
        dbInstanceIdentifier: ${schema.spec.dbIdentifier}
```

A canonical field that replaces a derived Terraform `local` (e.g. `name = "${var.app}-${var.env}"`)
becomes `required=true`, with the derived value as the example in instance.yaml. Whether a
SimpleSchema `default` can compose other `schema.spec` fields was not tested; do not rely on it,
and do not state it is impossible.

## 4. Traceability labels and annotations
**RGD `metadata.labels`:** `rekoncile.io/source-type: terraform`; `rekoncile.io/source-path`
(the source path with every `/` replaced by `-`, e.g. `module-5/rds-tf-baseline` →
`module-5-rds-tf-baseline`; `/` is illegal in label values; a root-level source directory `.`
becomes `root`, since a label value must start and end alphanumeric and is at most 63
characters); `rekoncile.io/mode`;
optional `rekoncile.io/tf-module` (e.g. `vpc`, `root`). Sanitizing can collide (`a/b-c` and
`a-b/c` both give `a-b-c`) and long paths exceed 63 characters: when two RGDs in one output would
share a value, or it exceeds 63 characters, truncate to 56 characters and append `-` plus the
first 6 hex characters of the path's sha1
(`python3 -c "import hashlib,sys;print(hashlib.sha1(sys.argv[1].encode()).hexdigest()[:6])" <path>`),
and record the original path in decisions.json.

**Each template and rendered CR `metadata.labels`:** `rekoncile.io/tf-type` (e.g. `aws_vpc`),
`rekoncile.io/rgd`, `rekoncile.io/mode`. Label values must match `[A-Za-z0-9._-]` and start/end
alphanumeric — never put a raw TF address (brackets, dots) in a label.

**Each rendered CR `metadata.annotations`:** `rekoncile.io/from-tf-address` (exact address,
e.g. `module.vpc.aws_vpc.this[0]`) and `rekoncile.io/tf-attributes` (JSON map
`{"spec.cidrBlocks[0]":"attributes.cidr_block"}` for every populated field). The latter is for a
human auditing a CR against Terraform; nothing machine-reads it.

**No literal dollar-brace in prose.** Annotation, label and `description=` text is scanned for
`${…}` like any template string (validate-all §5, §10b), and kro is assumed to parse it too (the
`rekoncile.io/depends-on-<id>` ordering premise relies on that). Paraphrase Terraform
interpolation instead of quoting it:
```yaml
# before: UNKNOWN-ID 'var'
rekoncile.io/tf-attributes: '{"spec.name":"${var.app_name}-data"}'
# after
rekoncile.io/tf-attributes: '{"spec.name":"var.app_name + -data"}'
```
The only `${…}` allowed in an annotation is real CEL (adoption-fields schema refs, depends-on
sibling refs).

**`from-tf-address` on Create_Path templates of a reused module:** a module-relative literal
(`aws_db_instance.this`) is not a state address once the module is called more than once. Write
the mixed-text CEL form of §8c or omit the annotation and record the omission; a
single-instance literal stays allowed.

## 5. Comments in instance files
Rule: `authoring-contract.json` → `rgd_template_rules.comment_budget` (single source). In short:
every `instance*.yaml` (`instance.yaml`, `instance-<env>.yaml`) is held to the 10% ratio; comments
are optional, at most one short trailing comment per literal, no whole-line comments, no secret
values. Provenance goes in the CR annotations, decisions.json or MIGRATION-NOTES §6. Measure with
`references/comment-budget-check.md`.

## 6. Dependency wiring and YAML quoting in resources/*.yaml
- **Reference siblings, do not recompute their identifiers.** kro infers ordering only from
  references. When a template needs a sibling's name, subnet group, SG id or role ARN, write
  `${<sib>.spec.name}` / `${<sib>.status…}`, not the literal string again:
  ```yaml
  # before: no reference, so kro infers no edge to the subnet group
  dbSubnetGroupName: "${schema.spec.appName}-db-subnets"
  # after: explicit edge to the sibling
  dbSubnetGroupName: "${dbSubnetGroup.spec.name}"
  ```
  Sibling status references in template spec fields are expected; only `readyWhen` is
  scope-limited. validate-all cannot detect a missing edge, so check this by reading.
- **Cycle exception.** When references in both directions would form a cycle (SQS queue
  `redrivePolicy` → DLQ ARN while the DLQ `redriveAllowPolicy` → queue ARN; a policy that needs
  its own resource's ARN), kro's docs say the RGD fails validation with `circular dependency
  detected` [cite: https://kro.run/docs/concepts/rgd/static-type-checking/] (not observed here). Build exactly ONE side's name-deterministic ARN
  from `schema.spec` parts and flag it in `needs_attention` — rule, quoted example, shared
  edges, S3 ARNs, opaque-ID cycles and Terraform-retained producers:
  `references/kro/rgd-reference.md` § Breaking a reference cycle. Discover cycles with
  `references/validate-all.md` §10; prove the RGD acyclic with §10b.
- **Cross-resource values inside strings** (a `redrivePolicy` JSON holding the DLQ ARN, a Lambda
  environment variable holding a queue URL) are written as mixed-text templates or CEL concatenation of the
  sibling's status, so the ordering edge survives:
  ```yaml
  redrivePolicy: '{"deadLetterTargetArn":"${deadLetterQueue.status.queueARN}","maxReceiveCount":5}'
  environment:
    variables:
      QUEUE_URL: "${queue.status.queueURL}"
  ```
  The single-quoted mixed-text form is the one tested for `adoption-fields` (§1); for a whole-CEL
  expression, single-quoted CEL string literals (`${'{"a":"' + x.status.arn + '"}'}`) avoid
  nested double-quote collisions (untested; mark `# VERIFY` once per RGD). `queueARN`/`queueURL` are SQS Queue
  status fields on upstream main (`references/offline-crd-snapshot.json`).
- **Quoting applies to every `${…}` in `resources/*.yaml` too**, not only `rgd.yaml`: quote
  every such value — double-quoted with escaped inner quotes by default; a single-quoted outer
  scalar is allowed for JSON-text values (both offline-validated only):
  ```yaml
  # before (YAML parse error: flow mapping)
  tags: ${[{"key": "env", "value": schema.spec.env}]}
  # after
  tags: "${[{\"key\": \"env\", \"value\": schema.spec.env}]}"
  ```
  Full rules: `references/kro/rgd-reference.md` § YAML Quoting Rules.
- **Adoption-fields CEL-JSON:** the single-quoted scalar form in §1
  (`'{"dbInstanceIdentifier":"${schema.spec.dbIdentifier}"}'`) is the offline-tested form.

## 7. CR names, ids and filenames (single and same-Kind multiples)
Binding rules: `authoring-contract.json` → `naming_conventions`. Summary:

| Case | `metadata.name` in the template | `resources/` filename |
|---|---|---|
| Adopt_Path, one instance of the stack | static `<migration-name>-<kind-kebab-case>` | `<kind-kebab-case>.yaml` |
| Create_Path RGD | `${schema.spec.<nameField>}-<kind-kebab-case>` from Phase 2 onward | `<kind-kebab-case>.yaml`, showing the name resolved with the instance.yaml example value |
| Adopt RGD backing several module instances | `${schema.metadata.name}-<suffix>` (§8 c) | per instance example |

A fixed name on the Create_Path would make a second instance of the same RGD try to create the
same Kubernetes object.

**Several CRs of one Kind** (three IAM Roles, two Secrets, a queue plus its DLQ): derive one
token per CR from its role or Terraform resource name, and use it identically everywhere.

| Item | Rule | Example (TF `aws_iam_role.node`, `aws_sqs_queue.dlq`) |
|---|---|---|
| schema field | camelCase role prepended to the canonical name (its first letter capitalised) | `iamRoleName` → `nodeIamRoleName`; `smSecretName` → `ledgerDbSmSecretName` |
| resource `id` | distinct camelCase id | `nodeRole`; `queue` and `deadLetterQueue` |
| CR name | `<prefix>-<role>-<kind-kebab-case>` | `${schema.spec.appName}-node-role` |
| filename | kebab-case of the resource id (written by `references/render-resources.md`) — so pick ids that read `<role><Kind>` | `node-role.yaml`, `dead-letter-queue.yaml`; an unprefixed id `queue` gives `queue.yaml` |

**No canonical entry** (three SQS queue names, two log groups): use `<roleToken><Attr>` —
`ordersQueueName`, `dlqQueueName` — with the role token identical across schema field, id, CR
name and filename. A CR `metadata.name` concatenating several schema fields
(`"${schema.spec.project}-${schema.spec.workspace}-queue"`, mirroring a two-part Terraform local)
is acceptable; note it under Needs Attention. These are validated defaults, not exclusive
schemes.

Log each derived name in decisions.json. Only attributes listed in
`canonical_schema_spec_field_names` get dedicated schema fields; other names stay inline
concatenations such as `${schema.spec.appName}-worker`. Whether the unprefixed canonical name
would collide was not tested, and nested-object schema alternatives were not tried — neither is
forbidden.

## 8. Multi-module and multi-RGD stacks
The documented approach for roots made of several module calls (one RGD per module or logical
unit). It is not proof that kro cannot do it another way.

**a. Inter-module edges.** discover emits module→module `cross_refs` (`source: hcl-module`,
`references/discover.md`) and records `count`/`for_each` on `hcl.modules[]`. If those entries are
missing (older discover program), read the root module blocks for `module.<x>.<output>`
references by hand.

**b. Edges that cross an RGD boundary** become a required `schema.spec` input on the consuming
RGD. Record each in decisions.json `needs_attention`; in MIGRATION-NOTES §1 give the apply order
and the producer-status jsonpath that fills the input:
```yaml
# consumer RGD (app) — vpcID comes from the network RGD's instance status
schema:
  spec:
    vpcID: string | required=true description="from network instance: .status.vpcID"
```
```bash
kubectl -n <ns> get network <network-instance> -o jsonpath='{.status.vpcID}'   # paste into app instance.yaml
```
A bidirectional cross-RGD dependency gets inputs on both sides and a documented two-pass apply
(apply both with a placeholder, then re-apply the first with the second's status value).
Placeholder provenance goes in the input's `description=` or MIGRATION-NOTES §1, never a
trailing instance comment. Splitting a cycle through AWS-assigned opaque IDs (subnet, route
table, NAT, SG) across two RGDs this way is an untested option
(`references/kro/rgd-reference.md` § Breaking a reference cycle). When the producer stays in
Terraform (Class A, or not migrated), there is no producer instance: the consumer input is
filled with the tfstate literal in instance.yaml.

**c. A module called more than once** (`for_each`/`count` on the module call, or several calls
with the same `source`; applies to the Create_Path too): list the keys from the variable default
or tfvars and write one `instance-<key>.yaml` per key — §9 counts the module call once and does
not check per-key coverage. In adopt mode: one RGD with a `schema.spec` field naming the module
instance, CR names `${schema.metadata.name}-<suffix>`, and `rekoncile.io/from-tf-address` built
as mixed-text CEL — not cluster-verified:
```yaml
metadata:
  name: "${schema.metadata.name}-queue"
  annotations:
    rekoncile.io/from-tf-address: "module.${schema.spec.moduleInstance}.aws_sqs_queue.this"
```
For keyed instances put the key in the field value (`moduleInstance: 'workers["billing"]'`) so
the annotation renders `module.workers["billing"].aws_sqs_queue.this`.
A consolidated inline IAM policy whose structure differs per instance becomes a `schema.spec`
string input (e.g. `inlinePolicyDocument`) holding that instance's document copied verbatim from
tfstate/HCL into instance.yaml — never authored or widened — and is flagged in
`needs_attention` (assumption, untested).

**d. Coverage addresses** for module-sourced resources are `module.<call>.<type>.<name>[<index>]`,
resolved through `hcl.modules[]` (`references/validate-all.md` §9).

**e. `count` > 1 on a resource** → one `forEach` resource id; siblings use collection references
(`${subnets.map(s, s.status.subnetID)}`). Referencing one member from a sibling with
`${subnets.filter(s, s.spec.availabilityZone == schema.spec.az)[0].status.subnetID}` is untested
— mark it `# VERIFY` (files under ~2 KB: the `rekoncile.io/tf-attributes` annotation) and list it
under `needs_attention` (`references/known-limitations.md` § Constructs Not Verifiable Offline):
```yaml
# VERIFY: forEach member selected with .filter()[0] (untested on a live kro)
subnetID: "${subnets.filter(s, s.spec.availabilityZone == schema.spec.az)[0].status.subnetID}"
```
Syntax: `references/kro/creation/hcl-to-rgd.md` § 5 (`count` / `for_each` → `forEach`).

**f. Cross-RGD wiring is provisional until every RGD exists.** The cross-RGD inputs recorded in
Phase 1 (§8b) name producer status fields before the producer RGD is authored. After all RGDs
exist, check each consumer input's producer status field against the producer `rgd.yaml`
`schema.status` and fix either side (seen in one stack; low confidence).

**g. Cycles across RGDs** are cut at the root composing RGD as well as in the children: re-apply
the same one-sided cut there (`references/kro/rgd-reference.md` § Breaking a reference cycle).
