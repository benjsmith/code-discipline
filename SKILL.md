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
- **Never use teaching** for kernels, journals, process supervision, host adapters, schedulers, stores, or anything that must survive crashes, kill orphans, or run unattended. If teaching code later moves into production, rewrite it in default mode.
- **Safety floor in both modes:** never `exec` untrusted config; never overwrite the only copy of durable state in place; never leave child processes or process-group grandchildren running after a kill.

## Default mode (production robustness)

Optimize for: few bugs, crash recovery, clear failure states, small surface, long unattended runs. For Python, use strict typing (pyright strict, frozen dataclasses / `Literal` / `match`); in other languages, use the strictest type checking the toolchain offers. Inline comments and tests do not count toward code-length budgets.

### Principles

1. **One concept per file.** Cap files around 600 lines. Functions about 40 lines or give a reason. No boolean flag parameters; split into named functions. Context/config argument last. Never copy the same lines twice — extract a helper.
2. **State is data.** Every state and every result is a closed tagged union (frozen dataclass + `Literal` tag, or `Enum`). Switch on the tag. Impossible states cannot be represented. No free-form result dicts with optional keys.
3. **Small typed errors.** A closed error set. Prefer `Result`-style returns or typed exceptions at module boundaries. No bare `except Exception` that swallows and continues. Storage/session faults are fatal: reopen rather than limp.
4. **Trust boundaries only.** Validate at the edge where outside data enters (CLI, network, harness output, disk). Do not defensively re-check your own modules.
5. **The commit rule.** Only committed state is observable. External effects never run inside a transaction. One write path per store.
6. **Effect sandwich.** For every external action: commit intent → act → commit outcome. On recovery, re-run only if both stored and current policy say the step is safe to repeat; otherwise end with a named "interrupted, may have partially run" outcome. Never guess about side effects.
7. **Restart budget.** Running work found after a crash becomes pending with `restarts + 1`. Past the limit → named `faulted` / `restart_limit`. Crash loops must end.
8. **Structured concurrency.** Ownership tree; abort cascades down. Explicit joins (`fail_fast` / `all_settled`). Kill a process → kill its whole process group (SIGTERM, grace, SIGKILL). No default fixed timeouts; use liveness (heartbeat, log/output growth, group CPU) and optional declared long-running / hard wall caps.
9. **Boring journal.** Append-only log with torn-line recovery; atomic temp+rename for compaction; optional fsync documented honestly (process crash vs power loss). One retention duration (0 = ephemeral with a hard short max). Locked appends across processes; never rewrite a whole mutable file as the only consistency mechanism.
10. **Side effects behind an interface.** Filesystem, shell, network, clock sit behind a small env/host interface so the core is testable with fakes. Core must not import host-specific modules.
11. **Tests are part of the product.** One test file per source file. Shared conformance suite for every store backend (run also with retention 0). Shared host conformance with a fake seat that can succeed, fail, hang, or fork children. Crash/replay tests at each sandwich phase. Fake model/provider so tests need no keys. Quality and performance benchmarks gate "equal or better".
12. **Readability habits taken from a study of nanoGPT, without carrying over what that style leaves out for unattended production:** top-of-file docstring with how to run; file ordered for top-to-bottom reading; comments explain *why*, never *what*; one primary knob that derives the rest (for example, a single effort or size setting).

### Layout template (adapt names to the project)

`types`, `config`, `errors` → `store` (journal) → `board` → `plan` → `run` (one scheduler) → `policy` → `evidence` → `procs` → `hosts/` (spawn/poll/kill/done behind one interface) → `harness/` → `surface/` (CLI/server as dispatch tables).

Delete overlapping schedulers and policy layers; merge duplicated persistence into `store`.

### Colony/swarm readiness (when the project needs it)

Leave room without building network yet: pluggable store + conformance suite; pull workers with leases; steps that can add steps; diversity of strategies; colony size from quality-vs-cost utility; collapses to one agent when work does not split. One machine and many VMs are the same core with different store backends.

### Checklist before claiming done

- [ ] Tagged unions for states/results; pyright/mypy clean under strict settings
- [ ] No duplicated write/kill/retry helpers
- [ ] Effect sandwich + restart budget + process-group kill + liveness
- [ ] Conformance + crash/replay tests green; no API keys in tests
- [ ] LOC budget respected (comments/tests excluded); giant dispatch functions gone

## Teaching mode (pedagogical style)

Optimize for: one top-to-bottom read that *is* the lecture; the simplest code that still really works (nanoGPT: "prioritizes teeth over education"); a demo that runs in minutes. Prefer for explainers, tutorials, notebooks, reference implementations, and walkthroughs of a concept. Not for unattended production.

### Principles

1. **Reading order = learning order.** Build the concept in file order (foundations → composition → the thing). Flat layout. No framework, no Trainer/callbacks/registries unless that *is* the lesson.
2. **Linear execution.** Prefer a readable script or a short main that goes settings → setup → work → loop. Minimize indirection so a reader never hunts definitions across packages.
3. **Math and shapes visible.** Keep formulas, tensor/data shape comments, and paper citations next to the code they explain.
4. **Comments teach why and admit doubt.** Story-like notes and honest TODOs are welcome. Known mysteries must be labeled, not hidden.
5. **One primary knob.** Prefer a single setting that derives the rest so every change must hold across scales.
6. **Extras off by default.** Each advanced path behind one switch, with a readable fallback beside the fast path so the idea stays visible.
7. **Deliberate omission.** Skip config systems, typed configs, heavy error handling, and generality until needed. Light duplication is allowed so a file stands alone — but mark it `// teaching copy; fold into helper if this graduates to default mode`.
8. **Light tests.** A small check against known-good output or a smoke run is enough. Correctness may also be "matches the paper / demo curve" when that is the point.
9. **`assert` for assumptions** is fine in teaching code; still never rely on asserts alone if the snippet is later promoted to default mode.

### Teaching checklist

- [ ] A newcomer can read one file top to bottom and explain the idea
- [ ] Demo runs in minutes before scaling options appear
- [ ] Safety floor held (no untrusted `exec`, no in-place sole checkpoint, no orphan processes)
- [ ] Promotion path noted if any of this will enter production

## Switching and conflicts

- If both modes seem to apply, **default wins** for any path that can crash, kill, or persist.
- Teaching mode may produce companion docs or `examples/` next to default-mode core; do not mix modes inside one module.
- When measuring "beautiful and small", exclude comments and tests in both modes; teaching mode may use more comments per line of code.

## Sources

See the [README Sources section](README.md#sources) for links, licenses, and the independent-reading note.
