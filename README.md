# agent-skills

Reusable AI agent skills and instruction files for codebase exploration, refactoring, code review, and Git/PR workflows.

## Skills

| Skill | Description |
| --- | --- |
| [`draft`](skills/draft/SKILL.md) | Commits and pushes changes, creates/updates a draft PR with a condensed checklist via `gh`, and drafts a Jira issue description. *(manual)* |
| [`explain`](skills/explain/SKILL.md) | Read-only architecture and debugging explainer using dense prose, zero code dumps, and a strict 3-tool-call cap. |
| [`explore`](skills/explore/SKILL.md) | Read-only codebase explorer for architecture and debugging questions using dense prose and bounded tool calls. |
| [`functional`](skills/functional/SKILL.md) | Refactors imperative code into declarative, pure, immutable functional pipelines. |
| [`handoff`](skills/handoff/SKILL.md) | Synthesizes the current session into a concise `handoff.md` in the OS temp directory for the next agent. |
| [`resolve`](skills/resolve/SKILL.md) | Fetches PR review comments via `gh`, applies local fixes, rebases stacked branches after confirmation, and drafts one-line replies. *(manual)* |
| [`review`](skills/review/SKILL.md) | Read-only five-axis code review (correctness, readability, architecture, security, performance) with severity prefixes. |
| [`simplify`](skills/simplify/SKILL.md) | Reduces nesting and structural complexity while preserving exact runtime behavior. |
| [`stack`](skills/stack/SKILL.md) | Splits oversized diffs into dependency-ordered, verified local stacked branches behind an approval gate. |
| [`typescript`](skills/typescript/SKILL.md) | TypeScript coding guidelines and type-safety patterns. |

*\*Skills marked **(manual)** set `disable-model-invocation: true` and are triggered only on explicit invocation.*

## Instructions

Agent instruction files (`AGENTS.md`, `GEMINI.md`) live in [`instructions/`](instructions/).

## Usage

Clone the repository and copy or symlink `skills/` (and any files from `instructions/`) into your coding agent's configuration directory:

```bash
git clone [https://github.com/abrahamjuliot/agent-skills.git](https://github.com/abrahamjuliot/agent-skills.git)
```

## License

See [LICENSE](LICENSE).
