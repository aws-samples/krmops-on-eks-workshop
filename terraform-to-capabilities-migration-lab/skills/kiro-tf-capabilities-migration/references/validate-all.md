# validate-all: the checkpoint validation procedure

## Contents
1. Purpose and the false-green rule
2. When to run
3. Preconditions
4. What it checks
5. Procedure
6. Grep-only fallback (no PyYAML)
7. Checks that need reading
8. Verification
9. Coverage diff (every address classified)
10. Dependency order and cycle check (HCL level, discovery)
10b. RGD-level reference check (the pass gate)

## 1. Purpose and the false-green rule
One procedure that validates every `<out>/<mode>/<rgd>/` and writes `<out>/<mode>/findings.json`
(the report reads it). It covers: tree discovery, adoption-annotation invariants
(validate-manifest), `${…}`/`readyWhen` checks (validate-cel), spec fields against the CRD
schema (spec-field check), template top-level keys, canonical schema names, label values,
comment ratio, stray backup files and, with a cluster, `kubectl apply --dry-run=server
--validate=strict`.

**A check that could not run is not a pass.** The procedure ends with
`VALIDATION MODE: full` only when the server dry-run AND the spec-field check against a live
CRD file both ran. Otherwise it prints `DEGRADED`, records each `CHECK_NOT_RUN` in
`findings.json`, and its exit 0 is not evidence of CRD-field validity: list every
`CHECK_NOT_RUN` with its re-run command under MIGRATION-NOTES `## 8. Validation limitations`.

## 2. When to run
After each batch of changes (post-batch) and after all migration work (post-migration):
- Phase 2 — after writing each `resources/` directory (missing `rgd.yaml`/`instance.yaml` are
  warnings at this point);
- Phase 3 — after writing `rgd.yaml`, together with the §10b RGD-level reference check;
- Phase 4 — the final grounding loop (validate-all, §9, §10b), and again after every repair edit.

The termination/CEL check runs on every document containing `${`, so it also covers Phase 2
CRs. A missing ordering edge (a sibling identifier recomputed as a literal) is not detectable;
check it by reading (`references/rgd-contracts.md` §6).

**Run it and fix every `ERROR` before passing a Phase_Checkpoint.** Re-run until exit 0.

## 3. Preconditions
- `python3` ≥ 3.8 with PyYAML (`python3 -c "import yaml"`). If missing, try
  `python3 -m pip install --user pyyaml`; if that is not possible use §6 and record it in §8.
- Optional: `cel-python` (`python3 -c "import celpy"`) adds a CEL grammar compile; without it
  the CEL checks are structural only (recorded as `CHECK_NOT_RUN cel_grammar_compile`).
- With a reachable cluster: `/tmp/crds.json` from `references/crd-field-enumeration.md`
  (one `kubectl get crd <names…> -o json` read covering every Kind you emit).

## 4. What it checks
| Check | Severity | Needs cluster |
|---|---|---|
| every `<out>/<mode>/<rgd>/resources/` found; YAML parses | error | no |
| adopt: each ACK CR and ACK RGD template has `adoption-policy`, `adoption-fields`, `deletion-policy: retain`; literal `adoption-fields` is valid JSON | error | no |
| create: no `adoption-policy`/`adoption-fields`/`deletion-policy` anywhere | error | no |
| every `${` in any document (RGD or plain CR) is terminated; CEL compiles (if cel-python) | error | no |
| a `${…}` whose leading identifier is Terraform's (`var.`, `local.`, `count.`, `module.`, `data.`, `path.`, `terraform.`, `each.key`/`each.value`) — HCL text quoted in an annotation, label, `description=` or comment-like value; runs in Phase 2 before `rgd.yaml` exists | error | no |
| a directory holding `rgd.yaml` but no `resources/` (it is still checked; the renders are missing) | warning | no |
| RGD template top-level keys ⊆ `apiVersion, kind, metadata, spec` (+ `data`/`stringData`/`type`/`rules`… per Kind); `annotations`/`labels` outside `metadata` | error | no |
| template `metadata.namespace` is `${schema.metadata.namespace}` | warning | no |
| `readyWhen` references only its own `id` | error | no |
| schema field uses a non-canonical alias (`dbInstanceIdentifier` → `dbIdentifier`, …) | error | no |
| label values match `[A-Za-z0-9._-]`, ≤ 63 chars (no raw TF address / `/`) | error | no |
| comment ratio > 10 % in `rgd.yaml`, `resources/*.yaml` and every `instance*.yaml`; whole-line comment in any `instance*.yaml` | error | no |
| decoded `schema.spec` value starts with a quote character (double-quoted SimpleSchema type) | error | no |
| `*.bak`, `*~`, `*.orig` in the tree | error | no |
| spec key listed as absent in the contract (`known_absent_fields`) | error | no |
| offline: a CRD-required field (contract `known_openapi_required_by_kind` or snapshot `required`) is missing — every mode | warning | no |
| offline: adopt Kind absent from `known_openapi_required_by_kind` and from the snapshot `required` lists (required fields unknown) | warning | no |
| offline: spec key of a snapshot Kind not in `references/offline-crd-snapshot.json` fields (partial snapshots say so) | warning | no |
| offline: Kind has no entry in `references/offline-crd-snapshot.json` (spec fields unverified) | warning | no |
| offline, create: spec holds only `tags`/`name` (CR may be non-functional) | warning | no |
| nested spec fields are never walked (`CHECK_NOT_RUN nested_spec_fields`; does not by itself make the mode `DEGRADED`) | warning | no |
| top-level spec key not in the live CRD; CRD-required field missing; `spec: {}` where the CRD requires fields | error | `--crds` file |
| `kubectl apply --dry-run=server --validate=strict` on `resources/`, `rgd.yaml`, `instance.yaml` | error (`no matches for kind` on instance.yaml: warning) | `--context` |

