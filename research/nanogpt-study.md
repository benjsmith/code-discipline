# nanoGPT study: pedagogical code as a style reference

Sources were cloned to `/workspace/refs/nanogpt/` and measured with cloc 2.04 (Python only; blank lines excluded; "comment" includes docstrings).
- `nanoGPT` @ 3adf61e (2025-11-12). The README now says it is **deprecated** in favour of nanochat.
- `minGPT` @ 37baab7 (2023-01-08), semi-archived.
- `nanochat` @ 92d63d4 (2026-07-03), the active successor.

## 1. Verified size

| repo | code | comment | comment:code | tests (code) |
|---|---|---|---|---|
| nanoGPT, all .py | 808 | 277 | 0.34 | **0** (no test files) |
| nanoGPT core: `train.py` 232 + `model.py` 221 + `configurator.py` 24 | 477 | 164 | 0.34 | 0 |
| nanoGPT rest: sample 69, bench 94, 3× data prep 99, 7 config files 69 | 331 | 113 | | |
| minGPT, all .py (model 193, bpe 160, trainer 75, utils 57, 2 projects 194) | 723 | 334 | 0.46 | 33 (one HF-parity test) |
| nanochat, all .py | 4,808 | 1,923 | 0.40 | 685 (6 files) |
| nanochat without tests | ~4,120 | | | |

The README's "~300-line train.py / ~300-line model.py" counts physical lines (336 and 330). The executable code is about 230 lines each. A whole GPT-2 reproduction (DDP, mixed precision, checkpoint and resume, GPT-2 weight import, cosine LR, MFU) fits in about 480 code lines.

Lineage matters. minGPT was the **educational** one ("small, clean, interpretable and educational"). nanoGPT, in its own words, "prioritizes teeth over education": it stays simple but reproduces real benchmarks. nanochat keeps that stance over the whole LLM pipeline: "no giant configuration objects, model factories, or if-then-else monsters ... minimal, readable, hackable, maximally-forkable strong baseline". So "Karpathy style" is better read as **simplest code that still really works, written to be read top to bottom and forked**, not as toy code.

## 2. What makes it pedagogical

1. **The code is the curriculum.** `model.py` reads in the order of the concept: LayerNorm → CausalSelfAttention → MLP → Block → GPTConfig → GPT. Each piece is defined just before it is used, so reading the file top to bottom is the lecture (it matches the "Let's build GPT" video in Zero to Hero).
2. **One concept, one obvious place.** The model is in one file ("Full definition of a GPT Language Model, all of it in this single file"), and the training loop is one flat script. You never jump between files to follow the main path.
3. **Execution is linear, with no framework.** `train.py` is a module-level script: config globals → setup → model init → optimizer → `while True:` loop. There are no Trainer classes, callbacks, hooks, registries or dependency injection. Control flow is what you see.
4. **The paper's math sits right in the code.** You see `x = x + self.attn(self.ln_1(x))`, the manual attention fallback (`q @ k.T * 1/sqrt(d)`, causal mask, softmax), the cosine LR in three numbered branches, and MFU from the PaLM appendix formula with a citation.
5. **Real results are the hook.** The quick start trains a Shakespeare char model in about 3 minutes and shows samples; the README walks CPU → GPU → 8×A100. The learner gets a working thing first and goes deeper from there.

## 3. Style techniques

**Naming**
- Short names that follow paper or reference conventions: `B, T, C`, `nh`, `hs`, `wte`, `wpe`, `ln_f`, `c_attn`, `c_proj`. Layer names copy the GPT-2/HF checkpoint keys, so weight import is a plain name-for-name copy and readers can compare with the reference.
- Shapes are noted inline after almost every tensor op: `# (B, nh, T, hs)`. This is the most useful kind of comment in ML code.
- Plain configuration names (`batch_size`, `warmup_iters`, `min_lr`) with the reason as a trailing comment ("should be ~= learning_rate/10 per Chinchilla").

