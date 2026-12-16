# Render resources/*.yaml from rgd.yaml (review-only CRs)

## Purpose
`rgd.yaml` is the source of truth; `resources/<file>.yaml` are review-only renders of what one
instance of the RGD creates. This procedure regenerates them mechanically from the RGD
templates and one instance file, so they cannot drift from the RGD after a template or id edit.
**The renderer is the only writer of `resources/*.yaml` once `rgd.yaml` exists**: Phase 2 drafts
keep `${schema.spec.*}` text, which the render resolves; never hand-patch a render.
Rendering rule (assumption, see below): `${schema.spec.*}` and `${schema.metadata.name|namespace}`
references are resolved from the instance file (falling back to the SimpleSchema `default=`);
sibling references (`${<id>.status.…}`, `${<id>.spec.…}`) and compound expressions stay as
CEL text.

## When to run
After all migration work (post-migration): in Phase 4, once `instance.yaml` exists, and again
after every `rgd.yaml` or instance-file edit. Write Phase 2 drafts with the final resource ids
(Kind → camelCase, or the `same_kind_multiples` role token) so Phase 2 CEL already names the
Phase 3 ids. Render composing (root) RGDs too: validate-all warns on an RGD directory without
`resources/`.

## Preconditions
- `<out>/<mode>/<rgd>/rgd.yaml` passes validate-all and §10b (`references/validate-all.md`).
- An instance file without secret values. Render from `instance.yaml`; if there is none, from the
  first `instance-<env>.yaml` in `ls` sort order, and record that choice in decisions.json.
- `python3` with PyYAML.

## Procedure
**Copy the heredoc verbatim** — regex backslashes are single (`\$\{`, `\.`); a doubled
backslash turns the program into a silent no-op. The program self-checks its pattern and exits
1 on a mistranscription.

1. Preview (writes nothing; prints `would write`/`unchanged` per file and a unified diff):
```bash
python3 - <out>/<mode>/<rgd>/rgd.yaml <out>/<mode>/<rgd>/<instance-file> <out>/<mode>/<rgd>/resources --dry-run <<'PY'
import difflib, json, os, re, sys, yaml
rgd_p, inst_p, outdir = sys.argv[1:4]; dry = '--dry-run' in sys.argv[4:]
PATH = re.compile(r'\$\{schema\.(spec|metadata)((?:\.[A-Za-z_][A-Za-z0-9_]*)+)\}')
if not PATH.fullmatch('${schema.spec.a}'): sys.exit('ERROR pattern mistranscribed (doubled backslashes?): copy the heredoc verbatim')
rgd = next(d for d in yaml.safe_load_all(open(rgd_p)) if isinstance(d, dict) and d.get('kind') == 'ResourceGraphDefinition')
inst = next(d for d in yaml.safe_load_all(open(inst_p)) if isinstance(d, dict))
print('instance:', inst_p)
sch = (rgd['spec'].get('schema') or {}).get('spec') or {}
md = inst.get('metadata') or {}
vals = {'spec': inst.get('spec') or {}, 'metadata': {'name': md.get('name'), 'namespace': md.get('namespace', 'default')}}
MISS = object()
def default(parts):   # SimpleSchema 'type | default=X' for a field absent from the instance file
    node = sch
    for k in parts:
        node = node.get(k, MISS) if isinstance(node, dict) else MISS
    if not isinstance(node, str): return MISS
    m = re.search(r'default=("(?:[^"\\]|\\.)*"|\S+)', node)
    if not m: return MISS
    v, t = m.group(1), node.split('|')[0].strip()
    if v.startswith('"'): return json.loads(v)
    return int(v) if t == 'integer' else float(v) if t == 'number' else (v == 'true') if t == 'boolean' else v
def lookup(root, parts):
    node = vals[root]
    for k in parts:
        node = node.get(k, MISS) if isinstance(node, dict) else MISS
    return default(parts) if node is MISS and root == 'spec' else node
def text(v):
    return ('true' if v else 'false') if isinstance(v, bool) else json.dumps(v) if isinstance(v, (dict, list)) else str(v)
kept = []
def sub(o, it=None):   # it = (iterator name, element) when expanding a forEach member
    if isinstance(o, dict): return {k: sub(v, it) for k, v in o.items()}
    if isinstance(o, list): return [sub(v, it) for v in o]
    if not isinstance(o, str): return o
    if it:
        ipat = re.compile(r'\$\{' + re.escape(it[0]) + r'((?:\.[A-Za-z_][A-Za-z0-9_]*)*)\}')
        def iv(m):
            v = it[1]
            for k in filter(None, m.group(1).split('.')): v = v.get(k, MISS) if isinstance(v, dict) else MISS
            return v
        m = ipat.fullmatch(o)
        if m and iv(m) is not MISS: return iv(m)
        o = ipat.sub(lambda m: m.group(0) if iv(m) is MISS else text(iv(m)), o)
    m = PATH.fullmatch(o)
    if m:
        v = lookup(m.group(1), m.group(2)[1:].split('.'))
        if v is MISS: kept.append(o); return o
        return v
    def one(m):
        v = lookup(m.group(1), m.group(2)[1:].split('.'))
        if v is MISS: kept.append(m.group(0)); return m.group(0)
        return text(v)
    out = PATH.sub(one, o)
    if '${' in out and 'schema.' in out: kept.append(out)   # compound expressions with schema refs stay CEL
    return out
class D(yaml.SafeDumper): pass
def s_rep(d, s):
    style = '|' if '\n' in s else '"' if '${' in s else None
    return d.represent_scalar('tag:yaml.org,2002:str', s, style=style)
D.add_representer(str, s_rep)
kebab = lambda s: re.sub(r'(?<=[a-z0-9])(?=[A-Z])|(?<=[A-Z])(?=[A-Z][a-z])', '-', s).lower()
res = [e for e in rgd['spec'].get('resources') or [] if isinstance(e, dict) and e.get('template')]
kinds = [e['template'].get('kind') for e in res]
os.makedirs(outdir, exist_ok=True)
produced, bad = set(), 0
for e in res:
    t = e['template']
    base = kebab(t['kind']) if kinds.count(t['kind']) == 1 and not e.get('forEach') else kebab(e['id'])
    jobs, note = [(base + '.yaml', None)], ''
    fe = e.get('forEach') or []
    if fe:
        note = ' forEach (rendered once, iterator kept as CEL: source list not resolvable)'
        if len(fe) == 1 and isinstance(fe[0], dict) and len(fe[0]) == 1:
            (var, expr), = fe[0].items(); m = PATH.fullmatch(str(expr))
            lst = lookup(m.group(1), m.group(2)[1:].split('.')) if m else MISS
            if isinstance(lst, list):
                jobs = [('%s-%d.yaml' % (base, i), (var, el)) for i, el in enumerate(lst)]
                note = ' forEach expanded per element of %s (structurally validated only)' % expr
    for name, it in jobs:
        kept.clear(); r = sub(t, it)
        body = yaml.dump(r, Dumper=D, sort_keys=False, allow_unicode=True, width=10000)
        p = os.path.join(outdir, name); produced.add(os.path.abspath(p))
        old = open(p).read() if os.path.exists(p) else ''
        state = 'unchanged' if old == body else ('would write' if dry else 'wrote')
        print('%-11s %s  (id %s; CEL kept: %d%s)' % (state, p, e['id'], body.count('${'), note))
        for k in sorted(set(kept)): print('   KEPT-SCHEMA-CEL', k[:100])
        def strs(o):
            if isinstance(o, str): yield o
            elif isinstance(o, (dict, list)):
                for v in (o.values() if isinstance(o, dict) else o): yield from strs(v)
        for v in strs(r):   # gate: every ${schema. left in the render must be accounted for by a KEPT-SCHEMA-CEL entry
            i = 0
            while (i := v.find('${schema.', i)) >= 0:
                tok = v[i:v.find('}', i) + 1]; i += 1
                if not any(tok in k for k in kept): bad = 1; print('   ERROR unresolved', tok[:100])
        if dry and old != body: sys.stdout.writelines(difflib.unified_diff(old.splitlines(1), body.splitlines(1), p, p + ' (rendered)'))
        if not dry and old != body: open(p, 'w').write(body)
for f in sorted(os.listdir(outdir)):
    q = os.path.abspath(os.path.join(outdir, f))
    if f.endswith('.yaml') and q not in produced: bad = 1; print('STALE      ', q, '(not produced by this render; delete it, then re-run)')
sys.exit(bad)
PY
```
2. Read the diff. Expected changes: resolved schema values, re-quoted strings. Every removed
   line is either an annotation or comment (accept) or a spec field that is missing from
   `rgd.yaml` (fix `rgd.yaml` and re-render; never patch `resources/*.yaml`). A value you resolved
   by hand inside compound CEL reverts to CEL text on re-render — that is expected. `STALE` lines
   name files from an old id, Kind or filename: delete them.