Only top-level spec keys are compared with the CRD; nested names rely on the CRD enumeration
done before writing (`references/crd-field-enumeration.md`), so `nested_spec_fields` is always
reported as `CHECK_NOT_RUN` (it does not by itself make the mode `DEGRADED`). A missing ordering
edge (a sibling identifier recomputed as a literal) is not detectable here; check it by reading
(`references/rgd-contracts.md` §6).

## 5. Procedure
1. Write the validator to a working file outside the skill bundle and outside `<out>/`
   (idempotent; overwrite on every write):
```bash
mkdir -p /tmp/tfmig && cat > /tmp/tfmig/validate_all.py <<'PY'
import argparse, glob, json, os, re, shutil, subprocess, sys
try:
    import yaml
except ImportError:
    sys.exit('PyYAML missing: pip install --user pyyaml, or run the grep-only checks and record CHECK_NOT_RUN in MIGRATION-NOTES section 8')
ap = argparse.ArgumentParser()
ap.add_argument('--output', required=True); ap.add_argument('--modes', default='adopt,create')
ap.add_argument('--crds', help='kubectl get crd ... -o json file (references/crd-field-enumeration.md)')
ap.add_argument('--contract', help='<skill-root>/references/authoring-contract.json')
ap.add_argument('--context', help='kube context for server dry-run; omit when offline')
a = ap.parse_args()
POL, FLD, DEL = 'services.k8s.aws/adoption-policy', 'services.k8s.aws/adoption-fields', 'services.k8s.aws/deletion-policy'
TOP = {'apiVersion', 'kind', 'metadata', 'spec'}
EXTRA = {'ConfigMap': {'data', 'binaryData', 'immutable'}, 'Secret': {'data', 'stringData', 'type', 'immutable'},
         'ServiceAccount': {'secrets', 'imagePullSecrets', 'automountServiceAccountToken'}, 'Role': {'rules'},
         'ClusterRole': {'rules', 'aggregationRule'}, 'RoleBinding': {'subjects', 'roleRef'}, 'ClusterRoleBinding': {'subjects', 'roleRef'}}
META = {'annotations', 'labels', 'name', 'namespace', 'finalizers', 'ownerReferences'}
ALIASES = {'dbInstanceIdentifier': 'dbIdentifier', 'podIdentityAssociationID': 'podIdentityID', 'secretName': 'smSecretName', 'securityGroupID': 'sgID'}
HCL = re.compile(r'\s*((var|local|count|module|data|path|terraform)\.|each\.(key|value)\b)')   # Terraform identifiers, never kro CEL
LABEL_RE = re.compile(r'^([A-Za-z0-9]([A-Za-z0-9._-]{0,61}[A-Za-z0-9])?)?$')
contract = json.load(open(a.contract)) if a.contract else {}
crd_keys = {}  # (group, kind) -> (spec keys, required)
if a.crds:
    for c in json.load(open(a.crds)).get('items', []):
        v = next((v for v in c['spec']['versions'] if v.get('storage')), c['spec']['versions'][0])
        sp = v['schema']['openAPIV3Schema']['properties'].get('spec', {})
        crd_keys[(c['spec']['group'], c['spec']['names']['kind'])] = (set(sp.get('properties', {})), sp.get('required', []))
absent = (contract.get('rgd_template_rules', {}).get('pre_write_crd_field_check', {}).get('known_absent_fields', {}))
snapfile = os.path.join(os.path.dirname(os.path.abspath(a.contract)), 'offline-crd-snapshot.json') if a.contract else ''
OSNAP = json.load(open(snapfile)) if os.path.isfile(snapfile) else {}
if a.contract and not OSNAP: print(f'WARNING offline CRD snapshot not found at {snapfile}; offline per-field checks will not run')
OSNAP = {k: v for k, v in OSNAP.items() if '/' in k and isinstance(v, dict)}  # drop _note / expected_unverified
def cbytes(line):  # pinned comment algorithm (references/comment-budget-check.md)
    sq = dq = False; i = 0
    while i < len(line):
        ch = line[i]; prev = line[i - 1] if i else ' '
        if dq:
            if ch == '\\': i += 1
            elif ch == '"': dq = False
        elif sq:
            if ch == "'":
                if line[i + 1:i + 2] == "'": i += 1
                else: sq = False
        elif ch in '"\'' and prev in ' \t:[{,-': dq, sq = ch == '"', ch == "'"
        elif ch == '#' and prev in ' \t': return len(line[i:].encode())
        i += 1
    return 0
def interps(s):  # yields (expr, terminated) for each ${...}, brace- and string-aware
    i = 0
    while (i := s.find('${', i)) >= 0:
        j, d, q = i + 2, 1, None
        while j < len(s) and d:
            c = s[j]
            if q:
                if c == '\\': j += 1
                elif c == q: q = None
            elif c in '"\'': q = c
            elif c == '{': d += 1
            elif c == '}': d -= 1
            j += 1
        yield s[i + 2:j - 1], d == 0; i = j
def strings(o):
    if isinstance(o, str): yield o
    elif isinstance(o, dict):
        for v in o.values(): yield from strings(v)
    elif isinstance(o, list):
        for v in o: yield from strings(v)
def idents(expr):
    expr = re.sub(r'"(\\.|[^"\\])*"|\'(\\.|[^\'\\])*\'', '""', expr)
    return set(re.findall(r'(?<![\w.?])([A-Za-z_]\w*)\s*\.\??\w', expr))
try:
    import celpy; CEL = celpy.Environment()
except Exception:
    CEL = None
run_status = {'server_dry_run': 'not run', 'spec_fields_vs_live_crd': 'not run' if not a.crds else 'run',
              'nested_spec_fields': 'not run (only top-level spec keys are compared; nested shapes rely on CRD enumeration)',
              'cel_grammar_compile': 'run' if CEL else 'not run (cel-python absent; structural CEL checks only)'}
total_err = 0
for mode in a.modes.split(','):
    F = []
    def f(sev, file, msg, **kw): F.append({'severity': sev, 'file': file, 'message': msg, **kw})
    rgd_dirs = sorted(d for d in glob.glob(f'{a.output}/{mode}/*/') if os.path.isdir(d + 'resources') or os.path.isfile(d + 'rgd.yaml'))
    print(f'== {mode}: checking RGD dirs {[os.path.basename(d.rstrip("/")) for d in rgd_dirs]}')
    if not rgd_dirs: f('error', f'{a.output}/{mode}', 'no <rgd>/resources/ directory found')
    nosnap = set()   # (group, kind) already reported without an offline snapshot
    for d in rgd_dirs:
        if not os.path.isdir(d + 'resources'): f('warning', d, 'rgd.yaml present but no resources/ directory: render it (references/render-resources.md), composing RGDs included')
        if not os.path.isfile(d + 'rgd.yaml'): f('warning', d, 'rgd.yaml not written yet (required before Phase 4 passes)')
        if not glob.glob(d + 'instance*.yaml'): f('warning', d, 'instance.yaml not written yet (required before Phase 4 passes)')
        for p in glob.glob(d + '**/*', recursive=True):
            if re.search(r'(\.bak|~|\.orig)$', p): f('error', p, 'stray backup file; delete it')
        targets = []  # (file, path, doc) for every ACK object: CRs and RGD templates
        for p in sorted(glob.glob(d + '*.yaml') + glob.glob(d + 'resources/*.yaml')):
            raw = open(p, 'rb').read(); txt = raw.decode()
            try: docs = [x for x in yaml.safe_load_all(txt) if isinstance(x, dict)]
            except yaml.YAMLError as e: f('error', p, f'YAML parse error: {e}'); continue
            base = os.path.basename(p)
            if base.startswith('instance') and base.endswith('.yaml'):  # instance.yaml, instance-<env>.yaml
                for n, l in enumerate(txt.split('\n'), 1):
                    if re.match(r'^\s*#', l): f('error', p, 'whole-line comment in instance file (comments optional; at most one short trailing comment per literal)', line=n)
                    elif cbytes(l) > 62: f('warning', p, 'trailing comment longer than ~60 chars', line=n)
            r = 100 * sum(cbytes(l) for l in txt.split('\n')) / max(len(raw), 1)
            if r > 10: f('error', p, f'comment ratio {r:.1f}% > 10% (author to <= ~8%; files < ~2 KB: zero optional comments, mandated notes go to annotations or description=)')
            for doc in docs:
                md = doc.get('metadata') or {}
                for k, v in (md.get('labels') or {}).items():
                    if not LABEL_RE.match(str(v)) and '${' not in str(v): f('error', p, f'label {k}={v!r} is not a valid label value (no "/", <=63 chars)')
                if doc.get('kind') == 'ResourceGraphDefinition':
                    sch = ((doc.get('spec') or {}).get('schema') or {}).get('spec') or {}
                    canon = {v for k, v in contract.get('naming_conventions', {}).get('canonical_schema_spec_field_names', {}).items() if not k.startswith('_')}
                    for k in sch:
                        if k in ALIASES and k not in canon: f('error', p, f'schema.spec.{k} is not canonical; use {ALIASES[k]}')
                    for k, v in sch.items():
                        if isinstance(v, str) and v.startswith(('"', "'")): f('error', p, f'schema.spec.{k} decodes to {v[:40]!r}: type token double-quoted; use one outer quote pair and a bare type token')
                    res = (doc.get('spec') or {}).get('resources') or []
                    ids = {e.get('id') for e in res if isinstance(e, dict)}
                    for i, e in enumerate(res):
                        if not isinstance(e, dict): continue
                        rid, t = e.get('id'), e.get('template') or {}
                        allowed = TOP | EXTRA.get(t.get('kind'), set())
                        for k in sorted(set(t) - allowed):
                            f('error', p, f"template '{rid}': top-level key '{k}' " + ('belongs under metadata' if k in META else f'not allowed (allowed: {sorted(allowed)})'))
                        if t and (t.get('metadata') or {}).get('namespace') != '${schema.metadata.namespace}':
                            f('warning', p, f"template '{rid}': metadata.namespace should be ${{schema.metadata.namespace}}")
                        for s in e.get('readyWhen') or []:
                            for ex, ok in interps(str(s)):
                                bad = (idents(ex) & (ids | {'schema'})) - {rid}
                                if bad: f('error', p, f"readyWhen of '{rid}' references {sorted(bad)}; it may reference only '{rid}'")
                        if '.services.k8s.aws/' in str(t.get('apiVersion')): targets.append((p, f'spec.resources[{i}].template', t))
                elif '.services.k8s.aws/' in str(doc.get('apiVersion')):
                    targets.append((p, 'spec', doc))
                for s in strings(doc):  # every document, not only RGDs: Phase 2 CRs carry sibling CEL too
                    for ex, ok in interps(s):
                        if not ok: f('error', p, f'unterminated ${{...}}: {s[:80]!r}')
                        elif HCL.match(ex): f('error', p, f'HCL interpolation text ${{{ex[:40]}}} is parsed as CEL; paraphrase it without the dollar-brace (e.g. <var.name>)')
                        elif CEL:
                            try: CEL.compile(re.sub(r'\[\?', '[', ex.replace('.?', '.')))
                            except Exception as err: f('error', p, f'CEL does not parse: {ex[:80]!r}: {str(err)[:120]}')
        for p, path, doc in targets:
            an = (doc.get('metadata') or {}).get('annotations') or {}; kind = doc.get('kind'); grp = doc['apiVersion'].split('/')[0]
            where = f'{p}:{path} {kind}'
            if mode == 'adopt':
                for k in (POL, FLD):
                    if k not in an: f('error', where, f'adopt CR missing {k}')
                if an.get(DEL) != 'retain': f('error', where, f'adopt CR needs {DEL}: retain')
                v = an.get(FLD)
                if v and '${' not in v:
                    try: json.loads(v)
                    except ValueError: f('error', where, 'adoption-fields is not valid JSON')
            elif any(k in an for k in (POL, FLD, DEL)): f('error', where, 'create CR must carry no adoption-policy/adoption-fields/deletion-policy annotation')
            spec = doc.get('spec') or {}
            for k in spec:
                if k in (absent.get(f'{grp}/{kind}') or {}).get('absent', []): f('error', where, f'spec.{k} is listed as absent from the CRD in the contract')
            snap = contract.get('adopt_mode_rules', {}).get('spec_shape', {}).get('known_openapi_required_by_kind', {}).get(f'{grp}/{kind}')
            osnap = OSNAP.get(f'{grp}/{kind}') or {}
            if snap is None and isinstance(osnap.get('required'), list): snap = osnap['required']
            if not a.crds and osnap.get('fields'):
                part = ' (snapshot is partial)' if osnap.get('partial') else ''
                for k in sorted(set(spec) - set(osnap['fields'])): f('warning', where, f'spec.{k} not in the offline CRD snapshot for {grp}/{kind}{part}; confirm it (crd-field-enumeration.md evidence chain) or omit it')
            if not a.crds and not osnap and (grp, kind) not in nosnap:
                nosnap.add((grp, kind))
                f('warning', where, f'{grp}/{kind} has no offline CRD snapshot: its spec fields are unverified; follow the crd-field-enumeration.md evidence chain and list it once under Needs Attention')
            if not a.crds and mode == 'create' and set(spec) <= {'tags', 'name', 'tagging'}:
                f('warning', where, f'spec holds only {sorted(spec)}: the CR may be non-functional; list it under Needs Attention with the candidate fields in MIGRATION-NOTES section 8')
            if not a.crds and snap is None and mode == 'adopt':
                f('warning', where, f'{grp}/{kind} not in known_openapi_required_by_kind: required fields unknown offline; list under Needs Attention')
            if not a.crds and snap:
                miss = [k for k in snap if k not in spec]
                if miss: f('warning', where, f'contract snapshot lists CRD-required {miss} missing (offline; confirm against the live CRD)')
            if a.crds:
                if (grp, kind) not in crd_keys: f('warning', where, f'no CRD for {grp}/{kind} in --crds file; spec fields not verified'); continue
                keys, req = crd_keys[(grp, kind)]
                for k in sorted(set(spec) - keys): f('error', where, f'spec.{k} does not exist in the live CRD; omit it and list it under Unsupported TF attributes')
                if spec or mode == 'create':
                    for k in req:
                        if k not in spec: f('error', where, f'CRD-required spec.{k} missing')
                elif req: f('error', where, f'spec is empty but the CRD requires {req}; add the required minimum from tfstate')
        if a.context:
            if not shutil.which('kubectl'): f('error', d, 'CHECK_NOT_RUN: kubectl not found; server dry-run did not run'); run_status['server_dry_run'] = 'failed: no kubectl'; continue
            for tgt in [d + 'resources', d + 'rgd.yaml'] + sorted(glob.glob(d + 'instance*.yaml')):
                if not os.path.exists(tgt): continue
                cmd = ['kubectl', 'apply', '--dry-run=server', '--validate=strict', '-f', tgt] + ([] if a.context == 'current' else ['--context', a.context])
                pr = subprocess.run(cmd, capture_output=True, text=True)
                if pr.returncode:
                    msg = pr.stderr.strip()[:600]
                    sev = 'warning' if os.path.basename(tgt).startswith('instance') and 'no matches for kind' in msg else 'error'
                    f(sev, tgt, f'server dry-run: {msg}')
            run_status['server_dry_run'] = 'run' if run_status['server_dry_run'] == 'not run' else run_status['server_dry_run']
    for chk, st in run_status.items():
        if st != 'run': f('warning', f'{a.output}/{mode}', f'CHECK_NOT_RUN {chk}: {st}')
    errs = sum(1 for x in F if x['severity'] == 'error'); total_err += errs
    if os.path.isdir(f'{a.output}/{mode}'):
        json.dump({'mode': mode, 'checks': run_status, 'findings': F}, open(f'{a.output}/{mode}/findings.json', 'w'), indent=2)
    print(f'== {mode}: {errs} errors, {len(F) - errs} warnings')
    for x in F: print(f"  {x['severity'].upper():7} {x['file']}: {x['message']}")
full = all(v == 'run' for k, v in run_status.items() if k not in ('cel_grammar_compile', 'nested_spec_fields'))
print('VALIDATION MODE:', 'full' if full else 'DEGRADED - exit 0 is NOT evidence of CRD-field validity; list every CHECK_NOT_RUN in MIGRATION-NOTES section 8')
sys.exit(1 if total_err else 0)
PY
```
2. Run it. `<skill-root>` is the absolute path of the directory holding this skill's `SKILL.md`
   (record the command with that absolute path; the snapshot file is loaded from the contract's
   directory, so an abbreviated `--contract` path fails on re-run). **Always sweep stray
   editor backups first** — partial edits leave sibling `*.bak` files that fail the run with
   `stray backup file; delete it`:
   ```bash
   find <out> \( -name '*.bak' -o -name '*~' -o -name '*.orig' \) -delete
   # full (preflight found a reachable cluster)
   python3 /tmp/tfmig/validate_all.py --output <out> --modes <adopt|create|adopt,create> \
     --contract <skill-root>/references/authoring-contract.json --crds /tmp/crds.json --context <ctx>|current
   # offline (no kubectl or unreachable cluster): omit --crds and --context
   python3 /tmp/tfmig/validate_all.py --output <out> --modes <mode> \
     --contract <skill-root>/references/authoring-contract.json
   ```
   Pass `--modes` matching the requested path so no empty sibling mode directory is created.
   The CRD-required check runs in every mode: a create CR missing a required field is rejected too.
   Expected output: `== <mode>: N errors, M warnings`, one line per finding, then
   `VALIDATION MODE: full` or `VALIDATION MODE: DEGRADED …`. Exit 1 iff any error.