**File layout**
- A flat repo: `model.py`, `train.py`, `sample.py`, `bench.py`, `configurator.py`, `config/*.py` (plain Python overrides), `data/<name>/prepare.py`. No package, no `src/`, no `__init__`.
- `bench.py` is a deliberate copy of the training loop's core with the rest stripped out. Duplication is accepted where it keeps each file standalone.
- nanochat scales this to a small package (`nanochat/` with 13 modules, `scripts/` for stage entry points, `tasks/` for evals, `runs/*.sh` as the end-to-end recipe). Each module is still a single concept, and the largest is 338 code lines (`gpt.py`).

**Comments that teach**
- A docstring at the top of each file explains what it is, how to run it (exact commands, including multi-node torchrun) and its references (OpenAI TF code, HF modeling file).
- Comments give the reason, not the action: "recreate np.memmap every batch to avoid a memory leak" (with link); "pin arrays ... move them to GPU asynchronously"; "inference-time mini-optimization: only forward the lm_head on the very last position".
- Honest uncertainty is written down: "not 100% sure what this is, so far seems to be harmless. TODO investigate"; "honestly no idea how checkpoints sometimes get this prefix"; "Probably a terrible idea"; "cross fingers". The reader learns where the edges are.
- Trade-offs are argued in place. On DDP `no_sync()`: "I really dislike that this bloats the code ... it just toggles this variable", so the code sets `model.require_backward_grad_sync` directly.
- About 1 comment line per 3 code lines. nanochat goes further: `fp8.py` has 130 comment lines for 93 code lines, and `execution.py` lists exactly what its sandbox does and does **not** cover.

**How complexity is deferred**
- Optional features fall back to a readable path. Without flash attention, the manual attention is right there; without fp16, GradScaler is "a no-op"; `compile`, `wandb_log` and DDP are guarded by one `if` each and are off or automatic for the simple path.
- Every advanced feature turns on with one switch: DDP is detected from the `RANK` env var, and resume or pretrained loading is `init_from = 'scratch' | 'resume' | 'gpt2*'`.
- nanochat's "single dial of complexity": `--depth` derives width, heads, LR, horizon and weight decay, and "any candidate changes ... have to be principled enough that they work for all settings of depth". Complexity is pushed out of the user's interface, not just deferred.

**What is deliberately omitted**
- A config system (globals + `exec`), typed configs, CLI frameworks (nanoGPT), argparse (nanoGPT; nanochat uses it), logging frameworks (`print`), abstractions for "other models", plugin points, error handling (`assert` is the only guard), tests (nanoGPT has none), atomic writes, retries, input validation beyond type equality.
- A dataloader class: `get_batch` is a 15-line "poor man's data loader" over a memmap.
- Generality: nanochat drops features rather than adding flags, and changes must hold across the one dial.

## 4. Essence vs pi durable's robustness style

| | nanoGPT / Karpathy | pi durable |
|---|---|---|
| Optimises for | a reader understanding and forking it quickly | a system surviving crashes, races and partial failure correctly |
| Unit of design | the concept (attention, block, training step) | the state machine (task state, journal entry, result case) |
| Control flow | a linear script, top to bottom | closed sets of named cases, exhaustive matches, intent→action→outcome |
| Errors | `assert` and crash; the human reruns | a small typed error set; every failure ends in a named terminal state |
| State and persistence | a single `torch.save` over `ckpt.pt` | an append-only journal, replay, fsync options, shared backend test suite |
| Config | mutable module globals overridden by `exec` | typed and checked at the boundary |
| Duplication | accepted to keep files standalone (`bench.py`) | rejected in principle (though it slips) |
| Tests | none / few; correctness = the loss curve and GPT-2 parity | large shared suites, fake model, crash tests |
| Comments | narrative, first person, the reason and the doubt | rule-bound, terse, invariant-oriented |
| Failure is cheap because | a human is watching and reruns from a checkpoint | no one is watching, so the code must decide |

They agree more than they differ: both refuse frameworks and indirection, one concept per file, small surface, no speculative generality. The split is about **who handles failure**. Karpathy hands it to the human operator; durable puts it in the code.

## 5. Honest critiques (production and orchestration)

