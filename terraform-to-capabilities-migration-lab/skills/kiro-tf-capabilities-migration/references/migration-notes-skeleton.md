# MIGRATION-NOTES.md skeleton

Copy this skeleton when writing `MIGRATION-NOTES.md`. It fixes the document's shape so the
authored content is only judgement (permission gaps, cross-boundary dependencies, limitations),
never boilerplate.

**What belongs where — author each decision once:**

| Artifact | Sole responsibility | Must NOT contain |
|---|---|---|
| `decisions.json` → `report.html` | phase-by-phase decision record, needs-attention items, operator responses | operator runbook commands, developer usage instructions |
| `MIGRATION-NOTES.md` | operator-actionable content: apply order, verification, controllers, IAM/RBAC alerts, unsupported attributes/resources, rollback, validation limitations. On the Create_Path it is also the developer contract for the published abstraction (what each schema field means, which fields are create-time-only) | a re-narration of Phase 1–4 decisions — link `report.html` instead |
| Chat Phase_Checkpoint summary | the pause itself | — |

**Rules:**

1. Copy the structure below verbatim (the content between the four-backtick fences, not the
   fences themselves). **Eight sections**, in this order, with these headings. Sections are not
   added, dropped, renumbered or reordered — when a section is nearly empty for the stack at
   hand, say so in one line. MIGRATION-NOTES.md ends after §8; the AUTHOR NOTES are not copied.
2. Replace every `<FILL: …>` marker. Markers marked `[adopt]` / `[create]` apply to that path
   only; for `--mode both`, write one notes file with both variants labelled. Each marker
   states what is wanted and a byte ceiling (a ceiling, not a target).
3. Text outside the markers is boilerplate — reproduce it, do not rewrite it. Never delete
   boilerplate to hit a size number.
4. Decide each section's content before writing; the authored (`<FILL:>`) content should stay
   around ≤ 5–6 KB. Authored content well beyond that, or a section over its own ceiling,
   means the phase narrative leaked in.
5. Never print secret values or tfstate contents in the notes.
6. **Several RGDs** (multi-module stack, or one module split along logical units): write ONE
   MIGRATION-NOTES.md. §1 gives one combined cross-RGD apply order (producer RGDs first, with
   the producer-status jsonpath each consumer instance needs — `references/rgd-contracts.md`
   § Multi-module and multi-RGD stacks); on the Create_Path add one "Developer contract" block
   per RGD; §2–§5 are the union of Kinds, controllers, permissions and RBAC groups across RGDs;
   §6–§8 list items per RGD where they differ. Per-RGD notes files are not forbidden, but the
   single file is the default.

**Verify after writing** (code fences balanced — an odd count means a fence was left open):
```bash
test $(( $(grep -c '^```' <out>/MIGRATION-NOTES.md) % 2 )) -eq 0 || echo 'FAIL: unbalanced code fence'
grep -c '<FILL' <out>/MIGRATION-NOTES.md   # expect 0
```

**Generality.** The skeleton is stack-independent. Section 3 scales with the number of ACK
services; section 4 takes one row per service; section 6 grows with what had no ACK
equivalent. When a whole service has no controller (e.g. no `redshift` or `lakeformation`
controller), section 6 is the most important section and the cross-boundary warning is
mandatory.

---

## AUTHOR NOTES — not copied into output

### Budget summary

| Section | Authored budget |
|---|---|
| Header | ~200 B |
| 1 Apply order | ~400 B |
| 1 Developer contract [create] | ~1.2 KB |
| 2 Validation | ~400 B + the `$K` list |
| 3 Controllers | ~100 B per service |
| 4 Permissions | ~300 B per service row + ~500 B prose |
| 5 KRO RBAC | ~250 B |
| 6 Unsupported | ~2.1 KB (the judgement-heavy section) |
| 7 Rollback | ~650 B |
| 8 Validation limitations | one line, or ~800 B plus any candidate field lists |

Budgets apply only to `<FILL:>` content; reproduced boilerplate (~5 KB) is fixed text, so a
correct file lands around 9–11 KB on a 5-service stack. Check content against the per-marker
ceilings, never against the file size.

**One duplication is deliberate.** The `<plural>.<group>` list appears in both section 2 and
section 7: the rollback block must stand alone in a fresh shell, because an operator pasting
only that block would otherwise run `kubectl get` against an empty variable and wrongly
conclude no CRs remain.

---

## The skeleton

````markdown
# Operator runbook — `<RGD-NAME>` (<Adopt_Path|Create_Path>)

Context `<CTX>` · region `<REGION>` · namespace `<NS>` · account `<ACCT>`
Platform: ACK `<ACK-VER>`, KRO `<KRO-VER>` (<EKS managed capabilities | self-managed>)

> Decision record and resource graph: see `report.html` § Phase decisions.

---

## 1. Apply order

Files under `<mode>/<rgd>/resources/` are **review-only** previews — do not apply them. The
RGD is the source of truth; KRO creates the ACK CRs itself.

```bash
cd migration-output/<mode>/<rgd>
kubectl --context <CTX> apply -f rgd.yaml

