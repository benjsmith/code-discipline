# Code quality study: pi agent harness and pi durable

This is an independent reading. It is not affiliated with, endorsed by, or a representation of Mario Zechner or Earendil.

Written 4 November 2026. Line counts are from cloc 2.02, cross-checked with tokei 12.1, on read-only snapshots of [earendil-works/pi](https://github.com/earendil-works/pi) (MIT License):

- [`main` at 4bb837c](https://github.com/earendil-works/pi/tree/4bb837c)
- [tag `v1.0.0`](https://github.com/earendil-works/pi/tree/v1.0.0)

"Code" means non-blank, non-comment lines. Docstrings count as comments.

## 1. What the two projects are

Both live in one MIT-licensed TypeScript monorepo by Mario Zechner. It used to be github.com/badlogic/pi-mono, which now redirects to github.com/earendil-works/pi.

- **"pi agent harness"** most precisely means `packages/agent` (`@earendil-works/pi-agent-core`). That package is the agent loop: model turn, tool calls, steering and follow-up queues, and events. The name is also used loosely for `packages/coding-agent`, the full `pi` CLI built on top of it. The full CLI is a large product (62k code lines), so this study uses the smaller `packages/agent` loop as the harness reference.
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

**Where the "10k lines" figure comes from.** It is the v1.0 core of durable, with the storage backends and test helpers left out (10.2k). The [Pi Durable launch post](https://earendil.com/posts/pi-durable/) said about 15k without tests, about 3k of which was storage. That matches the 14.9k measured here.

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

The house rules are in the repo's [AGENTS.md](https://github.com/earendil-works/pi/blob/4bb837c/AGENTS.md) at this snapshot. The skill's default mode draws several of these rules, with some size limits tightened:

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

## 5. Limits and tensions in this snapshot

- **Growth.** Durable went from 14.9k to 27.2k code lines in about a month. v1.5.0 is substantially larger than the v1.0 core often cited as about 10k lines.
- **File size versus the stated guideline.** The scheduler and session modules are larger than the repo's own ~1,000-line guideline (`harness/scheduler.ts` is 2,409 code lines, `session/session.ts` is 1,594, at this snapshot).
- **The spec is very large.** `docs/spec.md` is 6,533 lines. It is precise, but it is a second codebase to keep in sync, and hard to read in one sitting.
- **Duplication despite "never write the same lines twice":**
  - `killProcessTree` exists in three packages: `coding-agent/src/utils/shell.ts`, `durable/src/env/node.ts` and `mcp/src/transports/stdio.ts`.
  - `MAX_TIMEOUT_SECONDS` is defined in four places.
  - In `agent-loop.ts`, `agentLoop` and `agentLoopContinue` repeat the same validation and thinking-level mapping, and the end-of-stream finalize block appears twice.
- **Casts.** There are 29 `as unknown as` casts in durable/src. Most carry a "why" comment, but the count is high for a codebase that leans on its type system.
- **fsync default.** JSONL fsync is off by default; the project's own docs treat that as process-crash consistency, not power-loss durability.
- **Migration shims are piling up.** For example, ToolTask record version 3 needs a `migrate` function. That is normal for a stored format, but it is a cost of iterating quickly on a persistent schema.
- **Coupling.** Documents depend on Chord, a CRDT, which is heavyweight if you only need a log. `pi-ai` pulls in four vendor SDKs plus proxy agents.

## 6. Uncertainties

- **"Pi agent harness"** could mean the loop core (packages/agent, 1.8k lines) or the full coding-agent CLI (62k lines). This study treats the loop core, plus durable's `harness/` directory, as the reference.
- **The "10k" figure** is reconstructed from v1.0.0 measurements and blog posts. I could not confirm the exact basis the author used.
