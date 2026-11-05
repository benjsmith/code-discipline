# Code quality study: pi agent harness, pi durable, and what okstratr can take from them

Written 4 November 2026. This covers research and planning only. No okstratr code was changed. All measurements come from read-only clones:

- /workspace/refs/pi: earendil-works/pi `main` at 4bb837c.
- /workspace/refs/pi-v1.0.0: tag v1.0.0.
- /workspace/okstratr-study: a clone of okstratr-orch at 455cdc2.

PR #37 is not merged in that snapshot.

Line counts are from cloc 2.02, cross-checked with tokei 12.1. "Code" means non-blank, non-comment lines. Python docstrings count as comments.

## 1. What the two projects are

Both live in one MIT-licensed TypeScript monorepo by Mario Zechner. It used to be github.com/badlogic/pi-mono, which now redirects to github.com/earendil-works/pi.

- **"pi agent harness"** most precisely means `packages/agent` (`@earendil-works/pi-agent-core`). That package is the agent loop: model turn, tool calls, steering and follow-up queues, and events. The name is also used loosely for `packages/coding-agent`, the full `pi` CLI built on top of it. That CLI is a product, not a model of small code: it has 62k code lines.
- **"pi durable"** is `packages/durable` (`@earendil-works/pi-durable`, v1.5.0, still marked "Experimental"). It is a durable session and task runtime: atomic commits, crash recovery, replay, structured concurrency over tasks, and pluggable storage.

### Verified sizes

| Package | Version | Source code | Comments | Test code | Test : code |
|---|---|---|---|---|---|
| agent (loop core) | 1.5.0 | 1,782 (6 files) | 539 | 3,706 | 2.1 |
| agent | 1.0.0 | 1,761 | 520 | 3,553 | 2.0 |
| durable | 1.5.0 | 27,181 (100 files) | 4,675 | 52,398 (160 files, ~1,450 cases) | 1.9 |
| durable | 1.0.0 | 14,900 (60 files) | 1,512 | 25,006 | 1.7 |
| durable 1.0.0 without `storage/` and `testing/` | 1.0.0 | 10,175 | 1,439 | – | – |
| ai (provider layer) | 1.5.0 | 23,351 | – | 42,567 | 1.8 |
| coding-agent (the CLI) | 1.5.0 | 62,296 | – | 63,396 | 1.0 |

**Where the "10k lines" figure comes from.** It is the v1.0 core of durable, with the storage backends and test helpers left out (10.2k). The launch posts said about 15k without tests, about 3k of which was storage. That matches the 14.9k measured here.

**Durable has since grown.** About a month later, v1.5.0 is 27.2k code lines. The extra code is in the harness (scheduler, generation, codemode), more storage backends (IndexedDB, Durable Objects), and tool search.

So "10k lines" is true for the core as first released, not for the current package.

**Durable 1.5.0 by directory (code lines):**

| Directory | Code lines |
|---|---|
| harness | 8,490 |
| storage | 5,340 |
| session | 3,573 |
| testing | 3,189 |
| env | 1,926 |
| top-level types and errors | 1,674 |
| codemode | 1,349 |
| tools | 1,254 |
| images | 306 |

**Largest durable files (code lines):**

| File | Code lines |
|---|---|
| harness/scheduler.ts | 2,409 |
| testing/storage-conformance.ts | 1,995 |
| session/session.ts | 1,594 |
| storage/indexeddb.ts | 1,182 |
| env/node.ts | 1,135 |
| session/transaction.ts | 1,059 |
| harness/generation.ts | 961 |
| harness/tool.ts | 910 |

## 2. Code style

The house rules are in the repo's `AGENTS.md`. The code mostly follows them, and they are worth adopting almost word for word:

- **One concept per file.** Files of up to about 1,000 lines are fine; split by concept, not by size.
- **Short functions.** About 40 lines needs a reason. No boolean flag parameters. Never write the same lines twice. The context argument goes last.
- **Tagged unions for every state and every result.** Casts are allowed only with a short "why". Runtime validation happens only at named trust boundaries, with no defensive checks against your own modules.
- **Comments explain why, never what.** Every export gets a one-line doc.
- **Export only what is needed.** No dev or test modes in production code. No speculative work on hot paths. Caches are WeakMaps.
- **Dependencies are pinned exactly.** Formatting is Biome with tabs and 120 columns. Only erasable TypeScript, and `any` only when unavoidable.
- **Tests:** one test file per source file, and examples that actually run.

