# Comment budget check

## Purpose
Keep generated YAML readable: provenance lives in the machine-readable `rekoncile.io/*`
annotations, not in prose comments. One pinned algorithm makes every measurement of the same
file give the same number.

## Rule
The binding rule is `authoring-contract.json` → `rgd_template_rules.comment_budget` (single
source of truth; this file only summarises it): comment bytes ≤ 10% of file bytes (10% is the
enforced limit; ~8% is a safety margin, not a second limit) in `rgd.yaml`, each `resources/*.yaml` and **every** `instance*.yaml`
(`instance.yaml`, `instance-<env>.yaml` alike). In instance files comments are optional — at
most one short trailing comment per literal, no whole-line comments. Files under 2048 B get zero
comments except the one-line kro header on `rgd.yaml` (the pinned procedure prints `FAIL` for
any other comment there, even within 10%); a mandated note on such a file goes elsewhere (table
below). If the repository ships its own output checker, read it first and satisfy the stricter
rule.

Allowed in budgeted files: the mandatory one-line kro header on `rgd.yaml`
(`# Generated for kro <api> (target controller image: kro <v>)`; it counts toward the 10%), the
VERIFY/Detect header lines only when the RGD emits a version-dependent primitive and the file is
~2.5 KB or more (`references/kro/rgd-reference.md` § Required header comment), and (files of ~2 KB or more) one short line where a constraint is
non-obvious (create-time-only field, field omitted because absent from the CRD, consolidated
child's TF origin, `# VERIFY` for a version-dependent primitive or unverified shape). Not
allowed: banner/separator blocks, multi-line per-resource preambles, restated phase narrative,
and per-field `#` comment runs in `schema` blocks or instance files — schema provenance goes in
the field's `description=` marker, cross-module placeholder explanations in MIGRATION-NOTES
(measured: a ~90-line schema block with per-field comments hit 17.8%; with `description=`
markers instead, 4.7%).

Why small files need care: one 2–3 line comment (~70–94 B) on a ~800 B CR is already >10%, a
single ~100 B note on a ~1 KB file exceeds it, files of 1–2 KB measured 10.5–16.2% with one or two
explanatory comments, one trailing comment per literal on a ~1 KB instance file measured
27–36%, and the full three-line kro header alone measured 12.5–15.4% on 1.8–2.3 KB RGDs (one
line: 3.5–4.5%).

**Where the note goes instead** (files under ~2 KB, or any file over budget):

| Note | Put it in |
|---|---|
| `# VERIFY` (version-dependent primitive, unverified shape, field names not web-verified) | `rekoncile.io/tf-attributes` annotation on that CR/template, plus MIGRATION-NOTES §8 |
| create-time-only / immutable field | the schema field's `description=` marker |
| `omit()` feature-gate note / header VERIFY and Detect lines | `rekoncile.io/tf-attributes` annotation of the template that uses the primitive, plus MIGRATION-NOTES §8 |
| CRD-required minimum on adopt (once per `rgd.yaml`, not per template) | `rekoncile.io/tf-attributes` annotation |
| cross-RGD placeholder provenance | the consuming schema field's `description=` or MIGRATION-NOTES §1 — never a trailing instance comment |
| field omitted (absent from CRD / unverified offline) | decisions.json `needs_attention` + MIGRATION-NOTES §6 |

## Algorithm (pinned)
For each line: comment bytes = UTF-8 bytes from the first `#` that starts a YAML comment (at
line start or after a space/tab, and not inside a single- or double-quoted string) to the end
of the line, newline excluded. Ratio = sum over lines ÷ total file bytes. Lines inside block
scalars are measured the same way.

## When to run
After each batch of changes (post-batch): after writing the RGD, its CRs and instance files, and
again after **every** comment edit or repair edit.

## Preconditions
Files written under `<out>/<mode>/<rgd>/`; `python3` available.

## Procedure
1. Measure (read-only; prints one line per file; also flags whole-line comments in instance files):
```bash
python3 - <out>/<mode>/<rgd>/rgd.yaml <out>/<mode>/<rgd>/resources/*.yaml <out>/<mode>/<rgd>/instance*.yaml <<'PY'
import os, re, sys
def cbytes(line):
    sq = dq = False; i = 0
    while i < len(line):
        ch = line[i]; prev = line[i-1] if i else ' '
        if dq:
            if ch == '\\': i += 1
            elif ch == '"': dq = False
        elif sq:
            if ch == "'":
                if line[i+1:i+2] == "'": i += 1
                else: sq = False
        elif ch in '"\'' and prev in ' \t:[{,-':
            dq, sq = ch == '"', ch == "'"
        elif ch == '#' and prev in ' \t':
            return len(line[i:].encode())
        i += 1
    return 0
bad = 0
for p in sys.argv[1:]:
    if not os.path.isfile(p): continue
    raw = open(p, 'rb').read(); lines = raw.decode().split('\n')
    c = sum(cbytes(l) for l in lines)
    hdr = cbytes(lines[0]) if lines and lines[0].startswith('# Generated for kro') else 0
    r = 100 * c / len(raw) if raw else 0
    bad |= r > 10
    print(f"{'OVER' if r > 10 else 'ok  '} {p}: {c}/{len(raw)} B = {r:.1f}% (header {hdr} B)")
    if len(raw) < 2048 and c - hdr > 0:
        bad = 1; print(f"FAIL {p}: {c - hdr} B of comments in a file under 2 KB (only the one-line kro header is allowed)")
    b = os.path.basename(p)
    if b.startswith('instance') and b.endswith('.yaml'):
        for n, l in enumerate(lines, 1):
            if re.match(r'^\s*#', l): bad = 1; print(f"FAIL {p}:{n}: whole-line comment in instance file")
sys.exit(1 if bad else 0)
PY
```
   Expected: every line `ok`, no `FAIL`, exit 0.
2. If a file is OVER or FAIL: delete banners and narrative first; in instance files drop the
   optional trailing comments; on files under 2 KB remove every comment except the one-line kro
   header and move each note per the table above. Re-run step 1. A file of 2 KB or more within
   budget passes; there a non-zero comment count alone is not a failure.

## Verification
Step 1 exits 0. The procedure is read-only, so repeated runs on unchanged files print identical
numbers.
