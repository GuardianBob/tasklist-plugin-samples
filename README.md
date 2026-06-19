# Gen-Tasklist (GT) — Engineering Sample Pack

**Project:** *@GuardianBob/gen-tasklist — Sharded task-list management for AI coding agents*
**Type:** Installable Node.js plugin (CLI + agent skill) — per-task JSON shards with materialized `INDEX.json` / `INDEX.compact.json` / `TASKS.md` views, plus a multi-format importer
**Stack:** Pure Node.js (ESM, Node ≥ 18) · `.mjs` only · 2 runtime deps (`ajv`, `ajv-formats`) · ~40 source modules incl. a 7-parser import subsystem · 8 CLI binaries · Vitest suite (Windows + Linux CI)
**Audience:** Technical reviewers

---

## What the tool does (one paragraph)

A project's task list usually lives as one hand-maintained markdown file that drifts, bloats, and means something different to every agent that reads it. Gen-Tasklist replaces that with a **sharded** model: each task is a schema-validated JSON shard under `.tasks/`, and `tasklist-rebuild` folds the shards into three materialized views — a full `INDEX.json`, a fixed-size `INDEX.compact.json` (~600 B no matter how many tasks), and a human-readable `TASKS.md`. A dependency-aware planner computes *what to do next* (the highest-priority ready task whose dependencies are all done), what's *blocked* and by what, and how accurate past effort estimates were. The headline capability is the **importer**: point `tasklist-migrate` at almost any existing task document — GitHub-flavored tables, `### TASK-001 — …` heading lists, sprint checklists, CSV, todo.txt — and a content-only detector classifies the format, the right parser extracts records, an optional hybrid-merge reconciles ambiguous documents parsed two ways, and a cross-parser resolver rewrites human dependency references into canonical IDs. Every mutation is atomic and lock-guarded; every CLI entry point survives being launched from a sandbox temp directory.

---

## The ranked five (plus a tie)

Each feature below links to its own deep-dive with trimmed, real code excerpts and explanation. Ranking blends **business impact** (what it saves / de-risks) with **technical sophistication** (how non-trivial the implementation is).

| Rank | Feature | Why it matters | Deep-dive |
|------|---------|----------------|-----------|
| **1** | **Content-based format auto-detection** | The import on-ramp: classifies a task document from its *content alone* via narrow per-family probes, a saturation-normalized 0–1 score, and an ambiguity-delta that flags "too close to call." Lets one importer ingest tables, heading-lists, and checklists without the user declaring a format. | [GT-01](./GT-01-content-format-auto-detection.md) |
| **2** | **Dependency-aware planner + dual materialized views** | Answers "what should I work on next?" deterministically — highest-priority *ready* task whose deps are all `done` — and computes blocked-by sets and estimate-accuracy. Emits both a full `INDEX.json` and a ~600 B compact companion that keeps an agent's read cheap at any task count. | [GT-02](./GT-02-dependency-aware-planner-dual-views.md) |
| **3** | **Two-parser hybrid merge with conflict reporting** | When a document is genuinely ambiguous, it's parsed *both* ways and the records are reconciled by a precedence ladder: union the list-fields, last-write-win the scalars, and **surface enum disagreements as structured conflicts** instead of silently picking one. Recovers data a single parser would drop. | [GT-03](./GT-03-two-parser-hybrid-merge.md) |
| **4** | **Cross-parser dependency resolver** | Human task lists say "depends on NR01"; shards need `TASK-005`. A two-pass resolver builds a reverse-map from `[origId: …]` breadcrumbs, resolves each reference through four fallback strategies, drops the unresolvable with an *idempotent* annotation, and emits a patch **only when something actually changed**. | [GT-04](./GT-04-cross-parser-dependency-resolver.md) |
| **5** | **Heartbeat lock with stale recovery** | Concurrency done carefully: atomic `wx` acquisition, a TOCTOU-safe reclaim of *stale* locks, an `unref`'d heartbeat so a slow-but-alive holder is never mistaken for dead, typed errors, and a `withLock` that offers both fail-fast and bounded-wait modes. | [GT-05](./GT-05-heartbeat-lock-stale-recovery.md) |
| **5 (tie)** | **Sandbox-resilient root discovery** | Fixes a real production failure: agents spawn the CLI inside a sandbox temp dir with the wrong `cwd`, so the tool can't find the project. A git-style upward walk for `.tasks/`, with strict, fail-loud `--cwd`/env overrides that are never silently walked past. | [GT-06](./GT-06-sandbox-resilient-root-discovery.md) |

> **On the tie:** GT-05 and GT-06 are co-ranked at #5 — both are the *infrastructure-reliability layer* that never touches task content but decides whether the tool works at all in the real world. One makes concurrent runs safe (locking); the other makes agent-launched runs find their project (discovery). They are best read as a pair.

---

## How to read this pack

- Every deep-dive follows the same shape: **what it is → business impact → how it works (trimmed real code) → benefits → where it lives**.
- Code excerpts are **real and unmodified except for elision** (`// …`) to keep each sample focused. Source file + line references are given so a reviewer can open the original.
- Cross-cutting design discipline visible throughout: a strict *pure-lib boundary* (modules in `lib/` never `process.exit`, never log, never do I/O — they take data and return data or throw typed errors), *validate-all-or-abort* before any view is written, *idempotency by compare-then-write*, *typed error classes* with stable `code`s, and *injectable seams* (`now`, `cwd`, precedence) for deterministic tests.

| File | Feature |
|------|---------|
| [GT-01](./GT-01-content-format-auto-detection.md) | Content-based format auto-detection |
| [GT-02](./GT-02-dependency-aware-planner-dual-views.md) | Dependency-aware planner + dual materialized views |
| [GT-03](./GT-03-two-parser-hybrid-merge.md) | Two-parser hybrid merge with conflict reporting |
| [GT-04](./GT-04-cross-parser-dependency-resolver.md) | Cross-parser dependency resolver |
| [GT-05](./GT-05-heartbeat-lock-stale-recovery.md) | Heartbeat lock with stale recovery |
| [GT-06](./GT-06-sandbox-resilient-root-discovery.md) | Sandbox-resilient root discovery |