3. Fix each `ERROR` in the file it names (edit `rgd.yaml` first, then re-render the matching
   `resources/*.yaml`), and re-run step 2 (including its `find … -delete` line) until exit 0.
   Rewriting a whole file instead of a partial edit avoids backup files.
4. Read each `WARNING`: `CHECK_NOT_RUN` lines go to MIGRATION-NOTES §8 with the full-mode
   command from step 2; snapshot, "no offline CRD snapshot", "spec holds only" and "required
   fields unknown offline" warnings become ⚠️ Needs Attention items at the checkpoint (each Kind
   without a snapshot gets its candidate field list in §8, `references/crd-field-enumeration.md`).
   The "no offline CRD snapshot" warning is static per Kind (printed once per Kind and mode): raise
   it once as a Needs Attention item, not again at every checkpoint.
   The first output line per mode lists the RGD directories checked; a directory missing from it
   was not validated.
   An `HCL interpolation text` error means Terraform interpolation was quoted literally (e.g. in
   `rekoncile.io/tf-attributes` or a `description=` marker). Paraphrase it: `var.name + "-data"`
   or `<var.name>-data`, never with a dollar-brace. Quick pre-check before writing the validator:
   `grep -rnE --include='*.yaml' '\$\{(var|local|count|module|data|path|terraform)\.|\$\{each\.(key|value)' <out>/<mode>/`
   (any hit = fix).
