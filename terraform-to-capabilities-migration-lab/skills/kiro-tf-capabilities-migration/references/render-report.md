# render-report: write report.html

## Purpose
Produce the single-page `report.html`: phase decisions with ⚠️ Needs Attention items,
classification (Class A / adopt / unsupported and out of scope), the RGD → template → dependency
graph as tables, discovered resources (identity only, never attributes), emitted manifests with
their adoption annotations, and validation findings with which checks ran. It is a
self-contained HTML file with no external assets.

## When to run
After all migration work (post-migration): Phase 4, after validate-all exits 0 and the stray-file
cleanup, and again after any later fix.

## Preconditions
- `/tmp/migrate-set.json` (`references/discover.md`), `/tmp/decisions.json`
  (`references/decisions-json.md`), `<out>/<mode>/findings.json` (`references/validate-all.md`).
- `python3` with PyYAML. Without PyYAML, state in MIGRATION-NOTES §8 that report.html was not
  rendered and give the command below; do not hand-write a substitute HTML.

## Procedure
1. Write the renderer to a working file outside the skill bundle and outside `<out>/`:
```bash
mkdir -p /tmp/tfmig && cat > /tmp/tfmig/render_report.py <<'PY'
import argparse, glob, html, json, os
import yaml
ap = argparse.ArgumentParser()
ap.add_argument('--migrate-set', required=True); ap.add_argument('--decisions', required=True)
ap.add_argument('--output', required=True); ap.add_argument('--out', required=True)
a = ap.parse_args()
ms, dc = json.load(open(a.migrate_set)), json.load(open(a.decisions))
E = lambda s: html.escape(str(s))
def docs(p):
    try: return [d for d in yaml.safe_load_all(open(p)) if isinstance(d, dict)]
    except yaml.YAMLError: return []
def table(head, rows):
    if not rows: return '<p>None.</p>'
    return ('<table><tr>' + ''.join(f'<th>{E(h)}</th>' for h in head) + '</tr>'
            + ''.join('<tr>' + ''.join(f'<td>{E(c)}</td>' for c in r) + '</tr>' for r in rows) + '</table>')
h = [f"<h1>Terraform → ACK/KRO Migration Report</h1><p>Path: <b>{E(dc.get('path', '?'))}</b> · Source: {E(ms['source']['path'])} · "
     f"tfstate: {E('present' if ms['source'].get('state_location') else 'absent')}</p>", '<h2>Phase decisions</h2>']
cps = dc.get('checkpoints') or []
for cp in cps:
    h.append(f"<section><h3>{E(cp.get('phase'))} — {E(cp.get('operator_response', ''))}</h3>")
    h += [f'<div class="attention">⚠ {E(x)}</div>' for x in cp.get('needs_attention') or []]
    h.append('<ul>' + ''.join(f"<li><b>{E(d.get('title'))}</b>: {E(d.get('detail'))}</li>" for d in cp.get('decisions') or []) + '</ul>')
    if cp.get('operator_notes'): h.append(f"<p><i>{E(cp['operator_notes'])}</i></p>")
    h.append('</section>')
if not cps: h.append('<p>No checkpoints recorded.</p>')
h.append('<h2>Classification</h2>')
h.append(table(['Class', 'Address', 'Reason'], [('A (retained in Terraform)', x, '') for x in dc.get('class_a') or []]
               + [('B (create)' if dc.get('path') == 'create' else 'B (adopt)', x, '') for x in dc.get('class_b') or []]
               + [('Unsupported / out of scope', u.get('address'), u.get('reason')) for u in dc.get('unsupported') or []]))
h.append('<h2>Resource graph (RGD → templates → dependencies)</h2>')
rows = []
for p in sorted(glob.glob(f'{a.output}/*/*/rgd.yaml')):
    for d in docs(p):
        if d.get('kind') == 'ResourceGraphDefinition':
            for r in (d.get('spec') or {}).get('resources') or []:
                t = r.get('template') or {}; deps = sorted({o['id'] for o in d['spec']['resources'] if o.get('id') != r.get('id') and '${' + str(o.get('id')) + '.' in json.dumps(t)})
                rows.append((d['metadata']['name'], r.get('id'), f"{t.get('apiVersion')}/{t.get('kind')}", ', '.join(deps) or '—'))
h.append(table(['RGD', 'Resource id', 'Kind', 'Waits on'], rows))
h.append(table(['From', 'To', 'Source'], [(x['from'], x['to'], x.get('source')) for x in ms.get('cross_refs') or []]))
h.append('<h2>Discovered resources</h2>')
h.append(table(['Address', 'Type', 'Module', 'Identity'], [(r['address'], r['type'], r.get('module') or '—', ', '.join(f'{k}={v}' for k, v in r.get('identity', {}).items())) for r in ms.get('resources') or []]
               + [(f"{r['type']}.{r['name']}", r['type'], r['file'], '(HCL)') for r in ms.get('hcl', {}).get('resources') or []]))
h.append('<h2>Emitted manifests</h2>')
mrows = []
for p in sorted(glob.glob(f'{a.output}/*/*/**/*.yaml', recursive=True)):
    for d in docs(p):
        an = (d.get('metadata') or {}).get('annotations') or {}
        mrows.append((os.path.relpath(p, a.output), d.get('kind'), (d.get('metadata') or {}).get('name'), an.get('services.k8s.aws/adoption-policy', '—'), an.get('services.k8s.aws/deletion-policy', '—')))
h.append(table(['File', 'Kind', 'Name', 'adoption-policy', 'deletion-policy'], mrows))
h.append('<h2>Validation findings</h2>')
for fp in sorted(glob.glob(f'{a.output}/*/findings.json')):
    fj = json.load(open(fp))
    h.append(f"<h3>{E(fj.get('mode'))}</h3><p>Checks: {E(fj.get('checks'))}</p>")
    h.append(table(['Severity', 'File', 'Message'], [(x['severity'], x['file'], x['message']) for x in fj.get('findings') or []]))
css = ('body{font-family:sans-serif;max-width:1100px;margin:auto}table{border-collapse:collapse;width:100%;margin:8px 0}'
       'td,th{border:1px solid #ccc;padding:4px;font-size:13px;text-align:left}.attention{background:#fff3cd;padding:6px;margin:4px 0}')
open(a.out, 'w').write(f'<!doctype html><html><head><meta charset="utf-8"><title>Migration report</title><style>{css}</style></head><body>{chr(10).join(h)}</body></html>\n')
print(f'wrote {a.out}: {len(cps)} checkpoints, {len(mrows)} manifests')
PY
```
2. Pre-render sweep (read-only; expect no output from either line). Prose that quotes the
   empty-section sentinel or the redaction marker trips the post-render greps, and a sentence
   naming a forbidden Terraform command must carry its negation on the same physical line
   (line-based repository checkers read one line at a time):
   ```bash
   grep -noE 'No checkpoints recorded|\*\*\*REDACTED\*\*\*|BEGIN [A-Z ]*PRIVATE KEY' /tmp/decisions.json <out>/MIGRATION-NOTES.md
   grep -nE 'terraform (state rm|apply|destroy)' <out>/MIGRATION-NOTES.md | grep -viE "never|do not|don't|must not|no "
   ```
   Fix each hit in decisions.json or MIGRATION-NOTES (describe the marker instead of typing it;
   join a wrapped sentence onto one line), then continue.
