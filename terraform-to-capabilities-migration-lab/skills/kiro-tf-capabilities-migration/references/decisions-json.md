# decisions.json — the checkpoint record consumed by render-report

## Purpose
`decisions.json` records each Phase_Checkpoint (decisions, needs-attention items, operator
response) plus the classification lists. `references/render-report.md` turns it into
report.html; the operator-run adoption verification (`references/grounding-and-report.md` §6)
reads its `adopted_resources`. The shape below is exactly what the renderer reads.

## Shape
```json
{
  "path": "adopt | create | both",
  "checkpoints": [
    { "phase": "Phase 1 (Create_Path) — Parse HCL",
      "decisions": [ { "title": "Preflight", "detail": "No tfstate; kubectl absent; degraded validation." } ],
      "needs_attention": [ "Adopt_Path not run: no tfstate supplied — no IDs invented." ],
      "operator_response": "Confirm",
      "operator_notes": "" }
  ],
  "class_a": [ "aws_eks_cluster.this" ],
  "class_b": [ "aws_db_instance.this" ],
  "unsupported": [ { "address": "kubernetes_deployment.app", "reason": "out of scope: native Kubernetes (stays in Terraform/kubectl)" } ],
  "consolidated_into_parent": { "aws_iam_role_policy_attachment.app": { "parent": "aws_iam_role.app", "field": "Role.spec.policies" },
                                "aws_secretsmanager_secret_version.db": { "parent": "aws_secretsmanager_secret.db", "field": "Secret.spec.secretString", "omitted": true } },
  "data_sources_ignored": [ "data.aws_caller_identity.current" ],
  "resource_groups": [ { "name": "rds-webapp", "resources": [ "aws_db_instance.this" ] } ],
  "adopted_resources": [ { "address": "aws_db_instance.this", "group": "rds.services.k8s.aws", "version": "v1alpha1",
                           "plural": "dbinstances", "namespace": "webapp", "name": "rds-webapp-adopt-db-instance", "kind": "DBInstance" } ]
}
```

| Key | Required shape | Common wrong guess |
|---|---|---|
| `checkpoints` | array of phase records | `phases` |
| `checkpoints[].decisions` | array of `{title, detail}` objects | plain strings |
| `checkpoints[].phase` | string | integer |
| `checkpoints[].needs_attention` | array of strings | objects |
| `checkpoints[].operator_response` | `Confirm` \| `Correct` \| `Proceed` | free text |
| `class_a` / `class_b` | arrays of TF address strings | omitted |
| `unsupported` | array of `{address, reason}` | strings |
| `consolidated_into_parent` | object `{<child address>: {parent: <address>, field: <Kind.spec.field>, omitted?: true}}` | an invented key name, or listing the child in `class_b` |
| `data_sources_ignored` | array of `data.<type>.<name>` addresses resolved into literals/schema fields | omitted (then the coverage diff reports them missing) |
| `resource_groups` | array of `{name, resources: [addr]}` | omitted |
| `path` | `adopt` \| `create` \| `both` | `mode` |
| `adopted_resources` (Adopt_Path) | `{address, group, version, plural, namespace, name, kind}` per CR, filled in Phase 3 | omitted |

## Rules
- **Location:** `/tmp/decisions.json`, outside `<out>/` and outside the source repository — never
  under `<out>/`. Every procedure reads it from there.
- Write incrementally: create it at the Phase 1 checkpoint and append one entry per later
  checkpoint, so a schema error surfaces early. Every write loads the whole JSON, changes it and
  rewrites the whole file (never overwrite it with a fragment):
```bash
python3 - <<'EOF'
import json; p = '/tmp/decisions.json'; d = json.load(open(p))
d['checkpoints'].append({"phase": "Phase 2 (Create_Path) - Author ACK CRs", "decisions": [], "needs_attention": [], "operator_response": "Confirm", "operator_notes": ""})
json.dump(d, open(p, 'w'), indent=2)
EOF
```
- Classification arrays (`class_a`, `class_b`, `unsupported[].address`, `consolidated_into_parent`
  keys, `data_sources_ignored`) hold full dot addresses only: `<type>.<name>`,
  `data.<type>.<name>` or `module.<call>.<type>.<name>` — one entry per resource and per module
  call or instance key (a module called twice gives two entries). Never a bare `module.<call>`
  token, never a `module:<call>` colon form. Run the coverage diff (`references/validate-all.md`
  §9) as shipped right after writing the classification, and quote counts only from its output.
- A `consolidated_into_parent` entry whose parent field is deliberately not written (offline
  omission, absent from the CRD) carries `"omitted": true`; the dependency check
  (`references/validate-all.md` §10) then drops that child's edges.
- Record validation commands in `decisions[]` with absolute paths
  (`--contract /abs/skill-root/references/authoring-contract.json`) so they re-run verbatim.
- Keep entries terse: `detail` one sentence (two at most); `needs_attention` one sentence plus
  the consequence; more than ~8 `decisions[]` per checkpoint → merge related ones.
- Every resource address appears in `class_a`, `class_b` (or the create-mapped set),
  `unsupported`, `consolidated_into_parent` or `data_sources_ignored` — including kubernetes/helm
  provider resources and TF-only pseudo-resources. Check it with the coverage diff in
  `references/validate-all.md` §9. The renderer ignores the two newer keys; they exist for that diff.
- An `unsupported` resource gets no `resources/*.yaml` file; it is listed here and in
  MIGRATION-NOTES §6 only.
- Several CRs of one Kind: log each derived name (schema field, resource id, CR name, filename)
  in the checkpoint's `decisions[]` (`authoring-contract.json` → `naming_conventions.same_kind_multiples`).
- Immutable fields: one `decisions[]` entry per CEL-sourced immutable field, titled
  `<Kind>.spec.<field> immutable` (detail: source schema field, create-time-only), written in the
  same step as `rgd.yaml` (seen in one stack; a convention, not a renderer key).
- No secret values, no tfstate attribute dumps.
- Never quote the renderer's empty-section sentinel in decision or needs-attention text, and
  never type the literal redaction marker or a private-key header in decisions.json prose —
  describe them ("the empty-section sentinel", "the redaction marker"): the post-render greps
  then count your prose. Line-based checkers read one physical line at a time: keep each
  `terraform state rm|apply|destroy` phrase on the same line as its negation. Run the pre-render sweep in `references/render-report.md` step 2 before
  rendering, and trace any nonzero secret-grep count to its context before calling it a leak or
  a false positive.
- Append checkpoints through a heredoc (`python3 - <<'PY' … PY`) or a small `.py` file, not a long
  quoted `python3 -c '…'` — nested quotes in decision text break the shell quoting.
- On the Create_Path, `class_b` holds the create-mapped addresses; the renderer labels them
  `B (create)` when `path` is `create`.
- A wrong key does not error: the renderer exits 0 with an empty section
  (`No checkpoints recorded.`). Always run the post-render greps in
  `references/render-report.md`.

## Verification
```bash
python3 -c "import json; d=json.load(open('/tmp/decisions.json')); assert isinstance(d['checkpoints'],list) and all(isinstance(x,dict) for c in d['checkpoints'] for x in c['decisions']); print(len(d['checkpoints']),'checkpoints')"
```
