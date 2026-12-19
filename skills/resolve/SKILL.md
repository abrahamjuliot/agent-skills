---
name: resolve
description: Inspects pull request review comments via the GitHub CLI, applies targeted fixes locally, commits/pushes and rebases stacked PR branches after user confirmation, and drafts concise one-line replies without posting to GitHub. Use only when explicitly invoked by the user to address PR comments or review feedback.
disable-model-invocation: true
---

# Resolve PR Comments

Address pull request feedback locally using the GitHub CLI without posting replies back to GitHub.

## Workflow

1. Fetch all feedback on the active branch's open PR:
   - Run `gh pr view --comments` for PR metadata and top-level comments.
   - Run `gh api repos/{owner}/{repo}/pulls/<number>/comments` and `gh api repos/{owner}/{repo}/pulls/<number>/reviews` to capture inline code review comments.
2. For each review comment:
   - Summarize the requested change or question and propose the targeted solution.
   - Edit the relevant codebase files and tests to implement the fix, then run relevant local verification (unit tests, typecheck, lint).
3. **Confirm changes with the user.** Once approved:
   - Commit the changes on the active branch and push to `origin`.
   - Check for dependent sub-stacked PR branches based on the branch's previous commit; if any exist and need updating, fetch and rebase them sequentially (`git rebase --onto <new-parent> <old-parent> <branch>`), push each with `--force-with-lease`, and return to the original branch.
4. Once committed and pushed, output a concise one-line reply for each review comment briefly summarizing the fix or answer in this exact format (using the 7-char short commit hash):

```markdown
Resolved in commit <7-char-sha>. Summary:
> <concise one-line summary of the change or answer>
```

## Guardrails

- Do NOT post comments, replies, or review submissions to GitHub (`gh pr comment`, `gh pr review`, etc.).
- Do NOT commit, push, or rebase branches until the user explicitly approves the local changes.