How this looks in practice:

- **Naming:** plain domain nouns (`Session`, `Transaction`, `ToolTask`, `Scheduler`, `TaskOutcome`) and verb functions. No `utils.ts` dumping grounds.
- **State is data:** `TaskState` is a tagged union with the cases `pending`, `running`, `waiting` (with a `failFast`/`allSettled` join), `sleeping`, `completing` and `terminal`. `TaskOutcome` is `completed | failed | aborted | orphaned | faulted`. Code switches on the tag, so an impossible state cannot be represented.
- **Errors are typed.** `errors.ts` defines a small closed set: `ReadAfterWrite`, `StorageRequestError`, `SessionFailed`, `ReadOnlySession`, `ConversationBusy`, `ConversationIdle`. The process environment returns `Result<T, ExecutionError>` rather than throwing. A storage error is defined as fatal to the session: you reopen rather than limp on.
- **Side effects are isolated.** Everything that touches the outside world (filesystem, shell, network, clock) sits behind the `env/` interface, with `node.ts` as one implementation. The scheduler and session never call `fs` or `child_process` directly.
- **Few dependencies.**
  - The agent depends only on `pi-ai` and `pi-schema`.
  - Durable adds `chord` (the document CRDT), `pi-codemode`, `pi-telemetry`, `photon` (images) and `diff`.
  - The provider SDKs (Anthropic, OpenAI, Google, Bedrock) are kept in `pi-ai`, not the core.

## 3. Techniques worth copying

1. **The commit rule.** From `docs/spec.md` §1: "A Session atomically commits immutable entries, full task records, and Chord-tracked documents. Only committed state is observable." The invariants that follow from it are short:
   - commits are atomic;
   - nothing is published before it is durable;
   - external effects never run inside a transaction;
   - entries and ids are immutable;
   - all mutations go through one line, with group commit.

   Most of the robustness comes from this one rule.

2. **The effect sandwich.** This is spec §5.2, implemented in `harness/tool.ts` lines 85–248. It works in three steps:
   - First commit the intent. The checkpoint is `{phase: "execute", arguments, replay: "safe" | "unsafe"}`.
   - Then run the external effect.
   - Then commit the outcome.

   On recovery, a task found in `execute` is re-run only if both the stored and the current policy say `safe`. Otherwise it ends with a clear "interrupted, may have partially run" result. Durable never guesses about side effects.

3. **Restart with a budget.** `Scheduler.open()` (scheduler.ts around lines 434–475) turns any task that was `running` at crash time back to `pending` with `restarts + 1`. When `restarts` passes `restartLimit`, the task is `faulted` with reason `restart_limit` (around line 1940). Crash loops end in a definite outcome rather than spinning forever.

4. **Structured concurrency.** Every task has an owner. An abort sets `abortRequested` and cascades down the owner tree. Joins are explicit (`failFast` or `allSettled`). Memos are first-writer-wins, and the terminal task record is the durable receipt that a piece of work happened.

5. **A boring, verifiable journal.** The JSONL backend works like this:
   - Each commit appends any sidecar files first, then one marker line to `main.jsonl`.
   - Recovery drops a torn final line and applies only records whose marker is present.
   - An append failure that leaves the file in an uncertain state "poisons" the backend so nothing more is written.
   - Compaction writes a temp file and renames it.

   fsync is optional and off by default. The guarantee is therefore crash-consistency for a process crash, not for a power loss. The docs state this honestly.

6. **Process supervision.** Children are spawned `detached: true`, so each gets its own process group. Every kill path goes through `killProcessTree(pid)`, which uses `process.kill(-pid, "SIGKILL")` on Unix and `taskkill /T` on Windows. A shell command cannot leave grandchildren behind. The bash tool has no default timeout, only an optional one with a maximum. Liveness is the caller's decision, not a fixed constant.