# Wait for Active BEFORE applying the instance
kubectl --context <CTX> get resourcegraphdefinition <RGD-NAME> -o jsonpath='{.status.state}'
```

Expect `Active`. `Inactive` means the graph was rejected and **no instance can reconcile** —
check `GraphAccepted` in `status.conditions` and fix the RGD first.

```bash
kubectl --context <CTX> apply -f instance.yaml
kubectl --context <CTX> -n <NS> get <lowercase-kind> <instance-name> -w
```

<FILL: one short paragraph, <=400 B — the adoption-vs-creation caveat for THIS mode. For
adopt: lookup resolves via adoption-fields and a wrong key fails silently as NotFound, so
section 2 is mandatory. For create: resources are created fresh, so watch for partial graphs.>

### Developer contract [create]

<FILL: [create] only, <=1.2 KB, counted against THIS ceiling, not against Section 1. One table
row per schema.spec field: `field | type/default | meaning (TF variable) | create-time-only?`.
Then one line: changing a create-time-only field means deleting and recreating the instance.
Omit this sub-block entirely on the Adopt_Path.>

---

## 2. Post-apply validation

<FILL: one sentence, <=200 B — the conditions that must hold per CR.
[adopt] READY: True, a populated status.ackResourceMetadata.arn (proof the LIVE object was
resolved, not created), and ACK.ResourceSynced: True.
[create] READY: True, ARN populated after creation, ACK.ResourceSynced: True; the instance
status fields (endpoints/ARNs) populated.>

```bash
K=<comma-separated <plural>.<group> for every generated Kind — take verbatim from
  migrate-set.json cluster.ack_crds[] or decisions.json adopted_resources[]; do NOT pluralize by hand.
  Offline with both empty: use the Known CRD Plurals table in references/ack/aws-to-ack-mappings.md
  and list the plurals as unverified in section 8>

kubectl --context <CTX> -n <NS> get $K

kubectl --context <CTX> -n <NS> get $K \
  -o custom-columns='KIND:.kind,NAME:.metadata.name,ARN:.status.ackResourceMetadata.arn,SYNCED:.status.conditions[?(@.type=="ACK.ResourceSynced")].status'

