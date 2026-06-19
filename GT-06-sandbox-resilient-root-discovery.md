# GT-06 · Sandbox-Resilient Root Discovery

> **Rank 5 of 6 (tie)** — Gen-Tasklist (GT) sample pack · [← Cover](./GT-00-COVER.md)
> **Source:** `lib/find-tasks-root.mjs` (177 LOC)

---

## What it is

Every CLI entry point (`tasklist-add`, `tasklist-rebuild`, …) needs to find the project — the directory containing `.tasks/`. The naive approach, "use `process.cwd()`," fails in a very specific and very real way: when an **AI agent spawns the CLI inside a sandboxed execution environment** (e.g. a `ctx_execute`-style runner), the subprocess `cwd` is an unrelated temp directory. The tool then bails with *"No `.tasks/` directory at `<sandbox-temp-dir>`"* even though the project is plainly elsewhere.

This module fixes that with a precedence chain modeled on how `git` finds `.git/`: an explicit `--cwd` flag wins, then a `TASKLIST_PROJECT_ROOT` env var, then an **upward walk** for `.tasks/`, then a fall-back to the original cwd. Overrides are validated *strictly* — a wrong override fails loudly rather than silently walking up to some unrelated parent.

---

## Business impact

- **The CLI works when agents drive it.** The single most common real-world invocation — an agent calling the binary from a sandbox temp dir — now resolves to the actual project instead of erroring out.
- **Familiar mental model.** "Finds the project like git finds the repo root" is instantly understood by any developer; no bespoke configuration to learn.
- **Typos fail loudly, not dangerously.** An explicit `--cwd`/env path that's wrong throws a precise error (with a remediation hint) instead of silently writing tasks into the wrong project — the worst possible outcome.
- **Library purity preserved.** The resolver never exits the process or prints; it returns data (including a `walkedFrom` diagnostic) and throws typed errors, so the CLI layer controls all user-facing behavior.

---

## How it works

### 1. The upward walk — git-style, depth-capped

Resolve the start dir, then climb toward the filesystem root looking for a directory that contains `.tasks/`. The loop is defensively capped and terminates cleanly at the root:

```js
export function findTasksRoot(startDir) {
  if (typeof startDir !== 'string' || !startDir) return null;
  let current = resolve(startDir);
  for (let i = 0; i < 100; i++) {                 // cap: realistic trees are < 100 deep
    if (hasTasksDir(current)) return current;
    const parent = dirname(current);
    if (parent === current) return null;          // hit filesystem root
    current = parent;
  }
  return null;
}

function hasTasksDir(dir) {
  const candidate = resolve(dir, '.tasks');
  try { return existsSync(candidate) && statSync(candidate).isDirectory(); }
  catch { return false; }
}
```

### 2. The precedence chain — explicit beats implicit

`resolveProjectCwd` encodes the policy. Crucially, an override (flag or env) is **validated and returned directly** — it is *never* walked past — so a supplied path that's wrong surfaces an error instead of resolving to an unrelated ancestor:

```js
export function resolveProjectCwd(cwd, opts = {}) {
  const flagPath = opts.cwdOverride || null;
  const envPath  = process.env[ENV_VAR] || null;

  if (flagPath) return { cwd: validateOverride(flagPath, `--cwd flag`), walkedFrom: null };
  if (envPath)  return { cwd: validateOverride(envPath, `${ENV_VAR} env var`), walkedFrom: null };

  const resolvedCwd = resolve(cwd);
  const walked = findTasksRoot(cwd);
  if (walked && walked !== resolvedCwd) {
    return { cwd: walked, walkedFrom: resolvedCwd };    // walk-up changed the answer → report it
  }
  return { cwd, walkedFrom: null };                     // fall back; caller's normal error path fires
}
```

The returned `walkedFrom` is a *diagnostic, not a side effect* — the CLI emits it to stderr only under `TASKLIST_DEBUG=1`, keeping the lib pure.

### 3. Strict override validation — fail loud, fail useful

A bad override doesn't fall through to a walk; it throws a typed `BadCwdError` carrying a `reason` code and a remediation hint. Each failure mode (missing, not-a-dir, inaccessible, no `.tasks/`) is distinct:

```js
function validateOverride(candidatePath, sourceLabel) {
  const absolute = resolve(candidatePath);
  if (!existsSync(absolute))
    throw new BadCwdError(`Error: ${sourceLabel} points to a path that does not exist: ${absolute}`,
      { reason: 'not-exist', absolute, sourceLabel });
  // … not-a-directory → reason: 'not-dir' ; access failure → reason: 'access-failed' …
  if (!hasTasksDir(absolute))
    throw new BadCwdError(
      `Error: ${sourceLabel} points to ${absolute}, but it does not contain a .tasks/ directory.`,
      { reason: 'no-tasks-dir', absolute, sourceLabel,
        hint: `Hint: run 'npx tasklist-bootstrap' inside that directory first, or correct the path.` });
  return absolute;
}
```

### 4. Flag extraction that doesn't leak into per-command parsers

`--cwd` is a universal flag, so it's stripped from argv *before* per-command parsing — and a missing value throws `UsageError` rather than swallowing the next token:

```js
export function extractCwdFlag(argv) {
  const remaining = [];
  let cwdOverride = null;
  for (let i = 0; i < argv.length; i++) {
    if (argv[i] === '--cwd') {
      cwdOverride = argv[++i] ?? null;
      if (!cwdOverride) throw new UsageError('Error: --cwd requires a path argument.');
      continue;
    }
    remaining.push(argv[i]);
  }
  return { cwdOverride, remaining };
}
```

---

## The resolution order

```
--cwd <path>            ─► validate strictly → use (or throw BadCwdError)
   ↓ (absent)
TASKLIST_PROJECT_ROOT   ─► validate strictly → use (or throw BadCwdError)
   ↓ (absent)
walk up from cwd for .tasks/   ─► found?  use it (report walkedFrom)
   ↓ (not found)
fall back to cwd        ─► caller's normal "no .tasks/ here" error fires
```

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| Works when agents launch from a sandbox | upward walk for `.tasks/` |
| Familiar, predictable behavior | git-style root discovery |
| Typos can't write to the wrong project | strict override validation, never walked past |
| Actionable failures | typed `BadCwdError` with `reason` + hint |
| Universal flag, clean parsers | `extractCwdFlag` strips `--cwd` pre-parse |
| Pure library | returns data + `walkedFrom`; never exits/logs |

---

## Where it lives

- `lib/find-tasks-root.mjs` → `findTasksRoot` (walk), `resolveProjectCwd` (precedence chain), `validateOverride`, `extractCwdFlag`.
- `lib/cli.mjs` → the `BadCwdError` / `UsageError` typed-error classes and the shared exit-code table.
- Wired into every CLI main block (`scripts/add.mjs`, `rebuild.mjs`, `archive.mjs`, `show.mjs`, `migrate.mjs`); programmatic callers pass an explicit `cwd` instead.