7. **A loop that stays honest about truncation.** In `agent-loop.ts`, if the model stopped because it hit the output limit (`stopReason === "length"`), every tool call in that message is failed rather than run, because its arguments may be cut off. Tool-set changes are recorded as add/remove deltas (`declareToolChanges`), so replaying the transcript rebuilds exactly the tools the model saw.

8. **Testing as a product feature.**
   - One shared storage-conformance suite (about 2k lines) runs against every backend. The env conformance suite does the same for environments.
   - The full test script runs a second time with `PI_DURABLE_DOCUMENT_RETENTION_MS=0` to shake out retention bugs. There is a workerd (Cloudflare) run as well.
   - `pi-ai` ships a faux provider, so no test needs real model credentials.
   - There are benchmarks for scheduler fan-out, memory, storage and tool output.

## 4. Why it is robust and comparatively small

**Robust:** there is one place where state changes, every state is a closed union, external effects are bracketed by commits, every crash path ends in a named outcome, and the same conformance tests hold every backend to one contract.

**Small:** there are no defensive layers inside the trusted core, no option or flag explosion, no dev modes, and policy (when to retry, how long to wait) is left to the caller.

## 5. Honest critiques

- **Growth.** Durable went from 14.9k to 27.2k code lines in about a month. The "small" claim no longer holds for the current package.
- **The scheduler breaks its own rule.** `harness/scheduler.ts` is 2,409 code lines against a stated ~1,000-line guideline. `session/session.ts` is 1,594. These are the files where bugs would hide.
- **The spec is very large.** `docs/spec.md` is 6,533 lines. It is precise, but it is a second codebase to keep in sync, and hard to read in one sitting.
- **Duplication despite "never write the same lines twice":**
  - `killProcessTree` exists in three packages: `coding-agent/src/utils/shell.ts`, `durable/src/env/node.ts` and `mcp/src/transports/stdio.ts`.
  - `MAX_TIMEOUT_SECONDS` is defined in four places.
  - In `agent-loop.ts`, `agentLoop` and `agentLoopContinue` repeat the same validation and thinking-level mapping, and the end-of-stream finalize block appears twice.
- **Casts.** There are 29 `as unknown as` casts in durable/src. Most carry a "why" comment, but the count is high for a codebase that leans on its type system.
- **A weak durability default.** JSONL fsync is off by default. That is fine for process crashes but surprising for something called "durable".
- **Migration shims are piling up.** For example, ToolTask record version 3 needs a `migrate` function. That is normal for a stored format, but it is a cost of iterating quickly on a persistent schema.
- **Coupling.** Documents depend on Chord, a CRDT, which is heavyweight if you only need a log. `pi-ai` pulls in four vendor SDKs plus proxy agents.

## 6. okstratr today

okstratr 0.2.1 is Python 3.11+ with zero runtime dependencies (pytest is the only dev dependency). These are the numbers before PR #37.

### Size

| Part | Lines |
|---|---|
| Python source (54 files) | 18,469 code, 1,630 comments/docstrings, 2,790 blank |
| Observer UI | JS 2,224, CSS 625, HTML 199 |
| Root QML (5 files) | 1,941, plus Model.js |
| Tests (54 files) | 7,135 code |

- The test : code ratio is 0.39, against 1.9 for durable.
- 456 tests pass in about 20 seconds.
- Line coverage is 80% overall. It is weakest in:

  | Module | Coverage |
  |---|---|
  | lifecycle | 51% |
  | slash_actions | 55% |
  | cli | 64% |
  | bb_settings | 65% |
  | conversation | 67% |
  | okbay | 67% |
  | herdr | 68% |
  | server, status, schedule | 69% |

### Largest modules (code lines)

| Module | Code lines |
|---|---|
| herdr | 1,445 |
| orchestration | 1,370 |
| orchestration_utility | 1,086 |
| desks | 948 |
| cli | 761 |
| okbay | 727 |
| server | 719 |
| cos | 714 |
| lifecycle | 666 |
| evidence | 598 |
| orchestration_bench | 547 |
| dag | 529 |
| kernel | 526 |
| bandit | 524 |
| harness/config | 486 |
| blackboard | 471 |