kubectl --context <CTX> -n <NS> get <lowercase-kind> <instance-name> -o yaml
```

<FILL: one sentence, <=200 B — what an empty ARN column means and the first thing to recheck
([adopt] the adoption-fields key; [create] IAM permissions / ACK.Recoverable message).>

Diagnosis command for any CR not `READY: True`:

```bash
kubectl describe <kind> <name> | grep -A3 "ACK.Recoverable"
```

`ACK.Recoverable=True` → transient (IAM propagation, ordering); retry.
`ACK.Terminal=True` → spec invalid or unmatchable; it will never self-heal.

---

## 3. Required ACK controllers

<FILL: one sentence naming every service and its Kinds, <=100 B per service. Derive the
service set from the generated CRs' apiVersion groups (the part before
.services.k8s.aws; [adopt] decisions.json -> adopted_resources[].group). All must be running before the instance, or the CRDs will not exist and
the RGD will not go Active.>

```bash
kubectl --context <CTX> get crd | grep -E '<pipe-joined plurals>' | grep services.k8s.aws
```

---

## 4. Permissions — ALERT ONLY

[adopt] Adoption needs **read/describe** to resolve the live object, plus the normal
**write/tag** actions once ACK manages it. [create] Creation needs **create/write/tag** plus
read/describe for every service. Per-service actions: `references/ack/controller-permissions.md`. No IAM policy JSON is generated here — the ACK capability role is
managed externally<FILL: <=120 B — if EKS managed capabilities, add that it is managed for you>.

| Service | Read/describe | Create/write/tag | AWS managed policy | Flag |
|---|---|---|---|---|
<FILL: ONE ROW PER SERVICE, <=300 B per row. This is judgement work and the reason this
section is not scriptable: name the specific API actions, then state whether a common AWS
managed policy covers them. Mark **FLAG** only for a service with a real gap — no narrow
managed-policy fit, an action missing from the usual policy, or a permission (e.g.
iam:PassRole) that no managed policy ever grants. Do NOT flag a service that a standard
policy covers cleanly.>

<FILL: 1–2 sentences, <=400 B — name ONLY the flagged services, give the failure signature an
operator would actually see, and say to raise it with the capability-role owner rather than
hand-editing CRs. If nothing is flagged, write one line saying standard managed policies
cover every service on this stack.>

---

## 5. KRO Kubernetes RBAC — informational

Two independent authorization layers, failing differently:

| Layer | Governs | Identity | Failure signature |
|---|---|---|---|
| AWS IAM | calls to the AWS API | ACK controller role (per service) | `AccessDenied` in the CR's `ACK.Recoverable`/`ACK.Terminal` condition |
| Kubernetes RBAC | get/list/watch/create/update on CRDs and CRs *inside* the cluster | KRO controller role | `cannot get resource ... is forbidden` on the RGD; no CRs ever appear |

KRO — not you — creates the ACK CRs while reconciling the RGD, so without RBAC on those API
groups reconciliation stops before a single AWS call is attempted. The groups involved:
<FILL: the distinct API groups, one line, from the generated CRs' apiVersion groups>.

Grant it either way: an **EKS access entry** for the KRO controller role, or a scoped
**ClusterRole + ClusterRoleBinding** over those groups.

**This is most relevant to SELF-MANAGED ACK/KRO deployments.** <FILL: <=250 B — state what
THIS cluster runs. On EKS Auto Mode managed capabilities, KRO's RBAC and the ACK capability
role are provisioned automatically, so no action is expected and this is a check-only-if-
forbidden item.>

---

## 6. Unsupported TF attributes and resources

### Attributes with no live-CRD equivalent — deliberately omitted

<FILL: <=600 B. Group by reason, do not list one bullet per attribute: (a) absent from the
live CRD — name them and say in one clause why dropping them is safe; (b) present but
immutable — name them and give the consequence of having written them; (c) any attribute a
reader would WRONGLY assume was dropped but which was in fact renamed to its ACK equivalent —
state the mapping. Omit any sub-case that does not apply.>

### Type-mismatch omissions

<FILL: <=500 B — any field that EXISTS on the CRD but could not be populated because its type
differs from the tfstate value (e.g. a SecretKeyReference pointing at a Kubernetes Secret
rather than a plain string). State what is untouched as a result, and what the operator would
have to do to let ACK manage it later. Write "None." if there are none.>

### Retained in Terraform (NOT migrated)

<FILL: <=400 B — the excluded addresses grouped by reason, from decisions.json -> class_a and
unsupported: Class A foundation ([adopt]), no ACK equivalent, TF-only pseudo-resources, and
"out of scope: native Kubernetes (stays in Terraform/kubectl)" for kubernetes_*/helm_*
resources. One clause per reason, listing the addresses compactly.>

<FILL: ⚠️ MANDATORY WHENEVER ANYTHING WAS EXCLUDED — a blockquote, <=600 B, naming every
CROSS-BOUNDARY DEPENDENCY: a migrated resource that still depends on something left behind
(e.g. a Pod Identity Association naming a ServiceAccount still created by Terraform's
kubernetes provider, or a DB password still generated by random_password).
This is the highest-value content in the document and exists nowhere in the input data — it
cannot be derived, only reasoned about. Name the adopted resource, the retained object it
needs, what breaks if that object is destroyed or renamed, and the fact that the CR may still
report READY: True while the application is broken. Scales with the stack: a warehouse stack
with no redshift/lakeformation controller will have several of these, and they matter more
than every other section combined. Write "No cross-boundary dependencies." ONLY if every
adopted resource is self-contained.>

---

## 7. Rollback

**Terraform state is never modified by this migration.** `terraform.tfstate` remains a valid
rollback backup.

<FILL: [adopt] one sentence, <=300 B — why rollback is safe by construction, naming the two
mechanisms actually used: deletion-policy retain on every CR, and whether ownerReferences was
omitted. After adoption Terraform and ACK co-manage the same live resources.
[create] one sentence, <=300 B — rollback is DESTRUCTIVE: no deletion-policy retain is set, so
deleting the instance deletes the AWS resources ACK created (including data in databases);
snapshot or export first if the data matters.>

```bash
# 1. Delete the instance — [adopt] removes the ACK CRs, AWS resources survive (retain)
#                           [create] removes the ACK CRs AND deletes the AWS resources
kubectl --context <CTX> -n <NS> delete <lowercase-kind> <instance-name>