3. Run the same command without `--dry-run`; it prints `wrote` or `unchanged` per file and exits
   1 on any `ERROR unresolved` or `STALE` line.
4. **Mandatory gate:** `grep -l '\${schema\.' <out>/<mode>/<rgd>/resources/*.yaml` must list
   only files that printed `KEPT-SCHEMA-CEL`; any other hit means the render did not run as
   shipped — re-copy the heredoc and re-run step 3.
5. Re-run validate-all over the mode (`references/validate-all.md` §5) and the comment budget
   check; renders carry no comments, so provenance stays in the `rekoncile.io/*` annotations
   copied from the template.

Filenames follow `naming_conventions`: `<kind-kebab-case>.yaml` when the Kind occurs once in the
RGD, otherwise the kebab-cased resource id (`deadLetterQueue` → `dead-letter-queue.yaml`). A
`forEach` resource whose single iterator is a whole `${schema.spec.<list>}` resolvable from the
instance file renders one document per element as `<kebab-id>-<index>.yaml` (iterator
references `${<var>}` / `${<var>.<field>}` resolved; compound iterator CEL stays CEL); otherwise
it renders once as `<kebab-id>.yaml` with the iterator kept as CEL. *(Assumption: per-element
expansion was chosen so reviewers see one CR per element; structurally validated only.)* Every
string still containing `${` is written double-quoted with escaped inner quotes; multi-line
strings are written as `|` block scalars with bare inner quotes (`references/kro/rgd-reference.md`
§ YAML Quoting Rules). `KEPT-SCHEMA-CEL` lines list schema references left as CEL because they
sit inside a compound expression (`.format()`, ternary, `map()`) or have no instance value and
no default; read each one.

**Assumption (open):** renders resolve schema references and keep sibling CEL, as the Output
Layout states. The alternative — keeping every `${…}` verbatim — never drifts from rgd.yaml but
duplicates it; it was not chosen.

## Verification
- Step 3 exits 0 with no `ERROR unresolved` and no `STALE` line, and the step 4 grep lists only
  `KEPT-SCHEMA-CEL` files. Idempotence alone is not proof: a no-op render is idempotent too.
- Step 3 run twice: the second run prints `unchanged` for every file.
- validate-all exits 0 for the mode.

What this proves: validate-all checks the renders' structure (YAML parse, annotations, template
keys, labels, top-level spec keys against the CRD or snapshot, comment ratio). It does not
evaluate CEL: the kept sibling and compound expressions, and the per-element forEach expansion,
are not semantically verified — say so in MIGRATION-NOTES §8.