### Function size and complexity

There are 861 functions; 111 are over 40 lines and 21 are over 100 lines.

| Function | Lines | Radon complexity |
|---|---|---|
| `cli.main` | 796 | 137 |
| `server.do_POST` | 529 | 211 |
| `harness/direct.run_direct` | 249 | – |
| `status.snapshot` | 245 | 61 |
| `cos.break_down` | 192 | 66 |
| `dag.graph_view` | 181 | 47 |
| `slash.parse_slash_directives` | 180 | – |
| `server.do_GET` | 178 | 61 |

- Average complexity is B (7.5).
- Six modules score 0 on radon's maintainability index: desks, herdr, okbay, orchestration, orchestration_utility and server.

### Patterns

- **Little copy-paste, a lot of re-implementation.** Pylint finds only 4 literal duplicate blocks. The same idea, though, is written many times:
  - The temp-file-then-rename write appears in about 12 modules, with no shared helper and no fsync.
  - There are 28 separate `write_text` or append sites.
  - `json.loads` and `json.dumps` appear in 27 and 25 files.
  - There is no single store.
- **Errors are swallowed.** There are 130 `except Exception` blocks in 29 files: desks 13, status 12, lifecycle 10, direct 10, blackboard 10, herdr 9, cos 9. There are also 42 `except OSError`. Failures are mostly turned into dicts like `{"ok": False, "error": ...}` with free-form keys.
- **Loose typing.** There are 610 uses of `Any` across 45 files. Most results are untyped dicts. `run_direct`, for example, returns a 15-key dict whose `herdr_labels` and `labels` are always the same value.
- **Config is scattered.** There are 65 `os.environ` reads across 21 files.
- **Locking is rare.** `fcntl.flock` is used only in handback and live.
- **The blackboard (blackboard.py):**
  - `post()` calls `prune()`, which rewrites the whole file, on every write. Five other entry points do the same.
  - Appends are not locked across processes, so a prune rewrite running in another process can drop a concurrent append.
  - The index file is rebuilt in full and written non-atomically, with errors ignored.
  - Malformed lines are skipped silently.
  - Settings load inside `try/except Exception` and fall back to 3 days without saying so.
  - There is a module-global mutable cache.
  - The author list is hardcoded.
  - On the plus side, the "single duration knob" design is already right.
- **Process kill does not reach grandchildren.** Seats are started with `start_new_session=True`. However, `harness/procs.kill_pid` sends SIGTERM and SIGKILL with `os.kill(pid, …)` to the leader only, not `os.killpg`. The same applies in lifecycle.py. A seat CLI that spawns its own children (for example node, or MCP servers) can leave orphans. Of everything in this study, this is the most concrete bug-class finding.
- **Fixed timeouts.** `run_direct` waits with `proc.wait(timeout=timeout)`, capped by `limits.WORKER_TIMEOUT_SEC`. PR #37 replaces this with liveness-based supervision, which is the pi approach: no default deadline, the caller decides. The plan below assumes PR #37 lands.
- **Overlapping policy layers.**
  - `bandit.py` (effort bandit), `model_routing.py` (Bayesian fail prior), `model_policy.py` and `orchestration_utility.py` each make part of the "which seat, which model, how much effort" decision.
  - The recipe learner fed by past runs is in `orchestration.py` around lines 1576–1625, plus calibration in `orchestration_bench.py`. PR #37 removes the learner.
- **Several scheduling notions** sit side by side: the `dag.py` persistent DAG, `orchestration.py`'s dependency scheduler and `AdaptiveRun`, `kernel.py`/`kernel_run.py`, `live.py`, and `herdr.run_one`/`_live_run_node`.

### What okstratr already does well

- No runtime dependencies.
- A clear host-adapter split (`harness/direct`, `queue`, `argv`, `select`).
- Subscription CLIs rather than API keys.
- One retention knob.
- A fast test suite.
- Small pure helpers such as `schedule_parse` and `roles`.

## 7. Lessons for okstratr

