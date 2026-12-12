---
name: code-discipline
description: >-
  Use when writing or rewriting production code for robustness and clarity, or
  when asked for /code-discipline. Default mode is production robustness,
  informed by a reading of pi-durable; add "teaching" (/code-discipline
  teaching) for a pedagogical style informed by a reading of nanoGPT, on
  explainers and walkthroughs only.
---
# Code discipline

Two modes. Default is production robustness. Teaching is pedagogical simplicity. Activate with `/code-discipline` or `/code-discipline teaching`.

## Mode selection

- **Default** unless the ask says `teaching`, "nanoGPT style", "pedagogical", or the deliverable is an explainer, walkthrough, notebook, or reference demo.
- **Never use teaching** for kernels, journals, process supervision, host adapters, schedulers, stores, or anything that must survive crashes, kill orphans, or run unattended. If teaching code later moves into production, rewrite it in default mode (see the promotion checklist below).
- **Safety floor in both modes:** never `exec` or `eval` untrusted input or config; never put secrets in code or output; never overwrite the only copy of durable state in place; never leave child processes or process-group grandchildren running after a kill.

## Default mode (production robustness)

Optimize for: few bugs, crash recovery, clear failure states, small surface, long unattended runs. Use the strictest type checking the toolchain offers (for example pyright strict for Python, `strict` for TypeScript). Follow the conventions already in the repo when they work; where a rule here differs, note the difference in the change.

Principles 8 to 12 apply to code that persists state, supervises processes, or runs unattended. A small script or a request handler needs the rest.

### Principles