5. Record each fixed error (wrong spec field, annotation mistake, unsupported Kind, validator
   gap) with cause and fix in the checkpoint's decisions.json entry.

Dry-run diagnostics (`no matches for kind`, `unknown field "spec.<f>"`, `GraphAccepted=False`):
`references/grounding-and-report.md` §3.

## 6. Grep-only fallback (no PyYAML, cannot install)
Weaker; record `CHECK_NOT_RUN validate-all (no PyYAML)` in §8 and still do §7.
```bash
# adopt: every ACK CR has policy, fields and retain
for f in <out>/adopt/*/resources/*.yaml; do
  for k in 'services.k8s.aws/adoption-policy:' 'services.k8s.aws/adoption-fields:' 'services.k8s.aws/deletion-policy: retain'; do
    grep -q "$k" "$f" || echo "MISSING $k in $f"; done; done
# create: no adoption annotation anywhere
grep -rnE 'services.k8s.aws/(adoption-policy|adoption-fields|deletion-policy):' <out>/create/ && echo "FAIL: adoption annotation in create output"
# stray files
find <out> \( -name '*.bak' -o -name '*~' -o -name '*.orig' \) -print
# Terraform interpolation quoted in prose (any hit = paraphrase it)
grep -rnE --include='*.yaml' '\$\{(var|local|count|module|data|path|terraform)\.|\$\{each\.(key|value)' <out>/
# unterminated interpolations (count of '${' vs lines closing them is a rough signal; read any hit)
grep -nE '\$\{[^}]*$' <out>/*/*/rgd.yaml
```
Expected: no output. With a cluster, also run the dry-run directly:
`kubectl apply --dry-run=server --validate=strict -f <out>/<mode>/<rgd>/resources --context <ctx>`.

