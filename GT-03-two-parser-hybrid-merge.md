# GT-03 · Two-Parser Hybrid Merge with Conflict Reporting

> **Rank 3 of 6** — Gen-Tasklist (GT) sample pack · [← Cover](./GT-00-COVER.md)
> **Source:** `lib/migration-merge.mjs` (275 LOC)

---

## What it is

Some source documents are genuinely ambiguous — a file that's half pipe-table, half heading-list scores almost equally for two families (see the `ambiguous` flag in [GT-01](./GT-01-content-format-auto-detection.md)). Picking one parser would silently discard whatever the other would have captured. Instead, the pipeline runs **both** parsers and calls `mergeHybrid` to reconcile the two record streams into one.

The reconciliation isn't a naive overwrite. It's a **field-typed merge governed by a precedence ladder**: richer parsers win scalar fields, list-fields are unioned across all contributors, and — critically — when two parsers *disagree* on an enum field like `status`, the disagreement is recorded as a structured `Conflict` rather than being resolved away in silence.

---

## Business impact

- **Recovers data a single parser would drop.** Acceptance criteria captured only by the heading parser and a status captured only by the table parser both survive into the merged record.
- **Disagreements become visible, not silent.** Enum conflicts are surfaced into the migration report (`hybrid-merge conflict on status for TASK-007: done (table) vs in-progress (headings)`), so a human can adjudicate the few cases that matter.
- **Tunable, principled precedence.** "Most-specific parser wins" is encoded as an ordered list, so the policy is one readable constant — not scattered `if` branches.
- **Stable, predictable output.** Groups emit in first-seen order and unmergeable records pass through untouched, so the merge never reorders or loses a task.

---

## How it works

### 1. Group records by a merge key

Records from both parsers are bucketed by a key — a prefix-completed original ID, falling back to title — so the two views of the same task land in one group. Keyless records pass straight through:

```js
const ingest = (rec) => {
  const key = mergeKey(rec);                  // default: normalized originalId → id → title
  if (key == null) { unmerged.push(rec); return; }
  if (!groups.has(key)) { groups.set(key, []); order.push(key); }  // preserve first-seen order
  groups.get(key).push(rec);
};
for (const r of recordsA) ingest(r);
for (const r of recordsB) ingest(r);
```

### 2. Precedence is one ordered constant

The whole "who wins" policy lives in a single list — most-specific parser first. `rankOf` turns a parser tag into a sort rank; unknown tags sink to the bottom:

```js
export const DEFAULT_PRECEDENCE = [
  'markdown-headings-h3', 'markdown-headings-2col', 'markdown-headings-bullet',
  'markdown-table', 'checklist-subbullet', 'checklist-flat',
];

function rankOf(originParser, precedence) {
  const idx = precedence.indexOf(originParser);
  return idx === -1 ? Number.POSITIVE_INFINITY : idx;     // unknown → lowest precedence
}
```

### 3. Field-typed merge — three rules, one pass

Each field is merged according to its *kind*. List-fields union; enum-fields detect disagreement; everything else is highest-precedence-non-empty wins:

```js
for (const field of allFields) {
  if (UNION_FIELDS.has(field)) {                 // acceptance_criteria: concat + dedup, order-preserving
    const seen = new Set(), merged_arr = [];
    for (const rec of sorted) for (const item of rec[field] || []) {
      const k = typeof item === 'string' ? item : JSON.stringify(item);
      if (!seen.has(k)) { seen.add(k); merged_arr.push(item); }
    }
    if (merged_arr.length) merged[field] = merged_arr;
    continue;
  }

  if (ENUM_FIELDS.has(field)) {                  // status | priority | effort
    const contributors = sorted.filter((r) => hasValue(r[field]))
      .map((r) => ({ value: r[field], originParser: r.originParser }));
    if (!contributors.length) continue;
    merged[field] = contributors[0].value;       // top precedence wins the value …
    if (new Set(contributors.map((c) => String(c.value))).size > 1) {
      conflicts.push({ id: top.id || top.originalId || top.title, field, values: contributors }); // … but the disagreement is recorded
    }
    continue;
  }

  for (const rec of sorted) {                    // default: last-write-wins by precedence
    if (hasValue(rec[field])) { merged[field] = rec[field]; break; }
  }
}
```

### 4. Notes are concatenated; provenance is inherited

Free-text notes from every contributor are joined (deduped); identity/provenance fields (`source`, `line`, `raw`, `originParser`, `originalId`, `sectionAnchor`) are taken wholesale from the top contributor so the merged record keeps a coherent origin trail.

---

## Why this is more than "pick one"

```
ambiguous source ─┬─► parser A (table)     ┐
                  └─► parser B (headings)  ┘
                          │ group by key
                          ▼
        per field:  list → UNION        (keep everything)
                    enum → TOP wins  +  CONFLICT recorded (flag the disagreement)
                    scalar → highest-precedence non-empty
                          ▼
              merged records  +  conflicts[] → migration report
```

A single parser is a lossy projection of an ambiguous document. Parsing twice and merging by field-kind recovers the union of what either parser understood, while the conflict list keeps the merge *honest* about the handful of fields where the two genuinely disagreed.

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| No data lost to format ambiguity | parse both ways, union list-fields |
| Disagreements escalated, not hidden | enum mismatch → `conflicts[]` → report |
| Policy in one place | `DEFAULT_PRECEDENCE` ordered list |
| Coherent record identity | provenance taken from top contributor |
| Stable output | first-seen group order; keyless pass-through |
| Pure & testable | no I/O; `conflicts` returned as data |

---

## Where it lives

- `lib/migration-merge.mjs` → `mergeHybrid`, `mergeGroup`, `DEFAULT_PRECEDENCE`, the `UNION_FIELDS` / `ENUM_FIELDS` / `PROVENANCE_FIELDS` sets.
- `lib/parsers/_normalize.mjs` → `normalizeId` (the merge-key normalizer).
- Invoked from `scripts/migrate.mjs` only when the detector reports `hints.ambiguous` and both candidates are parser formats; conflicts flow into the ambiguous-report section.