1. **One concept per file.** Cap files around 600 lines. **Function size target: 40 lines by default.** The developer or project can set a different target (in the ask or the repo's contributor notes); use that number the same way. Going over needs a one-line reason in a comment. No boolean flag parameters; split into named functions. Context/config argument last.
2. **One home for each piece of knowledge.** If a rule changes, you should edit one place. Merge copies that encode the same rule, including code, docs, and tests. Do not merge two blocks only because they look alike today; they may encode different rules. Wait for a third similar case before extracting a helper. If a shared helper keeps gaining flags or per-caller branches, inline it back into its callers and trim each copy to what that caller needs.
3. **Names.** A name says what a thing is or does. Types and values are nouns; functions are verbs; booleans read as statements (`is_ready`). Do not abbreviate beyond common terms such as `id` and `url`. Put units and qualifiers last (`timeout_ms`, `latency_ms_max`). Use one word per concept across the codebase, and do not give one word two meanings.
4. **State is data.** Every state and every result is a closed tagged union (Python: frozen dataclass with a `Literal` tag, or `Enum`; TypeScript: discriminated union; Rust: enum). Switch on the tag. Impossible states cannot be represented. No free-form result dicts with optional keys.
5. **Typed errors, and programmer errors.**
   - First ask whether the operation can be defined so the error cannot happen (deleting something already absent succeeds; an out-of-range slice clamps).
   - Otherwise use a closed error set. Prefer `Result`-style returns or typed exceptions at module boundaries. No bare catch-all that swallows and continues.
   - Two kinds of failure. *Operating errors* are caused by the outside world (bad input, network, disk): expected, typed, handled. *Programmer errors* are bugs in our own code (a broken invariant, a "cannot happen" branch): assert and stop. Do not use assertions for outside input; some runtimes strip them.
   - Check preconditions first (typed error for outside input, assertion for internal invariants), then change state. A failed call leaves nothing half done.
   - Storage and session faults are fatal: stop using the failed handle and reopen, rather than keep running on state you cannot trust.
6. **Trust boundaries.** Validate where outside data enters (CLI, network, harness output, disk) and parse it there into a typed value (`ParsedConfig`, `UserId`). Inner code takes only parsed types and does not re-check raw strings. Do not repeat input validation inside the core. Do assert internal invariants (preconditions, postconditions, impossible branches): an assertion catches a bug in our own code, and a typed error handles what the outside world can cause.
7. **Control flow.** Keep it simple and visible. Every loop over external input, a retry, or a queue has an upper bound, or a comment saying why it has none. Exception: a supervisor or event loop that runs until told to stop. Say so in a comment and check the stop signal on every pass. Nothing waits forever: every network call and external process has a timeout or a liveness check (see principle 11 for long-running work). Prefer early returns to deep nesting. Avoid recursion unless the depth is bounded. Declare variables where first used, in the smallest scope. Put branching in the calling function and keep helpers free of side effects where you can.
8. **The commit rule.** Only committed state is observable. External effects never run inside a transaction. One write path per store.
9. **Effect sandwich.** For every external action: commit intent → act → commit outcome. On recovery, re-run only if both stored and current policy say the step is safe to repeat; otherwise end with a named "interrupted, may have partially run" outcome. Never guess about side effects.
10. **Restart budget.** Running work found after a crash becomes pending with `restarts + 1`. Past the limit → named `faulted` / `restart_limit`. Crash loops must end.
11. **Structured concurrency.** Ownership tree; abort cascades down. Explicit joins (`fail_fast` / `all_settled`). Kill a process → kill its whole process group (SIGTERM, grace, SIGKILL). For long-running work, prefer liveness (heartbeat, output growth, group CPU) to one fixed wall-clock limit, with optional declared long-running and hard caps.
12. **Boring journal.** Append-only log with torn-line recovery; atomic temp+rename for compaction; optional fsync, with its guarantee documented (process crash vs power loss). One retention duration (0 = ephemeral with a hard short max). Locked appends across processes; never rewrite a whole mutable file as the only consistency mechanism.
13. **Side effects behind an interface.** Filesystem, shell, network, clock sit behind a small env/host interface so the core is testable with fakes. Core must not import host-specific modules.
14. **Secure code.**
    - Use parameterised queries; never build SQL or shell commands from strings. Allow-list file paths, URLs, and sort fields.
    - Secrets come from the environment or a secret store, never from source, tests, logs, or error messages. Provide a `.env.example` with fake values.
    - Log ids and outcomes, not request bodies or personal data.
    - Break the rule only for local throwaway work, and label it as such.
15. **Tests are part of the product.**
    - One test file per source file is the default; organise by behaviour where that reads better.
    - Test behaviour a caller can observe (results, stored state, errors), not private calls or call order.
    - Cover edges: empty, one, many, just past the limit; check every returned error or status.
    - Fix a bug with a failing test first, and keep it as a regression test.
    - For invariants (replay gives the same state, parse then print round-trips), add property tests: state the invariant, generate inputs, and save any failing input as a fixed case.
    - Before changing untested code, write a characterisation test that records what it does now, using the seam from principle 13.
    - Shared conformance suite for every store backend (run also with retention 0). Shared host conformance with a fake seat that can succeed, fail, hang, or fork children. Crash/replay tests at each sandwich phase. Fake model/provider so tests need no keys.
    - Where the project has quality or speed benchmarks, a change must not make them worse; record the numbers before and after.
    - Never skip, delete, or loosen a failing test, raise a timeout, or edit an expected value to get green. Find the cause.
16. **Changing code.** Keep structure changes (renames, moves, extractions) in separate commits from behaviour changes. Work in small steps with the tests green after each one. One change per commit; the message says what changed and why. Fix a bad name or a small mess as you find it, in its own commit.
17. **Comments and reading order.** Comments explain *why*, never *what*. For a public function or type, write its doc comment before the body; if the comment is hard to write, the interface needs another look. Readability habits from a reading of nanoGPT, used alongside the rules above: a top-of-file docstring with how to run; file ordered for top-to-bottom reading; one primary knob that derives the rest (for example, a single effort or size setting).

### Glossary

- **store**: the module that persists state. **journal**: the append-only log inside it.
- **effect**: an action outside the program's memory (file write, network call, process spawn).
- **seat**: one worker process or session that runs a step. **host**: the adapter that spawns, polls, and kills seats.
- **board**: the set of work items and their states. **harness**: the layer that runs a model or tool and reports its output.
- **conformance suite**: one test suite that every implementation of an interface must pass.
- **liveness**: evidence that work is still making progress (heartbeat, output growth, CPU).

### Example layout for a job runner (adapt names; skip layers the project does not need)

`types`, `config`, `errors` → `store` (journal) → `board` → `plan` → `run` (one scheduler) → `policy` → `evidence` → `procs` → `hosts/` (spawn/poll/kill/done behind one interface) → `harness/` → `surface/` (CLI/server as dispatch tables).

In a project like this, keep one scheduler and one policy layer, and keep persistence in `store`.

### Colony/swarm readiness (when the project needs it)

Leave room without building network yet: pluggable store + conformance suite; pull workers with leases; steps that can add steps; diversity of strategies; colony size from quality-vs-cost utility; collapses to one agent when work does not split. One machine and many VMs are the same core with different store backends.

### Checklist before claiming done

- [ ] States and results are closed tagged unions; type checker clean at its strictest setting
- [ ] Outside input parsed at the edge; internal invariants asserted; no secrets in code, tests, logs, or errors
- [ ] Each piece of knowledge has one home; no write/kill/retry helper encoded twice
- [ ] File and function size targets respected (count code lines; comments, blank lines, and tests excluded); giant dispatch functions gone
- [ ] Loops bounded or marked as supervisor loops; every wait has a timeout or liveness check
- [ ] For unattended code: effect sandwich, restart budget, process-group kill, liveness
- [ ] Behaviour, edge-case, and crash/replay tests green; no API keys in tests
- [ ] Structure changes and behaviour changes in separate commits

## Teaching mode (pedagogical style)

Optimize for: one top-to-bottom read that *is* the lecture; the simplest code that still really works (nanoGPT: "prioritizes teeth over education"); a demo that runs in minutes. Prefer for explainers, tutorials, notebooks, reference implementations, and walkthroughs of a concept. Not for unattended production.

### Principles

1. **Reading order = learning order.** Build the concept in file order (foundations → composition → the thing). Flat layout. No framework, no Trainer/callbacks/registries unless that *is* the lesson.
2. **Linear execution.** Prefer a readable script or a short main that goes settings → setup → work → loop. Minimize indirection so a reader never hunts definitions across packages.
3. **Math and shapes visible.** Keep formulas, tensor/data shape comments, and paper citations next to the code they explain.
4. **Comments teach why and admit doubt.** Story-like notes and honest TODOs are welcome. Known mysteries must be labeled, not hidden.
5. **One primary knob.** Prefer a single setting that derives the rest so every change must hold across scales.
6. **Extras off by default.** Each advanced path behind one switch, with a readable fallback beside the fast path so the idea stays visible.
7. **Deliberate omission.** Skip config systems, typed configs, heavy error handling, and generality until needed. Light duplication is allowed so a file stands alone. Mark it with a comment in the file's own comment syntax: `teaching copy: fold into helper if this graduates to default mode`.
8. **Light tests.** A small check against known-good output or a smoke run is enough. Correctness may also be "matches the paper / demo curve" when that is the point.
9. **Assertions for assumptions** are fine in teaching code, and a short assertion beside a shape or range is good documentation. They state what the author assumes; they are not input validation, in either mode.
10. **Say what it is.** Start each teaching file with a header: "Teaching code, not hardened for production", the language and package versions it was run with, how to run it, and what output to expect.

### Teaching checklist

- [ ] A newcomer can read one file top to bottom and explain the idea
- [ ] Demo runs in minutes before scaling options appear
- [ ] Header present with versions, run command, and expected output
- [ ] Safety floor held (no untrusted `exec`, no secrets in examples, no in-place overwrite of the only saved copy, no orphan processes)

### Promotion checklist (teaching code moving into production)

- [ ] Rewrite in default mode; do not mix modes inside one module
- [ ] Replace assertions that guard outside input with parsing at the edge and typed errors
- [ ] Move config out of globals and out of `exec`; pass it as data
- [ ] Write saved state to a new file and rename, keeping the previous copy until the new one is complete
- [ ] Add tests (behaviour, edges, crash/replay where state is saved) and the secure-code checks
- [ ] Remove the teaching header and `teaching copy` markers

## Switching and conflicts

- If both modes seem to apply, **default wins** for any path that can crash, kill, or persist.
- Teaching mode may produce companion docs or `examples/` next to default-mode core; do not mix modes inside one module.
- When counting lines against a size target or measuring "beautiful and small", exclude comments, blank lines, and tests in both modes; teaching mode may use more comments per line of code.

## Where sources differ

Respected sources differ in emphasis or approach on several points. The skill takes a position on each and does not claim the sources agree. Links are for further reading; their authors have not reviewed this skill.

- **Function length.** Ousterhout and Martin discuss how far to split functions in [APOSD vs. Clean Code](https://github.com/johnousterhout/aposd-vs-clean-code/). Holzmann's [Power of Ten](https://spinroot.com/p10/) uses 60 lines and the [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) guide uses 70. This skill defaults to 40 and lets the developer set the target (principle 1).
- **Duplication.** Hunt and Thomas treat DRY as one authoritative representation of each piece of knowledge ([The Pragmatic Programmer, "The Evils of Duplication"](https://media.pragprog.com/titles/tpp20/dry.pdf)); Metz discusses preferring duplication to the wrong abstraction ([The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)). Principle 2 uses both.
- **Internal checks.** Parsing at the boundary is discussed in [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/); asserting preconditions in internal functions is discussed in TigerStyle and Power of Ten. Principle 6 parses once at the edge and asserts invariants inside.
- **Errors.** Ousterhout discusses defining errors out of existence (A Philosophy of Software Design, ch. 10); principle 5 does that where it can and otherwise uses typed errors.
- **Comments.** The APOSD vs. Clean Code discussion covers how many comments code needs. Principle 17 asks for *why* comments and doc comments on public interfaces.
- **Test-first.** The same discussion and [Is TDD Dead?](https://martinfowler.com/articles/is-tdd-dead/) cover whether to write tests first. Principle 15 asks for tests and a failing test for each bug, and does not require a writing order.

Other reading behind individual principles: Kernighan and Pike, *The Practice of Programming* (names, testing); Beck, *Tidy First?* ch. 16 and Fowler, *Refactoring* (principle 16); Feathers on [characterization tests](https://michaelfeathers.silvrback.com/characterization-testing) and seams (principle 15); Hughes on [property-based testing](https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quviq-testing.pdf); [OWASP cheat sheets](https://cheatsheetseries.owasp.org/) on input handling, injection, and secrets (principle 14).

## Sources

See the [README Sources section](README.md#sources) for links, licenses, and the independent-reading note.
