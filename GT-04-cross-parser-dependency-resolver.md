# GT-04 · Cross-Parser Dependency Resolver

> **Rank 4 of 6** — Gen-Tasklist (GT) sample pack · [← Cover](./GT-00-COVER.md)
> **Source:** `lib/migration-resolver.mjs` (363 LOC)

---

## What it is

Human task lists reference dependencies the human way: *"depends on NR01"*, *"after task-008a"*, *"needs TASK-FT-003"*. But once imported, every task gets a canonical ID like `TASK-005`, so those raw references are dangling. This module is the second migration pass that repairs them.

It runs **after** shards are written (each carrying a `[origId: <raw>]` breadcrumb) and **before** the index is rebuilt. It builds a reverse-lookup map from the breadcrumbs, resolves every `depends_on` token through a four-strategy fallback, drops the unresolvable ones with an *idempotent* annotation, and returns **patches only for shards that actually changed**. It is pure — it computes the rewrites; the caller applies them atomically.

---

## Business impact

- **The dependency graph survives import.** Human-written cross-references become real, navigable `TASK-NNN` links — which is exactly what the planner in [GT-02](./GT-02-dependency-aware-planner-dual-views.md) needs to compute "what's next."
- **Nothing is lost silently.** A reference that can't be resolved is dropped from `depends_on` *and* recorded as `[unresolved-dep: <raw>]` in the task's notes, so the broken link is visible and auditable.
- **Safe to re-run.** The pass is idempotent: it never duplicates an annotation, and a second consecutive run produces zero patches. Migrations can be retried without corruption.
- **Tolerant of messy human input.** Case differences, missing `TASK-` prefixes, and alias spellings all resolve through layered fallbacks rather than failing.

---

## How it works

### 1. Build a reverse map from breadcrumbs — with case-insensitive aliases

Pass-1 wrote a `[origId: NR01]` line into each shard whose source ID differed from its canonical ID. The resolver walks every shard, mapping both the canonical ID and the raw origin ID (each also lower-cased) to the canonical target. Caller-supplied overrides win:

```js
function buildReverseMap(shards, overrides = {}) {
  const map = new Map();
  for (const s of shards) {
    if (!s || !s.id) continue;
    map.set(s.id, s.id);                          // canonical resolves to itself
    map.set(s.id.toLowerCase(), s.id);            // 'task-001' → 'TASK-001'
    const origRaw = extractOrigId(s.notes);       // pull '[origId: NR01]'
    if (!origRaw) continue;
    if (!map.has(origRaw)) map.set(origRaw, s.id);
    if (!map.has(origRaw.toLowerCase())) map.set(origRaw.toLowerCase(), s.id);
  }
  for (const [raw, canonical] of Object.entries(overrides || {})) {
    map.set(raw, canonical); map.set(raw.toLowerCase(), canonical);   // explicit knowledge wins
  }
  return map;
}
```

### 2. Resolve one token through four ordered strategies

Each raw reference is tried exact → case-insensitive → (already-canonical) → **prefix-completion** (`A05` → try `TASK-A05`). First hit wins; `null` means unresolvable:

```js
function resolveOne(raw, reverseMap) {
  const trimmed = String(raw || '').trim();
  if (!trimmed) return null;
  if (reverseMap.has(trimmed)) return reverseMap.get(trimmed);              // 1. exact
  const lower = trimmed.toLowerCase();
  if (reverseMap.has(lower)) return reverseMap.get(lower);                  // 2. case-insensitive
  if (!/^TASK-/i.test(trimmed)) {                                          // 4. prefix-completion
    const prefixed = `TASK-${trimmed.toUpperCase()}`;
    if (reverseMap.has(prefixed)) return reverseMap.get(prefixed);
    if (reverseMap.has(prefixed.toLowerCase())) return reverseMap.get(prefixed.toLowerCase());
  }
  return null;
}
```

### 3. Rewrite each shard's deps — drop, annotate, dedupe, classify

For every dependency the resolver does the right thing per outcome: unresolved → drop + annotate + warn; self-reference → drop silently (it's a parser bug, not a forward-ref); resolved → keep, deduping post-resolution aliases that collapse to the same target:

```js
for (const raw of deps) {
  const rawTrim = String(raw).trim();
  const target = resolveOne(rawTrim, reverseMap);

  if (target == null) {                                  // unresolvable
    warnings.push({ shardId: shard.id, depRaw: rawTrim, reason: 'unresolved' });
    notes = appendUnresolvedAnnotation(notes, rawTrim);  // idempotent — see §4
    depsChanged = true; changes.push(`drop unresolved ${rawTrim}`);
    continue;
  }
  if (target === shard.id) {                             // self-reference
    warnings.push({ shardId: shard.id, depRaw: rawTrim, reason: 'self-reference' });
    depsChanged = true; changes.push(`drop self-ref ${rawTrim}`);
    continue;
  }
  if (seen.has(target)) { depsChanged = true; continue; }  // 'NR01' and 'TASK-NR01' → one TASK-005
  seen.add(target); resolved.push(target);
  if (target !== rawTrim) changes.push(`${rawTrim} → ${target}`);
}
```

### 4. Idempotent annotation + patch-only-on-change

The unresolved annotation is appended only if it isn't already there, so re-runs don't accumulate noise:

```js
function appendUnresolvedAnnotation(notes, rawId) {
  if (extractUnresolvedAnnotations(notes).has(rawId)) return notes || '';   // already present → no-op
  const annotation = `[unresolved-dep: ${rawId}]`;
  return notes ? joinNotes([notes, annotation]) : annotation;
}
```

And the function emits a patch **only when the resolved array genuinely differs** — a position-sensitive compare guards against emitting no-op writes:

```js
const depsActuallyChanged = !arraysEqual(deps, resolved);
if (!depsActuallyChanged && !notesChanged) continue;     // nothing to write for this shard
const patch = { id: shard.id, _changes: changes };
if (depsActuallyChanged) patch.depends_on = resolved;
if (notesChanged)        patch.notes = notes;
patches.push(patch);
```

A clean migration therefore returns `{ patches: [], warnings: [] }`, and the caller's compare-then-write step makes the whole pass byte-idempotent.

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| Human cross-refs become real links | reverse-map from `[origId:]` breadcrumbs |
| Forgiving of messy IDs | exact → case-insensitive → prefix-completion |
| Broken links stay visible | `[unresolved-dep:]` annotation + warning |
| Re-runnable without corruption | idempotent annotate + patch-only-on-change |
| Alias duplicates collapse | post-resolution `seen` dedupe |
| Parser bugs don't poison graph | self-references dropped silently |

---

## Where it lives

- `lib/migration-resolver.mjs` → `resolveDependencies`, `buildReverseMap`, `resolveOne`, `appendUnresolvedAnnotation`, and the `_internals` test export.
- `lib/parsers/_normalize.mjs` → `joinNotes` (notes composition).
- Driven by `scripts/migrate.mjs` (pass 2), under the same `.tasks/.migrate.lock` that guards the whole migration ([GT-05](./GT-05-heartbeat-lock-stale-recovery.md)).