1. **Treat every seat as an external effect inside a sandwich.**
   - Before spawning, commit a `seat.started` record: run id, node id, seat, argv hash and replay policy.
   - After exit, commit `seat.finished` with the outcome.
   - On restart, a node stuck in `started` is re-run only if its policy is `safe` (read-only research, review). Otherwise it is marked `interrupted` and left for the CoS or the user. Builds that write files are `unsafe` by default.
   - Each node gets a restart counter and a small limit that ends in `faulted`.
2. **Use one store with one commit path.**
   - An append-only JSONL journal per run, plus the blackboard journal, written through one module.
   - Appends take a lock and use a marker line; recovery drops torn lines; fsync is optional.
   - Compaction (the retention prune) is the only rewrite. It runs on a schedule or on open, never on every post.
   - The ~12 private atomic-write helpers are deleted in favour of this one.
3. **Make states and results closed types.** Use `Literal` tagged dataclasses for node state (`pending`, `running`, `waiting`, `done`, `failed`, `aborted`, `interrupted`, `faulted`) and for seat outcome. Keep one small error hierarchy. Remove `except Exception` everywhere except at named boundaries: the HTTP handler, the CLI entry, the host adapter, and the subprocess wait.
4. **Kill process groups.** `os.killpg(pgid, SIGTERM)`, then SIGKILL after a grace period, through one helper used by direct, lifecycle and herdr.
5. **Liveness instead of deadlines** (PR #37): a heartbeat from output, file mtime or host status, decided by the caller.
6. **Handle configuration and the environment once.** One `config.py` reads the environment, `bb_settings` and the host profile into a frozen dataclass at startup. Everything else takes that dataclass as an argument.
7. **Use dispatch tables instead of giant functions.** `cli.main` becomes a dict from subcommand to small function. `server.do_POST`/`do_GET` become a route table from path to handler.
8. **Hosts are adapters behind one small interface, with one conformance suite.**
   - The interface has `spawn`, `poll`, `kill` and `done` (`done` honours host-profile done semantics).
   - Herdr, Switchbay, plain CLI and queue all implement it.
   - The core never imports `herdr` or `okbay`, so okstratr runs without Herdr by construction.

## 8. Proposed layout (to walk through before building)

```
okstratr/
  types.py        tagged states, outcomes, errors, Seat, Node, Run (no logic)
  config.py       the only env/settings/host-profile reader -> frozen Config
  store.py        journal: locked append, markers, torn-line recovery, compaction,
                  atomic write helper; retention = one duration
  board.py        blackboard on top of store (post/read/clear), no prune-on-post
  plan.py         CoS breakdown -> DAG of nodes (merges cos break_down, dag, plan_from_decision)
  run.py          the one scheduler: ready set, effect sandwich, restarts, abort cascade,
                  liveness supervision (merges orchestration/AdaptiveRun, kernel_run, live)
  policy.py       seat/model/effort choice in one place (merges model_policy, model_routing,
                  orchestration_utility; bandit and learner removed)
  evidence.py     result capture and handback
  procs.py        spawn in new session, killpg, heartbeat
  hosts/
    base.py       Host protocol: spawn, poll, kill, done
    cli.py  herdr.py  switchbay.py  queue.py
  harness/        seat CLIs (claude, codex, ...) as data plus small argv builders
  surface/
    cli.py        dispatch table
    server.py     route table (:8767 unchanged)
    status.py     read-only snapshot from store
```

### Delete or merge candidates

These need confirming against the long-run results.

- **Remove:**
  - `bandit.py`;
  - the recipe learner (orchestration.py around lines 1576–1625);
  - calibration in `orchestration_bench.py`, which moves to the benchmark suite;
  - the duplicate `labels`/`herdr_labels` and similar duplicated result keys.
- **Merge:**
  - `dag.py` + `cos.break_down` + `plan_from_decision` into plan.py;
  - `orchestration` + `kernel_run` + `live` + Herdr's `run_one` scheduling logic into run.py;
  - `model_policy` + `model_routing` + `orchestration_utility` into policy.py;
  - `ops_audit` + `conversation` onto store.py, since they already share code with the blackboard.
- **Review:** `desks`, `desk_session`, `lifecycle` and `okbay` sit mostly at the edges. Keep what the hosts need, move the rest into hosts/ or surface/.

### Invariants to write down and test

1. Only committed records are visible. Status and the observer read only the store.
2. No subprocess is started without a prior `seat.started` record. Every `seat.started` eventually gets exactly one terminal record.
3. Every node ends in exactly one terminal state, and restarts are bounded.
4. Killing a seat kills its whole process group.
5. Anything older than the retention duration is gone after the next compaction. A duration of 0 means ephemeral.
6. The core imports no host module.
7. Model calls go through subscription CLIs only.

### Failure model

- **Storage error:** fatal to that run. Reopen and recover.
- **Seat failure:** a typed outcome. The CoS decides whether to retry.
- **Host unavailable:** the adapter reports it, and the run is either paused or moved to another host.
- **Anything unexpected:** caught once at the boundary, logged with its traceback, and turned into `faulted`. Never silently ignored.

## 9. Test and benchmark strategy (built after the long runs)

- **Unit tests:** one test file per module, as in pi. Pure functions (plan, policy, schedule parsing) get table-driven tests.
- **Store conformance:**
  - torn final line;
  - concurrent appends from two processes;
  - compaction racing an append;
  - retention at 0, 1 minute and 3 days.

  The whole suite runs twice, with retention at its normal value and at 0, the same way pi runs its suite twice.
- **Host conformance:** one suite run against the cli, queue, Herdr (stubbed) and Switchbay adapters, using a fake seat CLI script that can succeed, fail, hang, stream output, or fork grandchildren.
- **Crash and replay tests:** kill the runner at each point in the sandwich and check the results: a safe node re-runs, an unsafe node becomes `interrupted`, and the restart limit gives `faulted`.
- **End-to-end tests:** fake seats for CI. A separate opt-in suite uses real subscription seats on the task types already evaluated (code, research, review, writing, long tasks). It reuses the live-eval harness from PR #37 and never uses API keys.
- **Quality benchmark:** the same task set and graders on old and new okstratr. Reported per task type: score, success rate, wall time, number of seats and subscription usage. The acceptance gate is "equal or better".
- **Code performance benchmark:**
  - planning latency;
  - scheduler overhead per node;
  - blackboard post and read at 10k entries;
  - status snapshot time;
  - recovery time for a large journal;
  - peak memory.

## 10. Line budget

The target is **about 7,000–9,000 Python code lines**, down from 18,469. Comments and tests are not counted.

Rough budget per area:

| Area | Code lines |
|---|---|
| types + config | 600 |
| store + board | 800 |
| plan | 800 |
| run + procs | 1,300 |
| policy | 600 |
| evidence | 500 |
| hosts (four adapters, Herdr the largest) | 1,500 |
| harness/seat definitions | 600 |
| CLI + server + status | 1,300 |

Rationale:

- Most of today's bulk comes from duplicated persistence, swallowed-error scaffolding, dict-shaped results, three or four overlapping schedulers and policy layers, and two giant dispatch functions. These shrink without losing features.
- Pi's agent loop does its job in 1.8k lines and durable's v1.0 core in about 10k. okstratr's core job (plan, schedule, supervise, record) is narrower than durable's, while its host surface is wider.
- The QML and observer front end is outside this budget and should be measured separately.
- The guideline for files is about 600 lines, set lower than pi's ~1,000 because pi's own scheduler shows what happens when a file is allowed to grow past that.

## 11. Uncertainties

- **"Pi agent harness"** could mean the loop core (packages/agent, 1.8k lines) or the full coding-agent CLI (62k lines). This study treats the loop core, plus durable's `harness/` directory, as the reference.
- **The "10k" figure** is reconstructed from v1.0.0 measurements and blog posts. I could not confirm the exact basis the author used.
- **PR #37** is not merged in the clone used here. Its effects (liveness supervision, learner removal) are assumed, not measured.
- **The line budget** is an estimate. Herdr's adapter, desks and okbay could need more once host-profile done semantics and Switchbay fallbacks are mapped in detail. The long runs may also show policy features worth keeping, such as the bandit if it measurably helps.
- **Coverage and complexity numbers** come from the static snapshot and the offline test suite only. No live seats were run.
