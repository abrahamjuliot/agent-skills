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

Global guardrails (`AGENTS.md`, `GEMINI.md`) live in [`instructions/`](instructions/) so your agent actually behaves.

## Usage

Clone the repo and symlink `skills/` (and `instructions/`) into your coding agent's config directory:

```bash
git clone [https://github.com/abrahamjuliot/agent-skills.git](https://github.com/abrahamjuliot/agent-skills.git)
```

## License

See [LICENSE](LICENSE).
