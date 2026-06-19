# GT-05 · Heartbeat Lock with Stale Recovery

> **Rank 5 of 6 (tie)** — Gen-Tasklist (GT) sample pack · [← Cover](./GT-00-COVER.md)
> **Source:** `lib/lock.mjs` (208 LOC)

---

## What it is

Every state-mutating operation — `rebuild`, `migrate`, `archive`, `add` — takes a lock so two concurrent runs can't corrupt `.tasks/`. But a naive lock file has two failure modes: a process that crashes while holding it wedges the project forever, and a slow-but-alive holder gets mistaken for dead and stolen from mid-write. This module solves both.

Acquisition is atomic (`wx`). A lock older than a staleness threshold is **reclaimed TOCTOU-safely**. While an operation runs, an `unref`'d **heartbeat** bumps the lock's mtime so a legitimate slow holder is never declared stale. The public `withLock` wrapper offers two policies — *fail-fast* (tell me now if someone else is running) and *bounded-wait* (queue up behind them) — and always releases in `finally`.

---

## Business impact

- **Concurrent runs can't corrupt state.** Parallel `tasklist-add` invocations serialize cleanly; `rebuild`/`migrate`/`archive` refuse to overlap.
- **Crashes self-heal.** A lock left behind by a dead process is automatically reclaimed once it ages past the stale threshold — no manual `rm .lock` ritual.
- **Long operations aren't falsely stolen.** The heartbeat keeps a live holder's lock "fresh," so a slow migration isn't interrupted by a competitor that wrongly thinks it died.
- **The caller picks the right policy.** Fast user-facing ops fail fast with a clear message; serializable ops wait their turn up to a bounded timeout — both from one API.

---

## How it works

### 1. Atomic acquire, with a bounded stale-reclaim loop

Acquisition is a single `writeFileSync(..., { flag: 'wx' })` — atomic create-or-fail. On `EEXIST`, the lock's age decides: fresh → throw `LockHeldError`; stale → best-effort unlink and re-`wx`. The whole thing is a **bounded loop** (not recursion), so a pathological race can't live-lock:

```js
for (let attempt = 0; attempt < 8; attempt++) {
  try {
    writeFileSync(lockPath, contents, { flag: 'wx' });            // atomic claim
    return { path: lockPath, intervalId: startHeartbeat(lockPath, staleMs, opts.heartbeat) };
  } catch (e) { if (e.code !== 'EEXIST') throw e; }

  let stat;
  try { stat = statSync(lockPath); }
  catch (e) { if (e.code === 'ENOENT') continue; throw e; }       // vanished between EEXIST and stat → retry

  const ageMs = Date.now() - stat.mtimeMs;
  if (ageMs < staleMs) throw new LockHeldError(lockPath, ageMs);  // fresh → held
  if (opts.onStale) opts.onStale(ageMs);

  try { unlinkSync(lockPath); }                                   // stale → reclaim …
  catch (e) { if (e.code !== 'ENOENT') throw e; }
  try {
    writeFileSync(lockPath, contents, { flag: 'wx' });            // … TOCTOU-safe: wx still wins-or-fails
    return { path: lockPath, intervalId: startHeartbeat(lockPath, staleMs, opts.heartbeat) };
  } catch (e) { if (e.code !== 'EEXIST') throw e; /* lost race → loop re-evaluates */ }
}
```

The reclaim is the subtle part: even after deciding a lock is stale, the re-acquire goes back through `wx`. If a competitor beat us to it, we get `EEXIST` again and loop — now seeing *their* fresh lock and correctly throwing `LockHeldError`. No window where two processes both believe they hold it.

### 2. The heartbeat — don't let a live holder look dead

A slow operation refreshes its own lock's mtime every `staleMs/4`. The interval is `unref`'d so it can never keep the process alive, and it swallows errors (if the lock vanished, release handles it):

```js
function startHeartbeat(lockPath, staleMs, disabled) {
  if (disabled === true) return null;
  const everyMs = Math.max(250, Math.floor(staleMs / 4));
  const t = setInterval(() => {
    try { const now = new Date(); utimesSync(lockPath, now, now); }
    catch { /* lock vanished/unwritable — release handles it */ }
  }, everyMs);
  if (typeof t.unref === 'function') t.unref();      // never blocks process exit
  return t;
}
```

The module is honest about the one caveat in its own doc comment: a purely *synchronous* `fn` that runs longer than `staleMs` won't let the interval fire — so long sync ops are told to raise `staleMs` instead.

### 3. Typed errors carry the facts

Failures aren't bare strings — they're classes with stable `code`s and structured fields, so callers map them to exit codes without string-matching:

```js
export class LockHeldError extends Error {
  constructor(path, ageMs) { super(`Lock held: ${path} (age ${Math.round(ageMs/1000)}s)`);
    this.code = 'LOCK_HELD'; this.path = path; this.ageMs = ageMs; }
}
export class LockWaitTimeoutError extends Error { /* code: 'LOCK_WAIT_TIMEOUT', waitedMs */ }
```

### 4. `withLock` — one wrapper, two policies, guaranteed release

Fail-fast is the default; `wait: true` polls until acquired or the deadline passes. Either way the lock is released in `finally`, and the heartbeat interval is cleared via the returned handle:

```js
export async function withLock(lockPath, fn, opts = {}) {
  let handle;
  if (opts.wait) {
    const deadline = Date.now() + (opts.timeoutMs ?? DEFAULT_WAIT_TIMEOUT_MS);
    while (true) {
      try { handle = acquireLock(lockPath, opts); break; }
      catch (e) {
        if (!(e instanceof LockHeldError)) throw e;            // only retry on "held"
        if (Date.now() >= deadline) throw new LockWaitTimeoutError(lockPath, opts.timeoutMs);
        await sleep(opts.pollMs ?? DEFAULT_WAIT_POLL_MS);
      }
    }
  } else {
    handle = acquireLock(lockPath, opts);                      // fail-fast
  }
  try { return await fn(); }
  finally { releaseLock(handle); }                             // always releases + clears heartbeat
}
```

`releaseLock` is never-throws and accepts either the handle or a legacy raw path, clearing the heartbeat interval before unlinking.

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| No corruption from concurrent runs | atomic `wx` acquisition |
| Crash recovery without manual cleanup | age-based stale reclaim |
| No false steals of live locks | `unref`'d mtime heartbeat |
| No race during reclaim | re-acquire through `wx`; bounded loop |
| Caller-chosen policy | `withLock` fail-fast vs `wait` + timeout |
| Clean exit-code mapping | typed `LockHeldError` / `LockWaitTimeoutError` |

---

## Where it lives

- `lib/lock.mjs` → `acquireLock`, `releaseLock`, `withLock`, `startHeartbeat`, `LockHeldError`, `LockWaitTimeoutError`; `TASKLIST_LOCK_STALE_MS` env override.
- Used by `scripts/rebuild.mjs`, `scripts/migrate.mjs`, `scripts/archive.mjs`, and `scripts/add.mjs` against `.tasks/.{rebuild,migrate,archive,add}.lock`.
