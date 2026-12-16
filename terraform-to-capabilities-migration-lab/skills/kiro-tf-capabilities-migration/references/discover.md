# Discover: build migrate-set.json from tfstate + HCL (+ CRD inventory)

## Purpose
Produce one redacted inventory, `/tmp/migrate-set.json`, that every later phase reads instead
of re-opening the tfstate: managed state resources (identity, redacted attributes,
`sensitive_fields`, module), data-mode state entries (addresses only), HCL blocks (`resource`, `data`, `variable`, `output`, `locals`,
`module`), dependency edges (`cross_refs`) and, with a reachable cluster, the installed ACK CRDs
(`cluster.ack_crds[]` with `group`, `kind`, `plural`). No TF→ACK mapping is applied here.

## When to run
Before migration (pre-migration): Phase 1, once, after the environment preflight. Re-run when
the Terraform inputs or the kube context change.

## Preconditions
- `python3` ≥ 3.8 (standard library only).
- `<source-dir>` holds the `.tf` files; a tfstate, if present, is JSON version 4 (preflight).
- Never `cat`/`head`/`jq` the tfstate into the transcript; this procedure prints counts only.

## Procedure
1. Write the parser to a working file outside the skill bundle and outside `<out>/`
   (idempotent: the heredoc overwrites the same file every time):
