# code-discipline

A reusable coding skill with two modes:

- **Default** (`/code-discipline`): production robustness informed by a reading of pi-durable (tagged-union state, effect sandwich, restart budgets, process-group kills, boring journals, conformance tests), with readability habits from a reading of nanoGPT added alongside. It also covers names, errors, input handling, secure code, tests, and how to change code in small steps.
- **Teaching** (`/code-discipline teaching`): pedagogical style informed by a reading of nanoGPT, for explainers, walkthroughs, and notebooks. Not for kernels, journals, process supervision, or unattended production paths.

## Layout

- `SKILL.md`: the skill itself (frontmatter, principles, checklists, and where sources differ). The safety floor that applies to both modes is defined there.
- `research/`: background studies that informed the skill (optional reading)

## Sources

This skill was informed by an independent reading of these projects. It is not affiliated with, endorsed by, or a representation of their authors.

- Mario Zechner's [pi / pi-durable](https://github.com/earendil-works/pi) (MIT License)
- Andrej Karpathy's [minGPT](https://github.com/karpathy/minGPT), [nanoGPT](https://github.com/karpathy/nanoGPT), and [nanochat](https://github.com/karpathy/nanochat) (MIT License)

Other books, talks, and essays are cited by name in the "Where sources differ" section of `SKILL.md` for further reading. Their authors have not reviewed or endorsed this skill.

See `research/` for the notes behind the two modes.

## License

MIT License. Copyright 2026 Benjamin Charles Smith. See [LICENSE](LICENSE).