## 7. Checks that need reading
- Spec fields offline: every key written must come from the evidence chain in
  `references/crd-field-enumeration.md` (live CRD > `references/offline-crd-snapshot.json` and the
  contract snapshots > upstream helm/crds YAML when reachable); anything else is omitted and
  listed under "Unsupported TF attributes".
- `?.`/`.orValue()` belongs in `readyWhen`/status, not in template fields that must wait for a
  value.
- `adoption-fields` keys match `authoring-contract.json` → `adoption_fields_by_kind` verbatim.
- Comment ratios exactly: `references/comment-budget-check.md`.

## 8. Verification
Exit 0 and, in full mode, `VALIDATION MODE: full`; in degraded mode every `CHECK_NOT_RUN` line
appears in MIGRATION-NOTES §8. The procedure only reads manifests and writes
`<out>/<mode>/findings.json`; running it twice on unchanged files gives the same findings.

## 9. Coverage diff (every address classified)
**Purpose:** prove that every address in `migrate-set.json` is in `decisions.json` as `class_a`,
`class_b` (create-mapped on the Create_Path), `unsupported[]`, `consolidated_into_parent` or
`data_sources_ignored` — without hand-building the set each time. Module-sourced resources are
resolved to `module.<call>.<type>.<name>` through `hcl.modules[]` (a naive `<type>.<name>` set
reports a false "missing" entry for every module resource); a local module called N times yields
N address sets.