```bash
mkdir -p /tmp/tfmig && cat > /tmp/tfmig/discover.py <<'PY'
import argparse, json, os, re, subprocess, sys
ap = argparse.ArgumentParser()
ap.add_argument('--tf-path', required=True); ap.add_argument('--state')
ap.add_argument('--context', help="kube context; omit for offline"); ap.add_argument('--out', required=True)
a = ap.parse_args()
SENS = ('password', 'secret', 'token', 'private_key', 'privatekey', 'api_key', 'apikey', 'credentials', 'passphrase')
def sensitive(k): return any(p in k.lower() for p in SENS)
def redact(v, names):
    if isinstance(v, dict):
        return {k: '***REDACTED***' if (k in names or sensitive(k)) else redact(x, set()) for k, x in v.items()}
    if isinstance(v, list): return [redact(x, set()) for x in v]
    return v
state = a.state or (os.path.join(a.tf_path, 'terraform.tfstate') if os.path.exists(os.path.join(a.tf_path, 'terraform.tfstate')) else None)
resources, data_resources, xrefs = [], [], []
if state:
    st = json.load(open(state))
    if st.get('version', 0) < 4: sys.exit(f"unsupported tfstate version {st.get('version')} (need 4)")
    for r in st.get('resources', []):
        mod, insts = r.get('module', '') or '', r.get('instances', [])
        if r.get('mode') == 'data':   # kept apart so resources[] stays managed-only; used by the coverage diff
            for i, inst in enumerate(insts):
                key = inst.get('index_key'); addr = (mod + '.' if mod else '') + f"data.{r['type']}.{r['name']}"
                if key is not None: addr += f'["{key}"]' if isinstance(key, str) else f'[{int(key)}]'
                elif len(insts) > 1: addr += f'[{i}]'
                data_resources.append({'address': addr, 'type': r['type'], 'module': mod})
                xrefs += [{'from': addr, 'to': d, 'source': 'state'} for d in inst.get('dependencies') or []]
            continue
        if r.get('mode') != 'managed': continue
        for i, inst in enumerate(insts):
            attrs, key = inst.get('attributes') or {}, inst.get('index_key')
            addr = (mod + '.' if mod else '') + f"{r['type']}.{r['name']}"
            if key is not None: addr += f'["{key}"]' if isinstance(key, str) else f'[{int(key)}]'
            elif len(insts) > 1: addr += f'[{i}]'
            names = {k for k in attrs if sensitive(k)}
            for p in inst.get('sensitive_attributes') or []:   # v4: list of paths [{type,value}, ...]
                first = p[0] if isinstance(p, list) and p else p
                v = first.get('value') if isinstance(first, dict) else first
                if isinstance(v, str): names.add(v)
            ident = {('resource_id' if k == 'id' else k): attrs[k] for k in ('arn', 'id', 'name', 'region') if isinstance(attrs.get(k), str) and attrs[k]}
            resources.append({'address': addr, 'type': r['type'], 'module': mod,
                              'provider': r.get('provider', '').rsplit('/', 1)[-1].rstrip('"]'),
                              'identity': ident, 'attributes': redact(attrs, names), 'sensitive_fields': sorted(names)})
            xrefs += [{'from': addr, 'to': d, 'source': 'state'} for d in inst.get('dependencies') or []]
# HCL: brace-matched top-level blocks (no third-party parser needed)
BLOCK = re.compile(r'^(resource|data|variable|output|locals|module|import|moved)((?:\s+"[^"]*")*)\s*\{', re.M)
REF = re.compile(r'(?<![\w.])((?:data\.)?[a-z][a-z0-9]*_[a-z0-9_]+\.[A-Za-z0-9_-]+)(?:\.([A-Za-z0-9_.\[\]"*-]+))?')
def body_at(txt, i):
    depth, j, q = 0, i, False
    while j < len(txt):
        c = txt[j]
        if q:
            if c == '\\': j += 1
            elif c == '"': q = False
        elif c == '"': q = True
        elif c == '#' or txt.startswith('//', j):
            j = txt.find('\n', j); j = len(txt) if j < 0 else j; continue
        elif c == '{': depth += 1
        elif c == '}':
            depth -= 1
            if depth == 0: return txt[i + 1:j]
        j += 1
    return txt[i + 1:]
def attr(body, k):
    m = re.search(rf'^\s*{k}\s*=\s*(.+)$', body, re.M); return m.group(1).strip().strip('"') if m else None
hcl = {'variables': [], 'outputs': [], 'locals': {}, 'data': [], 'resources': [], 'modules': [], 'imports': [], 'moved': []}
for root, dirs, files in os.walk(a.tf_path):
    dirs[:] = [d for d in dirs if not d.startswith('.')]
    for fn in sorted(f for f in files if f.endswith('.tf')):
        path = os.path.join(root, fn); rel = os.path.relpath(path, a.tf_path); txt = open(path).read()
        for m in BLOCK.finditer(txt):
            kind, labels = m.group(1), re.findall(r'"([^"]*)"', m.group(2)); body = body_at(txt, m.end() - 1)
            if kind == 'variable':
                hcl['variables'].append({'name': labels[0], 'type': attr(body, 'type') or 'string', 'default': attr(body, 'default'),
                                         'description': attr(body, 'description') or '', 'sensitive': attr(body, 'sensitive') == 'true', 'file': rel})
            elif kind == 'output':
                hcl['outputs'].append({'name': labels[0], 'value_expr': attr(body, 'value'), 'description': attr(body, 'description') or '',
                                       'sensitive': attr(body, 'sensitive') == 'true', 'file': rel})
            elif kind == 'locals':
                for lm in re.finditer(r'^\s*([A-Za-z0-9_]+)\s*=\s*(.+)$', body, re.M): hcl['locals'][lm.group(1)] = lm.group(2).strip()
            elif kind == 'import':   # Terraform 1.5+ import {} block
                hcl['imports'].append({'to': attr(body, 'to'), 'id': attr(body, 'id'), 'file': rel})
            elif kind == 'moved':    # moved {} block: 'from' is no longer a resource address
                hcl['moved'].append({'from': attr(body, 'from'), 'to': attr(body, 'to'), 'file': rel})
            elif kind == 'module':
                hcl['modules'].append({'name': labels[0], 'source': attr(body, 'source'), 'file': rel,
                                       'count': attr(body, 'count'), 'for_each': attr(body, 'for_each')})
                # module -> module edges (module.<x>.<output> in the call body)
                for mm in sorted(set(re.findall(r'(?<![\w.])module\.([A-Za-z0-9_-]+)\.([A-Za-z0-9_]+)', body))):
                    if mm[0] != labels[0]:
                        xrefs.append({'from': f'module.{labels[0]}', 'to': f'module.{mm[0]}', 'via': mm[1], 'source': 'hcl-module', 'file': rel})
            else:
                refs = sorted({x.group(1) + ('.' + x.group(2) if x.group(2) else '') for x in REF.finditer(body)})
                entry = {'type': labels[0], 'name': labels[1], 'file': rel, 'line': txt.count('\n', 0, m.start()) + 1, 'references': refs}
                hcl['data' if kind == 'data' else 'resources'].append(entry)
                # resource AND data bodies emit edges (resource -> data -> resource is transitive)
                me = f'{labels[0]}.{labels[1]}' if kind == 'resource' else f'data.{labels[0]}.{labels[1]}'
                for ref in refs:
                    p = ref.split('.')
                    to = '.'.join(p[:3]) if p[0] == 'data' else '.'.join(p[:2])
                    if to != me: xrefs.append({'from': me, 'to': to, 'to_field': '.'.join(p[3 if p[0] == 'data' else 2:]), 'source': 'hcl', 'file': rel})
                for mm in sorted(set(re.findall(r'(?<![\w.])module\.([A-Za-z0-9_-]+)\.([A-Za-z0-9_]+)', body))):
                    xrefs.append({'from': me, 'to': f'module.{mm[0]}', 'via': mm[1], 'source': 'hcl-module', 'file': rel})
cluster = {'context': a.context, 'ack_crds': []}
if a.context:
    cmd = ['kubectl', 'get', 'crd', '-o', 'json', '--request-timeout=20s'] + ([] if a.context == 'current' else ['--context', a.context])
    try: p = subprocess.run(cmd, capture_output=True, text=True)
    except FileNotFoundError: p = subprocess.CompletedProcess(cmd, 127, '', 'kubectl not found')
    if p.returncode: cluster['error'] = p.stderr.strip()[:300]
    else:
        for c in json.loads(p.stdout)['items']:
            if '.services.k8s.aws' not in c['metadata']['name']: continue
            s = c['spec']; cluster['ack_crds'].append({'name': c['metadata']['name'], 'group': s['group'], 'kind': s['names']['kind'],
                'plural': s['names']['plural'], 'versions': [v['name'] for v in s['versions'] if v.get('served')]})
json.dump({'source': {'type': 'tf', 'path': os.path.abspath(a.tf_path), 'state_location': os.path.abspath(state) if state else None},
           'cluster': cluster, 'resources': resources, 'data_resources': data_resources, 'hcl': hcl, 'cross_refs': xrefs}, open(a.out, 'w'), indent=2, default=str)
print(f"state: {state or 'none'} | state resources: {len(resources)} | state data: {len(data_resources)} | hcl resources: {len(hcl['resources'])} | "
      f"variables: {len(hcl['variables'])} | outputs: {len(hcl['outputs'])} | ack_crds: {len(cluster['ack_crds'])}"
      + (f" | cluster error: {cluster['error']}" if 'error' in cluster else ''))
PY
```
2. Run it. Omit `--state` when there is no tfstate (it auto-detects
   `<source-dir>/terraform.tfstate`). Omit `--context` offline; `--context current` uses the
   current kube context.
   ```bash
   python3 /tmp/tfmig/discover.py --tf-path <source-dir> [--state <path/to/terraform.tfstate>] \
     [--context <ctx>|current] --out /tmp/migrate-set.json
   ```
   Expected: one summary line, e.g.
   `state: none | state resources: 0 | state data: 0 | hcl resources: 9 | variables: 6 | outputs: 3 | ack_crds: 0`.
   A `cluster error:` suffix means the CRD inventory is empty → offline classification.
