# GT-01 · Content-Based Format Auto-Detection

> **Rank 1 of 6** — Gen-Tasklist (GT) sample pack · [← Cover](./GT-00-COVER.md)
> **Source:** `lib/parsers/_detect.mjs` (267 LOC)

---

## What it is

The importer can ingest task lists in many shapes — GitHub-flavored pipe tables, `### TASK-001 — Title` heading lists, sprint checklists — but it refuses to make the user declare which one they have. This module is the classifier: given a file's **text content alone** (no filename, no I/O), it returns the most likely format family, a confidence score in `[0, 1]`, and ambiguity hints. It is a pure function, which is what makes the whole import pipeline testable.

The model is deliberately simple and honest: each family has **one narrow positive probe** that counts task-shaped matches; counts are normalized to a 0–1 score against a per-family *saturation* point; the top score wins; and the gap to the runner-up is reported so the caller knows when a decision is *too close to call*.

---

## Business impact

- **"It just imports."** A user runs `tasklist-migrate` against whatever they already have; the tool figures out the format. No config, no flag, no schema declaration.
- **Ambiguity is surfaced, not hidden.** When two families score within a small delta, the result is flagged `ambiguous` so the pipeline can parse both ways and merge (see [GT-03](./GT-03-two-parser-hybrid-merge.md)) instead of silently guessing wrong.
- **"Not a task list" is a first-class answer.** A document with zero task-shaped signals returns `format: 'none'` with high confidence — so audit notes and design docs are cleanly *skipped*, not mangled into garbage tasks.
- **False positives are designed out.** Probes are intentionally strict (a table must have an `id` column *and* two more task-signal columns), because a false positive propagates through the entire downstream pipeline.

---

## How it works

### 1. Narrow probes return raw match counts

Each probe is tuned to be specific. The table probe, for example, requires a real GFM header+separator pair, an `id` column, and at least two of {task/title, status, priority, effort, depends} — so a generic markdown table won't trip it:

```js
function probeMarkdownTable(text) {
  const lines = text.split(/\r?\n/);
  let count = 0;
  for (let i = 0; i < lines.length - 1; i++) {
    const header = lines[i], sep = lines[i + 1];
    if (!/^\s*\|.+\|\s*$/.test(header)) continue;                       // header is a pipe row
    if (!/^\s*\|?\s*:?-{3,}:?(\s*\|\s*:?-{3,}:?)+\s*\|?\s*$/.test(sep)) continue;  // GFM separator

    const cells = header.split('|').map((c) => c.trim().toLowerCase()).filter(Boolean);
    if (cells.length < 3 || !cells.some((c) => /\bid\b/.test(c))) continue;       // must have an id column

    let signals = 0;
    for (const c of cells) {
      if (/^(task|title|name|description)$/.test(c)) signals++;
      else if (/^(status|priority|effort)$/.test(c)) signals++;
      else if (/^depends?(\s|_)?on$/.test(c) || /^dependencies$/.test(c)) signals++;
    }
    if (signals >= 2) count++;                                          // id + 2 signals = a task table
  }
  return count;
}
```

The headings probe is the clever workhorse — a single regex matches `### task-001 — …`, `## TASK-NR01 — …`, `## TASK-FT-003 — …`, `### TASK-013.5 — …` and routes all of them to one parser that later disambiguates by *body shape*:

```js
const rx = /^#{2,4}\s+(?:task(?:[-\s][a-z0-9]+)*[-\s]?\d[\w.-]*)\s*[—\-–]\s*\S/gim;
return (text.match(rx) || []).length;
```

### 2. Counts → scores via saturation

Raw counts are meaningless across families (one good table is decisive; one heading is not), so each family declares a saturation point and the score ramps linearly to it, clipped at `1.0`:

```js
const SATURATION = Object.freeze({
  'markdown-table': 1,     // a single well-formed task table is enough
  'markdown-headings': 5,  // 5+ task-shaped headings = high confidence
  'checklist': 5,          // 5+ outer checkboxes
});

function scoreFromCount(count, saturation) {
  if (count <= 0) return 0;
  if (count >= saturation) return 1;
  return count / saturation;
}
```

### 3. Rank, then report the *gap* — the ambiguity signal

The top family is the answer, but the delta to the runner-up is the genuinely useful output. Below `AMBIGUITY_DELTA` (0.15) the caller is told the call is close and which family came second:

```js
export const AMBIGUITY_DELTA = 0.15;

const ranked = Object.entries(scores)
  .map(([format, confidence]) => ({ format, confidence }))
  .sort((a, b) => b.confidence - a.confidence);
const [top, second] = ranked;

const delta = top.confidence - second.confidence;
const hints = { probes: counts };
if (second.confidence > 0) {
  hints.runnerUp  = { format: second.format, confidence: second.confidence };
  hints.delta     = delta;
  hints.ambiguous = delta < AMBIGUITY_DELTA;          // ← the hybrid-merge trigger
}
return { format: top.format, confidence: top.confidence, hints };
```

### 4. Absence of signal is itself a confident answer

`Family F` is the deliberate "this is not a task list" verdict — every positive probe scored zero on a non-trivial document. It's returned at `0.9` confidence so the caller *skips* the file rather than forcing a parse:

```js
if (top.confidence === 0) {
  return { format: 'none', confidence: 0.9, hints: { probes: counts } };
}
```

Short or empty inputs short-circuit to `unknown` (`< MIN_TEXT_LENGTH = 32`), so noise can't produce a spurious high score.

---

## Why content-only is the right boundary

The module documents its own seam: filename hints and the disambiguation thresholds live in the *caller* (`scripts/migrate.mjs`), not here. The detector knows nothing about files — it scores text. That keeps it a pure function with a tiny surface, trivially unit-testable against string fixtures, and reusable anywhere a format guess is needed.

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| Zero-config import | content probes pick the family |
| Close calls trigger a smarter path | `delta < AMBIGUITY_DELTA` → hybrid-merge |
| Non-task docs are skipped cleanly | `format: 'none'` at 0.9 confidence |
| Low false-positive rate | strict probes (id column + 2 signals; task-shaped headings) |
| Cross-family comparability | per-family saturation normalization |
| Trivially testable | pure `detect(text)` — no fs, no filenames |

---

## Where it lives

- `lib/parsers/_detect.mjs` → `detect`, the three probes, `scoreFromCount`, `AMBIGUITY_DELTA`, `SATURATION`.
- Consumed by `scripts/migrate.mjs`, which maps the detected family to a concrete parser (`markdown-table.mjs`, `markdown-headings.mjs`, `checklist.mjs`, `csv.mjs`, `todo-txt.mjs`) and applies the filename-hint boost.