3. Clean the tree, render, then assert:
   ```bash
   find <out> \( -name '*.bak' -o -name '*~' -o -name '*.orig' \) -delete
   python3 /tmp/tfmig/render_report.py --migrate-set /tmp/migrate-set.json \
     --decisions /tmp/decisions.json --output <out> --out <out>/report.html
   grep -qF '<p>No checkpoints recorded.</p>' <out>/report.html && echo "FAIL: decisions.json keys wrong"
   grep -o 'class="attention"' <out>/report.html | wc -l     # = number of needs_attention items
   python3 -c "import json; print(sum(len(c.get('needs_attention') or []) for c in json.load(open('/tmp/decisions.json'))['checkpoints']))"
   grep -oE '\*\*\*REDACTED\*\*\*|BEGIN [A-Z ]*PRIVATE KEY' <out>/report.html | wc -l   # expect 0
   ```
   Expected: `wrote <out>/report.html: <n> checkpoints, <m> manifests`, no `FAIL`, the two
   attention counts equal, last count 0. Count with `grep -o … | wc -l`, never `grep -c`:
   `grep -c` counts matching lines, so it under-counts on long lines. The sentinel grep matches
   the full `<p>No checkpoints recorded.</p>` element so decision text cannot trigger it. In a
   must-not-appear `grep -q … && echo FAIL` check, grep exit status 1 (no match) means pass.
   Every `<mode>/findings.json` present is rendered, so `--mode both` needs no merge step.
   A nonzero secret count is traced to its context first (`grep -oE '.{60}(REDACTED|PRIVATE KEY).{20}' <out>/report.html`):
   decision prose that typed the marker literally is fixed in decisions.json (`references/decisions-json.md`), a real value is a leak.
4. A wrong key in decisions.json does not error — it renders an empty section. If a section is
   empty, fix decisions.json against `references/decisions-json.md` and re-render.

## Verification
The sweep in step 2 prints nothing and the asserts in step 3 pass; opening the file shows every checkpoint. Rendering twice from the
same inputs produces an identical file.
