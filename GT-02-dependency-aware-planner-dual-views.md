# GT-02 · Dependency-Aware Planner + Dual Materialized Views

> **Rank 2 of 6** — Gen-Tasklist (GT) sample pack · [← Cover](./GT-00-COVER.md)
> **Source:** `lib/index-builder.mjs` (243 LOC) · written by `scripts/rebuild.mjs`

---

## What it is

The data model that turns a pile of per-task JSON shards into something an agent can act on. `build(shards)` is a pure function that folds the shards into a single `INDEX.json` containing not just counts, but **decisions**: which task is current, which is next, which are blocked and by what, and how accurate the project's effort estimates have been. A companion `buildCompactIndex` then distills that into a fixed ~600 B view that stays cheap to read no matter how many tasks exist. `rebuild.mjs` writes both — plus a human-readable `TASKS.md` — atomically.

The headline logic is the **next-task selector**: a deterministic answer to "what should I work on?" that respects dependencies and priority.

---

## Business impact

- **"What's next?" is computed, not guessed.** The planner picks the highest-priority *ready* task whose dependencies are all `done` — the single most valuable question an agent asks at the start of a turn.
- **No null-pointer dead-ends.** If nothing is groomed-`ready`, it falls back to `backlog` so a freshly bootstrapped project still surfaces a candidate instead of `null`.
- **Token budget that doesn't blow up.** Past ~50 tasks the full `INDEX.json` overflows an agent's context budget; the ~600 B compact companion carries the pointers and counts agents actually need, so reads stay cheap *forever*.
- **Estimates get a feedback loop.** Every rebuild reports `estimate_accuracy` (planned ÷ actual hours), turning effort guesses into a measurable, improvable signal.

---

## How it works

### 1. The next-task selector — dependency- and priority-aware

This is the core. Only `ready`/`backlog` tasks whose dependencies are all in the `done` set are eligible; they're ranked `ready` over `backlog`, then by priority, then by ID — a total order, so the choice is deterministic:

```js
const doneIds = new Set(shards.filter((s) => s.status === 'done').map((s) => s.id));
const readyOrBacklog = shards
  .filter((s) => s.status === 'ready' || s.status === 'backlog')
  .filter((s) => (s.depends_on || []).every((d) => doneIds.has(d)))   // all deps satisfied
  .sort((a, b) => {
    const sa = a.status === 'ready' ? 1 : 0;                           // ready beats backlog
    const sb = b.status === 'ready' ? 1 : 0;
    if (sa !== sb) return sb - sa;
    const pa = PRIORITY_RANK[a.priority || 'medium'];                  // urgent>high>medium>low
    const pb = PRIORITY_RANK[b.priority || 'medium'];
    if (pa !== pb) return pb - pa;
    return taskIdNum(a.id) - taskIdNum(b.id);                          // stable tie-break
  });
const next = readyOrBacklog[0] ? { /* id, title, status, effort, priority, depends_on */ } : null;
```

The comment in the source captures the judgment behind it: `blocked` and `review` are deliberately *excluded* (they're waiting on deps or on someone else), and the `backlog` fallback exists so "nothing ready" never means "nothing suggested."

### 2. Blocked-by is computed from the live graph

A blocked task reports *which* of its dependencies are still open — resolved against the actual shard set, not just whatever the author typed:

```js
const closedIds = new Set(shards.filter((s) => s.status === 'done' || s.status === 'cancelled').map((s) => s.id));
const blocked = shards.filter((s) => s.status === 'blocked').map((s) => {
  const deps = s.depends_on || [];
  const unresolved = deps.filter((d) => allIds.has(d) && !closedIds.has(d));
  return { id: s.id, blocked_by: unresolved.length ? unresolved : deps, title: s.title };
});
```

### 3. Effort accuracy — a real feedback loop

Hours come from explicit `hours_estimate`/`hours_actual` when present, else from a configurable effort→hours table. The ratio of estimated-to-actual on closed work becomes a project-health metric:

```js
const closedEstimate = sumHours(closed, effortHours, 'estimate');
const closedActual   = sumHours(closed, effortHours, 'actual');
const accuracy = closedActual > 0 ? round2(closedEstimate / closedActual) : null;
// → index.effort_summary = { open_hours, closed_estimate_hours, closed_actual_hours, estimate_accuracy }
```

### 4. The compact companion — O(1) size, deterministic bytes

`buildCompactIndex` drops the unbounded `open_tasks` array and keeps only pointers, counts, and the top-5 blocked items — plus a `truncated` field so the reader knows what was elided. It's pure and `Date.now()`-free, so the same input yields byte-identical JSON:

```js
export function buildCompactIndex(fullIndex) {
  return {
    schema_version: 1,
    generator: fullIndex.generator,
    updated: fullIndex.updated,
    next_task_id: fullIndex.next_task_id,
    counts: fullIndex.counts,
    previous_task: pointer(fullIndex.previous_task),   // {id,title,status} | null
    current_task:  pointer(fullIndex.current_task),
    next_task:     pointer(fullIndex.next_task),
    blocked_top: (fullIndex.blocked_tasks || []).slice(0, 5).map((b) => ({ id: b.id, blocked_by: b.blocked_by || [] })),
    truncated: { open_tasks: (fullIndex.open_tasks || []).length, blocked_tasks: (fullIndex.blocked_tasks || []).length },
  };
}
```

### 5. One rebuild, three views, all atomic

`rebuild.mjs` validates every shard, builds the index, and writes the full JSON, the compact JSON, and the rendered `TASKS.md` — each through an atomic writer (see [GT-05](./GT-05-heartbeat-lock-stale-recovery.md) for the lock that wraps it):

```js
const compact = buildCompactIndex(idx);
atomicWriteJsonSync(resolve(tasksDir, 'INDEX.compact.json'), compact);
if (!opts.noTasksMd) {
  const md = renderTasksMd(result.shards, { projectName, config, /* … */ });
  atomicWriteFileSync(resolve(tasksDir, 'TASKS.md'), md);
}
```

---

## The three views

```
.tasks/*.json (N shards)
        │  build()            ── full decision record (current/next/blocked/effort)
        ├─► INDEX.json
        │  buildCompactIndex()── ~600 B, O(1) size, agent's cheap read
        ├─► INDEX.compact.json
        │  renderTasksMd()    ── human-readable board
        └─► TASKS.md
```

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| Deterministic "what's next" | deps-satisfied filter + total-order sort |
| Never a null dead-end | `ready` → `backlog` fallback |
| Constant-cost agent reads | `buildCompactIndex` drops unbounded arrays |
| Honest about elision | `truncated: { open_tasks, blocked_tasks }` |
| Estimates become measurable | `estimate_accuracy = estimate / actual` |
| Reproducible artifacts | pure builders; atomic writes |

---

## Where it lives

- `lib/index-builder.mjs` → `build` (counts, `next_task_id`, current/previous/next selection, blocked-by, effort summary) and `buildCompactIndex`.
- `lib/shard-loader.mjs` → `taskIdNum` / `formatTaskId` ID helpers.
- `scripts/rebuild.mjs` → validate-all-or-abort, then atomic writes of `INDEX.json`, `INDEX.compact.json`, `TASKS.md`.
