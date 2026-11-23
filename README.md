# code-discipline

A reusable coding skill with two modes:

- **Default** (`/code-discipline`): production robustness informed by a reading of pi-durable (tagged-union state, effect sandwich, restart budgets, process-group kills, boring journals, conformance tests), with readability habits taken from a study of nanoGPT, kept only where they do not weaken the safety floor.
- **Teaching** (`/code-discipline teaching`): pedagogical style informed by a reading of nanoGPT, for explainers, walkthroughs, and notebooks. Not for kernels, journals, process supervision, or unattended production paths.

## Layout

- `SKILL.md` — the skill itself (frontmatter + recipe)
- `research/` — background studies that informed the skill (optional reading)

## Safety floor (both modes)

Never `exec` untrusted config, never overwrite the only copy of durable state in place, never leave child processes or process-group grandchildren running after a kill.

## Sources

This skill was informed by an independent reading of these projects. It is not affiliated with, endorsed by, or a representation of their authors.

- Mario Zechner's [pi / pi-durable](https://github.com/earendil-works/pi) (MIT License)
- Andrej Karpathy's [minGPT](https://github.com/karpathy/minGPT), [nanoGPT](https://github.com/karpathy/nanoGPT), and [nanochat](https://github.com/karpathy/nanochat) (MIT License)

See `research/` for the notes behind the two modes.

## License

MIT License. Copyright 2026 Benjamin Charles Smith. See [LICENSE](LICENSE).
