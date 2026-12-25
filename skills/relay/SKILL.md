---
name: relay
description: Sanitizes copies of plan and handoff Markdown files, publishes them to a PR's Artifacts tab via gh-pr-artifact without modifying originals, and notes them in the PR description.
disable-model-invocation: true
---

# Publish PR Review Artifacts

## Hard Rules

- **Never edit originals.** Copy target `.md` files to `/tmp/pr-artifacts/` first and edit only the copies.
- **Never print redacted secrets** when reporting what was removed.

## Steps

1. **Copy targets:** Locate the relevant `plan` and `handoff` `.md` files (plus any requested follow-up docs) and copy them into `/tmp/pr-artifacts/` with clean names (e.g., `plan.md`, `handoff.md`).
2. **Sanitize copies only:** Strip:
   - Agent-specific content: internal artifact links, trace/session URLs, task UUIDs, tool logs, agent-only frontmatter, and local absolute paths (`/Users/`, `/tmp/`, `file:///`). Rewrite valid repo references as repo-relative paths or inline code.
   - Sensitive data: tokens, API keys, credentials, `.env` snippets, internal hostnames/IPs, and unnecessary PII.
   - Leftover clutter: empty headings or broken Markdown lists created by removal.
3. **Get the PR URL:** Use the user-supplied PR URL, or detect it for the current branch:

   ```bash
   PR_URL=$(gh pr view --json url -q .url)
   ```

4. **Publish:** Upload each sanitized copy using `gh-pr-artifact` (if missing, stop and ask the user to run `gh extension install github/gh-pr-artifact`):

   ```bash
   gh pr-artifact publish "$PR_URL" --name plan --body-file /tmp/pr-artifacts/plan.md
   gh pr-artifact publish "$PR_URL" --name handoff --body-file /tmp/pr-artifacts/handoff.md
   ```

   - Re-running with the same `--name` updates in place.
   - Pass `--attach path/to/file.png` for any local images referenced in the Markdown.
5. **Annotate PR body:** Save the current body (`gh pr view "$PR_URL" --json body -q .body > /tmp/pr-artifacts/pr-body.md`), replace the block between the markers in place (or append it), and apply with `gh pr edit "$PR_URL" --body-file /tmp/pr-artifacts/pr-body.md`:  ```markdown <!-- relay:artifacts:start --> --- **Review artifacts:** [Artifacts tab](<PR_URL>/artifacts) (`plan`, `handoff`) <sub>Enable **Pull Request Artifacts** in Profile → Feature preview.</sub> <!-- relay:artifacts:end --> ```  - Use actual published names and `$PR_URL`; leave the rest of the PR body untouched.
6. **Confirm:** Verify originals remain unmodified, confirm the PR footer was updated, and report only published artifact names and categories of stripped content (never stripped values).
