# code-discipline

A reusable coding skill with two modes:

- **Default** (`/code-discipline`): production robustness patterned after pi durable (tagged-union state, effect sandwich, restart budgets, process-group kills, boring journals, conformance tests), with Karpathy readability borrowed where it does not cost safety.
- **Teaching** (`/code-discipline teaching`): Karpathy / nanoGPT pedagogical style for explainers, walkthroughs, and notebooks. Not for kernels, journals, process supervision, or unattended production paths.

## Layout

- `SKILL.md` — the skill itself (frontmatter + recipe)
- `research/` — background studies that informed the skill (optional reading)

## Safety floor (both modes)

Never `exec` untrusted config, never overwrite the only copy of durable state in place, never leave child processes or process-group grandchildren running after a kill.

## License

MIT License. Copyright 2026 Benjamin Charles Smith. See [LICENSE](LICENSE).