**When to run:** after all migration work (post-migration), right after decisions.json holds the
classification, and again after any reclassification. Quote counts only from its output.
**Preconditions:** `/tmp/migrate-set.json` from the current `references/discover.md` program
(it carries `data_resources[]`) and `/tmp/decisions.json` (keys per `references/decisions-json.md`).

**Procedure:** pass `adopt` when the address set comes from tfstate (`resources[]` plus the
data-mode `data_resources[]`, compared exactly, index keys included) or `create` for HCL
(`hcl.resources` + `hcl.data`; index keys `[...]` are stripped on both sides because HCL blocks
have no instance keys). In Both mode run it with `adopt` when a tfstate exists. Read-only.
```bash
python3 - /tmp/migrate-set.json /tmp/decisions.json <adopt|create> <<'PY'
import json, os, re, sys
ms, dec, mode = json.load(open(sys.argv[1])), json.load(open(sys.argv[2])), sys.argv[3]
norm = (lambda a: re.sub(r'\[[^\]]*\]', '', a)) if mode == 'create' else (lambda a: a)
h = ms.get('hcl', {}); mods = h.get('modules', []); unreached = set()
def srcdir(m):
    s = m.get('source') or ''
    return os.path.normpath(os.path.join(os.path.dirname(m['file']), s)) if s.startswith('.') else None
def prefixes(d, seen=()):
    d = os.path.normpath(d or '.')
    if d == '.': return ['']
    out = []
    for m in mods:
        if srcdir(m) == d and m['name'] not in seen:
            out += [p + 'module.%s.' % m['name'] for p in prefixes(os.path.dirname(m['file']), seen + (m['name'],))]
    if not out: unreached.add(d)
    return out
if mode == 'adopt':   # managed resources[] plus data-mode data_resources[] (data. prefix)
    expected = {r['address'] for r in ms['resources']} | {r['address'] for r in ms.get('data_resources', [])}
else:
    expected = set()
    for kind, pre in (('resources', ''), ('data', 'data.')):
        for r in h.get(kind, []):
            expected |= {p + pre + r['type'] + '.' + r['name'] for p in prefixes(os.path.dirname(r['file']))}
classified = (set(dec.get('class_a', [])) | set(dec.get('class_b', []))
              | {u['address'] for u in dec.get('unsupported', [])}
              | set(dec.get('consolidated_into_parent', {})) | set(dec.get('data_sources_ignored', [])))
expected, classified = {norm(a) for a in expected}, {norm(a) for a in classified}
bare = sorted(a for a in classified if re.fullmatch(r'(module\.[^.\[\]]+(\[[^\]]*\])?\.?)+', a))
registry = {m['name'] for m in mods if not (m.get('source') or '').startswith('.')}
extra = classified - expected - set(bare)
reg = sorted(a for a in extra if mode == 'create' and re.match(r'module\.([^.\[]+)', a) and re.match(r'module\.([^.\[]+)', a).group(1) in registry)
missing, extra = sorted(expected - classified), sorted(extra - set(reg))
print('expected=%d classified=%d' % (len(expected), len(classified)))
print('missing=%s' % missing)
print('extra=%s' % extra)
if reg: print('registry_module_entries=%s  (classified by hand; registry module sources are not parsed)' % reg)
if bare: print('bare_module_tokens=%s  (use module.<call>.<type>.<name>, one entry per resource and per module call)' % bare)
if unreached: print('unreached module dirs (no local module call found)=%s' % sorted(unreached))
sys.exit(1 if missing or extra or bare else 0)
PY
```
Expected: `missing=[]`, `extra=[]`, no `bare_module_tokens=` line, exit 0 (exit 1 on any missing,
extra or bare token). A `missing` entry is an unclassified resource (classify it — never drop it);
an `extra` entry is a mistyped or stale address in decisions.json (fix it); for a local module a
bare `module.<call>` token must be replaced by the full resource addresses. A registry-sourced
module call (non-local `source`) cannot be expanded to resource addresses: classify it in create
mode as `module.<call>.*`, which the program prints on `registry_module_entries=` for review by
hand instead of as extra. A module call with `for_each`/`count` is counted once in create mode:
§9 does not check per-key instance coverage, so list the keys from the variable default or tfvars
and check one `instance-<key>.yaml` per key by hand (`references/rgd-contracts.md` §8c). An `unreached module dirs` line means
`.tf` files sit in a directory no local module call points at: read the root module and classify
those resources by hand. Running it twice gives the same output.

## 10. Dependency order and cycle check (HCL level, discovery)
**Purpose:** the dependency order of the migrated resources and every reference cycle in the
Terraform source, which kro documents as failing RGD validation
[cite: https://kro.run/docs/concepts/rgd/static-type-checking/] (cycle-breaking rule:
`references/kro/rgd-reference.md` § Breaking a reference cycle). This is a discovery tool: it
reads the Terraform edges, so it keeps reporting a cycle after the RGD has broken it. The pass
gate for the generated RGD is §10b. **When to run:** before writing `rgd.yaml` (Phase 3), after
classification.

