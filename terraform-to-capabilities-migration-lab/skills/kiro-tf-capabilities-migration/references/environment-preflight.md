# Environment preflight and offline mode

## Purpose
Decide, before any parsing or authoring, which inputs and tools exist, so that path selection
and validation strength are known up front and nothing is invented or over-claimed later.

## When to run
Before migration (pre-migration), once, at Phase 0. Re-run only if the kubeconfig/context changes.

## Preconditions
`<source-dir>` is the Terraform directory supplied by the operator.

## Tools the procedures need
| Tool | Needed for | If missing |
|---|---|---|
| `python3` ≥ 3.8 | `references/discover.md` (standard library only) | read the `.tf` files directly; record in §8 |
| PyYAML (`python3 -c "import yaml"`) | `references/validate-all.md`, `references/render-report.md` | `python3 -m pip install --user pyyaml`; else validate-all §6 grep fallback and record in §8 |
| cel-python (optional) | CEL grammar compile inside validate-all | structural CEL checks only; recorded as `CHECK_NOT_RUN` |
| `kubectl` + `KUBECONFIG` for the target cluster | CRD inventory, CRD field enumeration, server dry-run | offline mode (below) |
| Terraform CLI | nothing | — |

## Procedure
1. Inputs — list names only. **Never `cat`, `head` or `jq` a tfstate into the transcript.**
   ```bash
   ls -1 <source-dir>/*.tf <source-dir>/*.tfstate <source-dir>/terraform.tfstate.d 2>/dev/null
   python3 -c "import json,sys; d=json.load(open(sys.argv[1])); print('state version', d.get('version'), 'resources', len(d.get('resources',[])))" <path/to/terraform.tfstate>
   ```
   Expected: state version 4 for a usable tfstate. Any other version → reject per the router.
2. Tooling and reachability:
   ```bash
   python3 -c "import yaml" && echo "PYYAML_OK" || echo "NO_PYYAML"
   python3 -c "import celpy" 2>/dev/null && echo "CEL_OK" || echo "NO_CEL"
   # optional install, on the SAME interpreter that runs validate_all (bare `pip` may belong to another python):
   #   python3 -m pip install --user cel-python || { python3 -m ensurepip --user && python3 -m pip install --user cel-python; }
   #   then re-run the celpy import line; if it still prints NO_CEL, record NO_CEL
   command -v kubectl || echo "NO_KUBECTL"
   kubectl version --request-timeout=5s >/dev/null 2>&1 && echo "CLUSTER_OK" || echo "CLUSTER_UNREACHABLE"
   kubectl get crd --request-timeout=5s 2>/dev/null | grep -c 'services.k8s.aws'   # installed ACK CRDs
   kubectl get crd resourcegraphdefinitions.kro.run --request-timeout=5s 2>/dev/null || echo "NO_KRO_CRD"
   ```
3. Record the decision (paste into the Phase 1 Decision_Summary and MIGRATION-NOTES §8):
   ```text
   tfstate: <present path | absent>      -> Adopt_Path: <run | not run: no tfstate>
   kubectl: <path | absent>              cluster: <reachable ctx | unreachable | n/a>
   ACK CRDs installed: <n | unknown>     kro CRD: <present | absent | unknown>
   PyYAML: <ok | absent>                 cel-python: <ok | absent>
   validation mode: <full | degraded (offline)>
   ```

If the repository documents its own checks (e.g. `terraform validate`, `terraform test`, a check
script in its README) and the tool is absent, look for a version manager on PATH
(`command -v mise asdf`; e.g. `mise which terraform`, `asdf where terraform`) before recording
the tool as unavailable. If the repository ships its own output checker, read it before
authoring and satisfy the stricter of its rules and this skill's. Also read, before Phase 1, any
repository fixtures that pin the expected classification or file names (seen in 3 stacks).
Run a repository unittest suite with `python3 -m unittest discover -s tests -p 'test_*.py'`
(not a bare `python3 -m unittest`, which may find nothing), with any output-path environment
variable its README names set to an absolute path, and re-run the repository checker after every
phase that edits `rgd.yaml` or decisions.json.

## Consequences
- **No tfstate:** do not run the Adopt_Path and do not fabricate IDs, ARNs or account numbers.
  Run the Create_Path from HCL and say why the Adopt_Path is absent.
- **Degraded (no kubectl or unreachable cluster):**
  - Field names come from the tiered evidence chain in `references/crd-field-enumeration.md`:
    tier 1 `references/offline-crd-snapshot.json`, the contract snapshots
    (`known_openapi_required_by_kind`, `known_absent_fields`, `known_immutable_fields`,
    `verified_nested_shapes`) and the upstream `helm/crds` YAML when the network is reachable
    (a fetch refused by tool policy = unreachable, recorded `blocked`); tier 2 shipped example
    names and same-controller sibling shapes, written and marked unverified; tier 3 omit the
    field and list it under "Unsupported TF attributes" with its candidate name in §8.
  - Run validate-all without `--crds`/`--context`; it reports `DEGRADED` and `CHECK_NOT_RUN`
    lines, and its exit 0 is not evidence of CRD-field validity.
  - List every check that did not run or ran degraded, with its exact re-run command, under
    MIGRATION-NOTES `## 8. Validation limitations`.
- **Full:** pass `--context` to discover and validate-all and `--crds /tmp/crds.json` to validate-all.

## Verification
The recorded block exists in decisions.json (Phase 1 checkpoint) and MIGRATION-NOTES §8 says
either "None" (full mode) or lists each limitation. The procedure is read-only; running it twice
yields the same block.
