# agent-skills

Reusable AI agent skills and instructions to keep your codebase clean and your token bill sane.

## Skills

- [`draft`](skills/draft/SKILL.md) — Kills PR and Jira busywork.
- [`explain`](skills/explain/SKILL.md) — Dense answers, strict token diet.
- [`explore`](skills/explore/SKILL.md) — Maps code, touches literally nothing.
- [`functional`](skills/functional/SKILL.md) — Evicts sneaky state-mutation bugs.
- [`handoff`](skills/handoff/SKILL.md) — Cures next-session agent amnesia.
- [`resolve`](skills/resolve/SKILL.md) — Squashes PR nits, rebases stacks.
- [`review`](skills/review/SKILL.md) — Catches bugs before humans do.
- [`simplify`](skills/simplify/SKILL.md) — Untangles pyramids without breaking tests.
- [`stack`](skills/stack/SKILL.md) — Spares reviewers from mega-PRs.
- [`typescript`](skills/typescript/SKILL.md) — Stops `any` crimes before runtime.

## Instructions

[`AGENTS.md`](instructions/AGENTS.md) · [`GEMINI.md`](instructions/GEMINI.md)

A 662-byte, two-bullet micro-directive—because spending 2,000 prompt tokens begging an LLM to be brief is peak irony.

- **Protects LLM attention** — Tiny footprint, zero instruction rot, actually followed.
- **Compressed to pure triggers** — Distills [Caveman](https://github.com/JuliusBrussee/caveman) prose and [Ponytail](https://github.com/DietrichGebert/ponytail)'s 7-rung laziness ladder into concepts modern models already know cold.
- **Less fluff, less code** — Shrinks both the reply and the diff without skipping safety or validation.

## Usage

Clone the repo and symlink `skills/` (and `instructions/`) into your coding agent's config directory:

```bash
git clone [https://github.com/abrahamjuliot/agent-skills.git](https://github.com/abrahamjuliot/agent-skills.git)
```

## License

See [LICENSE](LICENSE).