3. Read the result by field, never as a dump of `attributes`:
   ```bash
   python3 -c "import json; d=json.load(open('/tmp/migrate-set.json')); [print(r['address'], r['type'], r['module'] or '-', sorted(r['identity'])) for r in d['resources']]; [print(r['type']+'.'+r['name'], r['file'], r['line']) for r in d['hcl']['resources']]"
   ```

## Output shape (what later phases rely on)
| Key | Meaning |
|---|---|
| `source.state_location` | tfstate path; `null` when absent → Adopt_Path not run |
| `data_resources[]` | data-mode state instances (`mode: data`): `address` (`[module.<m>.]data.<type>.<name>[<key>]`), `type`, `module`; no attributes. Used only by the coverage diff (`references/validate-all.md` §9, adopt mode) so a data source classified in `data_sources_ignored` is not a false extra |
| `resources[]` | managed state instances only: `address`, `type`, `module`, `provider`, `identity` (`arn`, `resource_id`, `name`, `region`), `attributes` (redacted), `sensitive_fields` |
| `hcl.resources[]` / `hcl.data[]` | `type`, `name`, `file`, `line`, `references` (resources/data referenced in the body) |
| `hcl.variables[]` | `name`, `type`, `default`, `description`, `sensitive` (one-line values only; read the file for multi-line defaults) |
| `hcl.outputs[]`, `hcl.locals`, `hcl.modules[]` | output value expressions, local expressions (do not use `len(hcl.locals)` as a count: nested map literals add inner keys), module calls with `name`, `source`, `file`, `count`, `for_each` (expression text or `null`) |
| `hcl.imports[]`, `hcl.moved[]` | top-level `import {}` blocks (`to`, `id`) and `moved {}` blocks (`from`, `to`), Terraform 1.5+. A `moved` `from` address is not a resource and gets no CR (classify the `to` address only); an imported resource is classified like any other and noted in decisions.json (seen in one stack) |
| `cross_refs[]` | `from` → `to` edges from state `dependencies` and HCL references, including edges from `data` block bodies (`from: data.<type>.<name>`) and module→module edges from module-call bodies (`from: module.<a>`, `to: module.<b>`, `via: <output>`, `source: hcl-module`). HCL edges carry the `file` they were written in and use module-relative names (`<type>.<name>`), so a module called twice is resolved per call (`references/validate-all.md` §10); filter to the migrated set before topological sorting (edges to excluded resources exist), and follow edges through data nodes to the resources they reference (A → `data.X` → B means A depends on B) |
| `cluster.ack_crds[]` | installed ACK CRDs: `name`, `group`, `kind`, `plural`, served `versions`; use `plural`, never pluralize by hand |

