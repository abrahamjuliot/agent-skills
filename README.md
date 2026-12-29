# agent-skills

Reusable AI agent skills and instructions to keep your codebase clean and your token bill sane.

## Skills

- [`audit`](skills/audit/SKILL.md): Reviews PRs without AI essays.
- [`draft`](skills/draft/SKILL.md): Kills PR and Jira busywork.
- [`explain`](skills/explain/SKILL.md): Dense answers, strict token diet.
- [`explore`](skills/explore/SKILL.md): Maps code, touches literally nothing.
- [`functional`](skills/functional/SKILL.md): Evicts sneaky state-mutation bugs.
- [`handoff`](skills/handoff/SKILL.md): Cures next-session agent amnesia.
- [`prune`](skills/prune/SKILL.md): Talks diffs out of over-engineering.
- [`relay`](skills/relay/SKILL.md): Ships PR artifacts, zero context lost.
- [`resolve`](skills/resolve/SKILL.md): Squashes PR nits, rebases stacks.
- [`review`](skills/review/SKILL.md): Catches bugs before humans do.
- [`simplify`](skills/simplify/SKILL.md): Untangles pyramids without breaking tests.
- [`stack`](skills/stack/SKILL.md): Spares reviewers from mega-PRs.
- [`trim`](skills/trim/SKILL.md): Flags scope creep, light on tokens.
- [`typescript`](skills/typescript/SKILL.md): Stops `any` crimes before runtime.

## Instructions

[`AGENTS.md`](instructions/AGENTS.md) · [`GEMINI.md`](instructions/GEMINI.md)

A 662-byte, two-bullet micro-directive. Spending 2,000 prompt tokens begging an LLM to be brief is peak irony.

- **Protects LLM attention:** Tiny footprint, zero instruction rot, actually followed.
- **Compressed to pure triggers:** Distills [Caveman](https://github.com/JuliusBrussee/caveman) prose and [Ponytail](https://github.com/DietrichGebert/ponytail)'s 7-rung laziness ladder into concepts modern models already know cold.
- **Less fluff, less code:** Shrinks both the reply and the diff without skipping safety or validation.

## Usage

Treat this repo like a buffet, not a contract. Blindly symlinking a stranger's entire prompt folder is a fast way to burn context on workflows you never run.

- **Cherry-pick:** Copy only the `skills/` and `instructions/` that fix your actual headaches.
- **Drop them in:** Put them in your coding agent's global config directory (or a repo root for project-scoped rules).
- **Make them yours:** Trim, fork, and rewrite freely. If a rule clashes with your stack or your sanity, cut it.

### Steering Review Skills

`audit`, `review`, `prune`, and `trim` work broadly out of the box, but get much sharper when you pass a target, lens, or your own priors:

- **Default (broad):** `/review` · `/audit` · `/prune`
- **Target a slice:** `/trim your recent changes in <commit>` · `/review src/billing/ against main`
- **Bring your priors:** `/audit <pr> — top concerns: tenant isolation, retry storm, and payload bloat`
- **Anchor to a doc:** `/audit <pr> against docs/security.md` · `/review against the acceptance criteria in SPEC.md`
- **Challenge a design:** `/prune the proposed design for feature X — flag premature abstractions before we write code`

> **Typical flow:** `/trim` after an edit sprint → `/review` before pushing → `/audit` on a teammate's PR (or `/prune` when a diff feels heavy).

## License

See [LICENSE](LICENSE).