1. **`exec(open('configurator.py').read())` plus `exec(config_file)`** runs any Python from a CLI argument with full globals. It's fine for a researcher's own config; for an orchestrator that takes plans or configs from agents, it is arbitrary code execution. Overrides are checked only by `type(a) == type(b)`, with no range or cross-field checks.
2. **Config as mutable module globals.** Nothing is importable or testable in isolation. `train.py` has no functions to call, so you can't unit-test the loop, run two configs in one process, or reuse it from a scheduler.
3. **Non-atomic checkpointing.** `torch.save(checkpoint, 'ckpt.pt')` overwrites in place; a crash mid-write corrupts the only checkpoint (nanochat also writes directly). The logic is also odd: `best_val_loss` is overwritten whenever `always_save_checkpoint` is on, even if val got worse. A multi-day run can lose its resume point.
4. **Asserts as the error model.** They vanish under `python -O`, give no typed reason, and turn every bad input into a crash. Fine with a human present; wrong for a long-running daemon that must classify failure (retryable, fatal, needs a human).
5. **Known unknowns stay in.** The `_orig_mod.` prefix hack and the weight-tying warning are admitted mysteries papered over. Honest, but production code should pin the cause or wrap it with a test.
6. **No tests (nanoGPT).** Correctness is shown by the loss curve and HF parity. That works because the output is a scalar a human watches. An orchestrator's correctness lives in rare interleavings (crash during write, two writers, lost child processes), which no demo run will show.
7. **No process supervision.** No signal handling, no process-group kill, no timeouts or liveness, no cleanup on DDP failure beyond `destroy_process_group()` at the happy end. nanochat's `engine.py` uses `signal.alarm` (main thread only, Unix only). nanochat's `execution.py` is admirably honest that it is "not a true security sandbox".
8. **Does not scale in contributors or features.** The single-dial and fork-me model works because one author curates it, and nanoGPT was deprecated rather than extended. Forks drift and fixes don't flow back. An orchestrator with several hosts and adapters needs stable interfaces, which this style avoids on purpose.
9. **Duplication by design** (`bench.py`, the model/train/sample setup repeated) is cheap at 800 lines, but it's exactly how okstratr ended up with ~12 copies of the safe-write code.

## 6. What carries over to okstratr

Take from Karpathy: the reading order of each file, a top-of-file docstring with run commands and references, comments that give the reason, written uncertainty, one switch per feature with a readable default path, the "single dial" (okstratr's effort slider is that dial, and everything else should be derived from it), and refusing frameworks.

Don't take, for production: exec-config, mutable globals, assert-only errors, in-place writes, accepted duplication, no tests.

## 7. Proposed `code-discipline` modes

**Default (`/code-discipline`), production, from pi durable:**
- closed state and result types (frozen dataclasses + `match`, strict pyright); a small typed error set; validation only at boundaries;
- intent→action→outcome journaling, atomic writes, single-writer storage, restart budgets ending in a named failed state, cancellation down the tree, process-group kill, no default timeouts (liveness instead);
- one concept per file, functions of about 40 lines or fewer, no boolean flag params, no duplication (one helper, imported);
- tests required: unit + crash/replay + shared backend suite; fake model/harness;
- **borrowed from Karpathy even in default mode:** file docstrings with usage, reading order, comments giving the reason (uncounted toward LOC), and a single derived dial instead of option sprawl.

**Teaching (`/code-discipline teaching`), from Karpathy:**
- optimise for a reader building understanding in one top-to-bottom pass; the file order follows the concept; one-file-per-idea, flat layout;
- the paper or idea stays visible in the code: math inline, shape/units notes, citations, a readable fallback next to the fast path;
- narrative comments allowed and encouraged, including "why not the obvious way" and honest TODOs or uncertainty;
- small duplication allowed if it keeps a file standalone; minimal abstractions (no classes without state, no registries or plugins);
- a working demo in minutes (tiny config) before any scale knobs; one switch per advanced feature;
- `assert` is acceptable for invariants, **but** the mode should still refuse exec-config of untrusted input, in-place overwrite of the only copy of state, and leaking child processes. These are the safety floor and they hold in both modes;
- tests are light: a small parity or golden test that proves the teaching code is correct.

**Rule of thumb:** teaching mode is for explainers, reference implementations, examples, notebooks and the "how okstratr plans" walkthrough. It must never be used for the okstratr kernel, journal, supervisor or adapters. When a teaching artefact graduates into production, re-run it through default mode.