**Procedure** (read-only): HCL edges are resolved inside the module instance they were written
in (the `file` of each `cross_refs[]` entry gives the module prefix; a module called twice gives
two separate edge sets); edges through `data.*` nodes are collapsed (A → `data.X` → B becomes
A → B); consolidated children fold into their parent, except that a child whose
`consolidated_into_parent` entry has `"omitted": true` (its parent field is not written)
contributes no outgoing edges; edges to non-migrated addresses are dropped; module→module edges
expand to every migrated resource of that module.
```bash
python3 - /tmp/migrate-set.json /tmp/decisions.json <<'PY'
import json, os, re, sys
ms, dec = json.load(open(sys.argv[1])), json.load(open(sys.argv[2]))
base = lambda a: re.sub(r'\[[^\]]*\]', '', a)
mods = ms.get('hcl', {}).get('modules', []); unreached = set()
def srcdir(m):
    s = m.get('source') or ''
    return os.path.normpath(os.path.join(os.path.dirname(m['file']), s)) if s.startswith('.') else None
def prefixes(d, seen=()):   # every module-address prefix under which the .tf directory d is instantiated
    d = os.path.normpath(d or '.')
    if d == '.': return ['']
    out = []
    for m in mods:
        if srcdir(m) == d and m['name'] not in seen:
            out += [p + 'module.%s.' % m['name'] for p in prefixes(os.path.dirname(m['file']), seen + (m['name'],))]
    if not out: unreached.add(d)
    return out
cons = dec.get('consolidated_into_parent', {})
parent = {base(k): base(v['parent']) for k, v in cons.items()}
omitted = {base(k) for k, v in cons.items() if v.get('omitted')}   # folded field not written: its edges do not exist
keep = {base(a) for a in dec.get('class_b', [])}
is_data = lambda a: a.startswith('data.') or '.data.' in a
def nodes(a):
    a = parent.get(a, a)
    if re.fullmatch(r'(module\.[A-Za-z0-9_-]+\.)*module\.[A-Za-z0-9_-]+', a):   # module address: all migrated nodes inside it
        return [k for k in keep if k.startswith(a + '.')]
    return [a] if (a in keep or is_data(a)) else []                     # non-migrated resources are dropped
adj = {}
for x in ms.get('cross_refs', []):
    if x.get('source') == 'state': pairs = [(base(x['from']), base(x['to']))]
    else: pairs = [(p + x['from'], p + x['to']) for p in prefixes(os.path.dirname(x.get('file') or 'main.tf'))]
    for fr, to in pairs:
        if fr in omitted: continue
        for a in nodes(fr):
            for b in nodes(to):
                if a != b: adj.setdefault(a, set()).add(b)
deps = {}
for n in keep:   # collapse data.* hops: A -> data.X -> B becomes A -> B
    seen, stack, out = set(), list(adj.get(n, ())), set()
    while stack:
        m = stack.pop()
        if m in seen: continue
        seen.add(m)
        if m in keep: out.add(m)
        else: stack += list(adj.get(m, ()))
    deps[n] = out - {n}
idx, low, on, st, sccs, c = {}, {}, set(), [], [], [0]
def strong(v):   # Tarjan (recursion depth = graph depth; fine for Terraform-sized graphs)
    idx[v] = low[v] = c[0]; c[0] += 1; st.append(v); on.add(v)
    for w in sorted(deps[v]):
        if w not in idx: strong(w); low[v] = min(low[v], low[w])
        elif w in on: low[v] = min(low[v], idx[w])
    if low[v] == idx[v]:
        comp = []
        while True:
            w = st.pop(); on.discard(w); comp.append(w)
            if w == v: break
        sccs.append(sorted(comp))
sys.setrecursionlimit(10000)
for v in sorted(keep):
    if v not in idx: strong(v)
cyc = [s for s in sccs if len(s) > 1]
incyc = {n for s in cyc for n in s}
print('ORDER:', ' -> '.join(s[0] if len(s) == 1 else '[' + ' | '.join(s) + ']' for s in sccs))   # Tarjan emits dependencies first
for s in cyc: print('CYCLE: ' + ' <-> '.join(s))
for n in sorted(keep - incyc):
    seen, stack, hit = set(), list(deps[n]), set()
    while stack:
        m = stack.pop()
        if m in seen: continue
        seen.add(m)
        if m in incyc: hit.add(m)
        stack += list(deps[m])
    if hit: print('WAITS-ON-CYCLE: %s (via %s)' % (n, ', '.join(sorted(hit))))
if unreached: print('UNREACHED-MODULE-DIR: %s (edges in these files were not resolved; read them)' % sorted(unreached))
sys.exit(1 if cyc else 0)
PY
```
Output: one `ORDER:` line (dependencies first; a cycle prints as `[a | b]`), one `CYCLE:` line
per strongly connected set, one `WAITS-ON-CYCLE:` line per resource that depends on a cycle.
Exit 0 = no cycle. A repository-wide exit 1 is a recorded result even while unrelated RGDs are
authored; the per-RGD pass gate is §10b. Module→module edge expansion can merge mutually wired
modules into one coarse SCC: that only says "cycles exist" — refine it through `cross_refs` that
name the producing output/resource, or trace the resource-level cycle by hand, and never record
the coarse SCC as the cycle-break set. **Exit 1 means "cycles exist: record them"**, not a failed migration: record
each `CYCLE:` in decisions.json `needs_attention` and MIGRATION-NOTES §1, break it in the RGD
(`references/kro/rgd-reference.md` § Breaking a reference cycle), then pass §10b. Re-run discover
from the current reference if `cross_refs[]` entries lack `file` (older output resolves every HCL
edge as root-module). An `UNREACHED-MODULE-DIR:` line names `.tf` files whose edges could not be
placed; read them.