Redaction: any attribute whose key contains `password`, `secret`, `token`, `private_key`,
`api_key`, `credentials` or `passphrase` (at any depth), plus every top-level attribute named in
the state's `sensitive_attributes`, becomes `***REDACTED***` and is listed in `sensitive_fields`.

## Limits
A non-zero exit (e.g. `unsupported tfstate version`, a JSON decode error on a malformed tfstate)
is a hard stop: report it at Phase_Checkpoint 1 and do not hand-build the inventory. A tfstate
whose `version` is not 4 is rejected the same way (versions below 4 exit; read anything above 4
as unsupported and say so).
This output is authoritative over any resource count stated in the README or other prose.
The HCL pass is block-level and brace-matched, not a full HCL parser. Attribute values, nested
blocks, `count`/`for_each`, heredocs and multi-line expressions are read from the `.tf` file at
`file:line`. If a count looks wrong (e.g. a heredoc with unbalanced braces), compare with
`grep -nE '^(resource|data|variable|output|module) ' <source-dir>/*.tf` and read the file.

## Verification
- `python3 -c "import json; json.load(open('/tmp/migrate-set.json'))"` exits 0.
- Every block listed by the `grep` above appears in `hcl.resources[]`/`hcl.data[]`/`hcl.variables[]`.
- `python3 -c "import json; print(sum(len(r['sensitive_fields']) for r in json.load(open('/tmp/migrate-set.json'))['resources']))"`
  is at least the number of secret attributes you expect.
- Running steps 1–2 twice yields an identical file (`md5sum /tmp/migrate-set.json`).
