# Grounding, validation limitations and report (Phase 4, both paths)

## Contents
1. Grounding loop
2. Degraded grounding (no cluster)
3. Triage: dry-run errors and stale RGD CRDs
4. Stray-file cleanup
5. Report
6. Operator-run adoption verification (after review)

## Purpose / when to run
After all migration work (post-migration), and again after any fix. The migration fails while
any `ERROR` finding remains. Earlier phases run the same procedure per directory.

## 1. Grounding loop
Procedure: `references/validate-all.md`. Full mode (preflight found a reachable cluster):
```bash
kubectl get crd <plural>.<group> … -o json > /tmp/crds.json        # references/crd-field-enumeration.md
python3 /tmp/tfmig/validate_all.py --output <out> --modes <mode> \
  --contract <skill-root>/references/authoring-contract.json --crds /tmp/crds.json --context <ctx>
echo "exit=$?"
```
Expected: exit 0 and `VALIDATION MODE: full`. Otherwise re-author the offending file (only that
RGD), then re-run. Pass `--modes` matching the requested mode. In the same loop: re-render
`resources/*.yaml` from `rgd.yaml` + `instance.yaml` (`references/render-resources.md`), run the
§10b RGD-level reference check per `rgd.yaml` and the §9 coverage diff
(`references/validate-all.md`), and delete stray backups immediately before each run.

## 2. Degraded grounding (no kubectl or unreachable cluster)
Run the offline form of the same procedure (omit `--crds` and `--context`). It still enforces
the annotation invariants, template keys, CEL/readyWhen, labels, comment ratio, contract-listed
absent fields and stray files — fix every error. It prints `DEGRADED`; its exit 0 is not
evidence of CRD-field validity. Then write MIGRATION-NOTES `## 8. Validation limitations`
listing: each `CHECK_NOT_RUN` (server-side dry-run, spec fields vs live CRD, CRD inventory, CEL
grammar compile), the fields therefore unverified, and the exact full-mode command from §1 to
re-run once a cluster is available.

## 3. Triage: dry-run errors and stale RGD CRDs
- `no matches for kind "<Kind>" in version "kro.run/v1alpha1"` on instance.yaml — the RGD's
  generated CRD does not exist because the RGD is not applied. Expected; note it and continue.
- `unknown field "spec.<field>"` (strict field validation) — the CRD exists and lacks the field:
  a real defect in a CR, in `rgd.yaml` `schema.spec` or in `instance.yaml`, sometimes a sign of an
  RGD already wedged in the cluster. Confirm read-only:
  ```bash
  kubectl get crd <plural>.kro.run -o jsonpath='{.spec.versions[0].schema.openAPIV3Schema.properties.spec.properties}'
  kubectl get resourcegraphdefinition <rgd-name> -o jsonpath='{.status.state}{"\n"}{range .status.conditions[*]}{.type}={.status} {.message}{"\n"}{end}'
  ```
  `GraphAccepted=False` means the published CRD is stale; fix the RGD and tell the operator it
  must be deleted and re-applied (an in-place apply does not clear the condition). `Inactive`
  blocks the checkpoint.
- An RGD error naming `.annotations` (`schema not found for field annotations`) means an
  annotations block is a peer of `metadata`, not that CEL in `adoption-fields` is wrong.

## 4. Stray-file cleanup
```bash
find <out> \( -name '*.bak' -o -name '*~' -o -name '*.orig' \) -print     # preview
find <out> \( -name '*.bak' -o -name '*~' -o -name '*.orig' \) -delete
```
Run after every repair edit and before rendering. A second run prints nothing.

## 5. Report
Procedure and post-render assertions: `references/render-report.md`. The final tree holds only
mandated files plus `<mode>/findings.json`.

## 6. Operator-run adoption verification (after review, Adopt_Path)
Never part of generating output. Write these commands into MIGRATION-NOTES §1/§2 for the
operator; they apply CRs, then wait for ACK to report the resource synced. Terraform state is
never touched; afterwards do not run `terraform apply/destroy` on adopted resources.
```bash
kubectl apply -f <out>/adopt/<rgd>/resources/ --context <ctx>
kubectl wait --for=condition=ACK.ResourceSynced=True <plural>.<group>/<name> -n <ns> --timeout=300s --context <ctx>
kubectl get <plural>.<group> <name> -n <ns> -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.message}{"\n"}{end}'
```
Take `<plural>.<group>`, `<name>` and `<ns>` from decisions.json `adopted_resources[]`. Wait on
resources one at a time, in dependency order; `ACK.Terminal=True` or `AccessDenied` in the
conditions is a stop (see `references/ack/controller-permissions.md`).

## Verification
Grounding exit 0 (full) or degraded checks clean with §8 filled; cleanup preview empty;
report.html contains every checkpoint.