# 2. Confirm no ACK CRs remain
K=<repeat the full plural.group list from section 2 — do NOT write "reuse $K", this block
  must stand alone in a fresh shell>
kubectl --context <CTX> -n <NS> get $K

# 3. Remove the abstraction
kubectl --context <CTX> delete resourcegraphdefinition <RGD-NAME>
```

> ⚠️ **Do not run `terraform apply` or `terraform destroy` against resources ACK manages.**
> <FILL: <=350 B — [adopt] both controllers believe they own the resource, giving drift flapping
> or, with destroy, deletion of live infrastructure that ACK then reports as NotFound.
> [create] the Terraform stack and the ACK-created copy are separate resources; name any
> name collisions to avoid. End with the rule: one owner per resource.>

---

## 8. Validation limitations

<FILL: write "None — all validators ran against cluster <CTX>." ONLY when the environment
preflight found kubectl and a reachable cluster and validate-all printed `VALIDATION MODE: full`. Otherwise, <=800 B plus candidate field lists, one
bullet per gap: (a) inputs missing (e.g. no tfstate → Adopt_Path not run, no IDs invented);
(b) each validator that did not run or ran degraded (server-side dry-run skipped, spec fields
NOT verified against a live CRD, CRD inventory empty, CEL grammar compile skipped, report.html not rendered); (c) the fields
written or omitted on contract snapshots only, Kinds whose fields came from the upstream CRD
("upstream main, installed version may differ"), and for each Kind with no CRD source its
candidate field list for the operator to verify and paste (may be non-functional until then);
(d) untested kro behaviour relied on (references to `includeWhen`-gated resources, cycle-break
ARNs); (e) the exact command(s) to re-run once a cluster
is available, e.g. `python3 /tmp/tfmig/validate_all.py --output <out> --modes <mode> --contract <skill-root>/references/authoring-contract.json --crds /tmp/crds.json --context <CTX>` (procedure: the skill's references/validate-all.md).>
````