## 10b. RGD-level reference check (the pass gate)
**Purpose:** after `rgd.yaml` exists, prove from the RGD itself that every `${<id>.…}` reference
names a resource id in the same RGD and that the RGD-level graph is acyclic (the result §10
cannot show once a cycle is broken). Also flags references to `includeWhen`-gated resources
(`references/kro/rgd-reference.md` § Conditional Creation).
**When to run:** after each batch of changes (post-batch) at Phase 3, after every `rgd.yaml`
edit, and in the Phase 4 grounding loop; once per `rgd.yaml`.
```bash
python3 - <out>/<mode>/<rgd>/rgd.yaml <<'PY'
import re, sys, yaml
sys.setrecursionlimit(10000)
def interps(s):
    i = 0
    while (i := s.find('${', i)) >= 0:
        j, d, q = i + 2, 1, None
        while j < len(s) and d:
            ch = s[j]
            if q:
                if ch == '\\': j += 1
                elif ch == q: q = None
            elif ch in '"\'': q = ch
            elif ch == '{': d += 1
            elif ch == '}': d -= 1
            j += 1
        yield s[i + 2:j - 1]; i = j
def strings(o):
    if isinstance(o, str): yield o
    elif isinstance(o, dict):
        for v in o.values(): yield from strings(v)
    elif isinstance(o, list):
        for v in o: yield from strings(v)
def idents(ex):
    ex = re.sub(r'"(\\.|[^"\\])*"|\'(\\.|[^\'\\])*\'', '""', ex)
    bound = set(re.findall(r'\.\s*(?:map|filter|all|exists|exists_one|transformList|transformMap)\s*\(\s*([A-Za-z_]\w*)\s*,', ex))
    return set(re.findall(r'(?<![\w.?])([A-Za-z_]\w*)\s*\.\??\w', ex)) - bound
LIB = {'schema', 'each', 'json', 'base64', 'strings', 'math', 'lists', 'sets', 'optional', 'random', 'url', 'regex'}
bad = 0
for doc in yaml.safe_load_all(open(sys.argv[1])):
    if not isinstance(doc, dict) or doc.get('kind') != 'ResourceGraphDefinition': continue
    spec = doc.get('spec') or {}; res = [e for e in spec.get('resources') or [] if isinstance(e, dict)]
    ids = {e.get('id') for e in res}; gate = {e['id']: e.get('includeWhen') for e in res if e.get('includeWhen')}
    deps = {e['id']: set() for e in res}
    print('== RGD %s: %d resources' % ((doc.get('metadata') or {}).get('name'), len(res)))
    for e in res:
        rid = e['id']; loop = {k for f in e.get('forEach') or [] if isinstance(f, dict) for k in f}
        for s in strings([e.get('template'), e.get('includeWhen'), e.get('forEach'), e.get('externalRef')]):
            for ex in interps(s):
                for n in idents(ex) - LIB - loop:
                    if n in ids: deps[rid].add(n) if n != rid else None
                    else: bad = 1; print('UNKNOWN-ID: %s references %r (no resource with that id)' % (rid, n))
    for s in strings((spec.get('schema') or {}).get('status')):
        for ex in interps(s):
            for n in idents(ex) - LIB - ids: bad = 1; print('UNKNOWN-ID: schema.status references %r' % n)
    for r in sorted(deps):
        for g in sorted(deps[r] & set(gate)):
            if gate.get(r) != gate[g]:
                print('GATED-REF: %s references includeWhen-gated %s; when %s is skipped kro skips %s too (untested on a live kro)' % (r, g, g, r))
    idx, low, on, st, sccs, c = {}, {}, set(), [], [], [0]
    def strong(v):   # Tarjan: emits dependencies first
        idx[v] = low[v] = c[0]; c[0] += 1; st.append(v); on.add(v)
        for w in sorted(deps[v]):
            if w not in idx: strong(w); low[v] = min(low[v], low[w])
            elif w in on: low[v] = min(low[v], idx[w])
        if low[v] == idx[v]:
            comp = []
            while True:
                w = st.pop(); on.discard(w); comp.append(w)
                if w == v: break
            sccs.append(sorted(comp))
    for v in sorted(deps):
        if v not in idx: strong(v)
    print('ORDER:', ' -> '.join(x[0] if len(x) == 1 else '[' + ' | '.join(x) + ']' for x in sccs))
    for x in sccs:
        if len(x) > 1: bad = 1; print('CYCLE: ' + ' <-> '.join(x))
sys.exit(bad)
PY
```
Expected: an `ORDER:` line, no `UNKNOWN-ID:` and no `CYCLE:` lines, exit 0. Only `UNKNOWN-ID:` and
`CYCLE:` fail; the `ORDER:` line is one valid topological order, not a canonical one, so do not
compare it with §10's order. `UNKNOWN-ID: … 'var'` (or `'local'`) is Terraform interpolation text
quoted in an annotation or marker — paraphrase it (§5 step 4). `UNKNOWN-ID:` is a
reference to an id that does not exist (typo, or an id renamed in Phase 3 but not in the
template); fix it. `CYCLE:` is a cycle kro would reject; break it. `GATED-REF:` is a warning:
the referencing resource is skipped whenever the gated one is — apply the decision rule in
`references/kro/rgd-reference.md` § Referencing an includeWhen-gated resource and record each
kept one in decisions.json `needs_attention` and MIGRATION-NOTES §8. Variables bound by `map`/`filter`/`all`/`exists`
macros and `forEach` iterators are ignored; if a CEL library name is reported as unknown, read
the expression and say so in the checkpoint. Read-only; repeated runs print the same lines.
