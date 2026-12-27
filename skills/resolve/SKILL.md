---
name: resolve
description: Inspects unresolved pull request review comments via the GitHub CLI, triages and applies targeted fixes locally, commits/pushes and rebases stacked PR branches after user confirmation, drafts concise numbered replies for user approval, and posts only approved replies to GitHub. Use only when explicitly invoked by the user to address PR comments or review feedback.
disable-model-invocation: true
---

# Resolve PR Comments

Address pull request feedback using the local codebase and `gh` CLI, draft concise human-sounding replies for user approval, and post only approved replies to GitHub.

## Reply Rules

1. **Aim for 5-10 Words When Clear:** Keep replies short whenever the fix speaks for itself. Add 1-2 short sentences only when answering a question, explaining a tradeoff, or pushing back.
2. **Write Like a Human Peer:** Avoid over-polished AI phrasing. Do not use em dashes, bold mini-headings, blockquotes, forced praise (`Great catch!`, `Thanks for pointing this out!`), or boilerplate wrappers (`Resolved in commit...`, `Summary:`). Use plain sentences, natural punctuation, and inline code formatting for identifiers.
3. **Weave the Commit SHA in Naturally:** Include the 7-char commit hash when code changed (`Done in a1b2c3d.`, `Switched to \`??\` in a1b2c3d.`). Omit it for answers, deferrals, or pushback with no code change.
4. **Vary Phrasing Across Threads:** Do not start multiple replies on the same PR with the same opener. Match the reply weight to the comment weight.
5. **Push Back Directly When Needed:** If existing code is intentional or a suggestion breaks a caller or invariant, verify in the workspace and state the reason plainly without being defensive.

## Reply Style Examples

Aim for 5-10 words whenever clarity holds. Skip the commit hash when no code changed.

- **Quick nit / rename:** `Renamed to parseConfig in a1b2c3d.`
- **Mechanical fix:** `Done in a1b2c3d.`
- **Null / falsy guard:** `Switched to \`??\` and guarded missing \`endpoint\` in a1b2c3d.`
- **Lookup / perf fix:** `Switched \`seen\` to a \`Set\` in a1b2c3d.`
- **Guard clause / cleanup:** `Inlined the helper and flipped for an early return in a1b2c3d.`
- **Test update:** `Moved the parsing cases into \`parseInvoice.test.ts\` in a1b2c3d.`
- **Doc sync:** `Updated the response shape in \`README.md\` in a1b2c3d.`
- **Accepted optional polish:** `Lifted \`SUPPORTED_FORMATS\` to a module-level \`ReadonlySet\` in a1b2c3d.`
- **Skipped optional polish:** `Leaving as-is for now since this only runs on cold start.`
- **Answering a question (no diff):** `\`dryRun\` returns before the retry loop, so \`forceRetry\` is ignored there.`
- **Respectful pushback (no diff):** `Kept the helper separate since \`syncWorker\` reuses it in the next stacked PR.`
- **Deferring pre-existing issue:** `This null path is pre-existing, so I'll handle it in a follow-up PR to keep this diff focused.`

## Workflow

### Step 1: Fetch Unresolved Feedback & Verify Workspace

1. Identify the active branch's open PR (or PR URL/number from user input) and fetch context via `gh`:
   - `gh pr view <pr> --json number,url,title,headRefOid,baseRefName,headRefName,comments`
   - Query `reviewThreads` via `gh api graphql` to get only unresolved, non-outdated inline threads (capture each thread's `id`, root comment `databaseId`, `path`, `line`, `author`, and `body`); fall back to `gh api --paginate repos/{owner}/{repo}/pulls/<number>/comments` and `.../reviews` if needed.
   - Skip automated bot comments unless they flag a real failure or the user asks to include them.
2. Verify local `git rev-parse HEAD` matches `headRefOid` and `git status --short` is clean before editing or rebasing (stop and flag any mismatch to the user).

### Step 2: Triage & Implement Local Fixes

1. Check surrounding code, callers, types, and tests before editing, then group open comments into:
   - **Apply:** Clear bugs, edge cases, or straightforward fixes to implement now.
   - **Clarify / Push Back:** Questions, misunderstandings, or intentional code that need a reply rather than a diff.
   - **Confirm First:** Design tradeoffs, refactors, or scope changes to check with the user before editing.
2. Present the triage summary, apply agreed fixes to the codebase and tests, and run relevant local verification (unit tests, typecheck, lint).

### Step 3: Confirm, Commit, Push & Rebase Stack

**Confirm local changes with the user.** Once approved:
- Commit the changes on the active branch and push to `origin`.
- Check for dependent sub-stacked PR branches based on the branch's previous commit; if any exist and need updating, fetch and rebase them sequentially (`git rebase --onto <new-parent> <old-parent> <branch>`), push each with `--force-with-lease`, and return to the original branch.
- If any rebase hits merge conflicts, stop and ask the user before resolving or force-pushing.

### Step 4: Present Numbered Replies for Approval

Once committed and pushed (or immediately after triage if no code changes were needed), output a numbered list (`1.`, `2.`, `3.`, ...) of ready-to-post replies following the **Reply Rules** and **Reply Style Examples** above, and stop for user confirmation. For each item include:
- Target location, type, and reviewer: `path/to/file.ts line 42` (inline thread) or `PR comment`, plus `@reviewer`.
- The exact reply body to be posted.

Then ask the user to confirm:
- Which replies to post (`all`, specific numbers like `1, 3, 5`, edits, or `none`).
- Whether to resolve the replied inline threads on GitHub (`no` default, `all`, or specific numbers).

### Step 5: Post Approved Replies via `gh` CLI

Only after explicit user confirmation, post each approved reply using `gh api` (passing JSON via `--input -` so Markdown and backticks are preserved cleanly):
- **Inline review thread reply:**
  `gh api repos/{owner}/{repo}/pulls/<number>/comments/<root_comment_id>/replies --method POST --input -` with `{"body": "..."}`
- **Top-level PR comment reply:**
  `gh api repos/{owner}/{repo}/issues/<number>/comments --method POST --input -` with `{"body": "..."}`
- **Resolve inline thread (only if explicitly confirmed by the user):**
  Call `gh api graphql` with the `resolveReviewThread(input: {threadId: $threadId})` mutation using the thread's GraphQL `id` from Step 1.
- After posting, report the posted reply numbers, resolved thread numbers (if any), and PR URL.

## Guardrails

- Do NOT post replies, resolve threads, or submit comments to GitHub until the user explicitly confirms which items to post.
- Do NOT commit, push, or rebase branches until the user explicitly approves the local changes.
- Do NOT blindly apply feedback that introduces regressions or conflicts with repo conventions; surface it to the user first.
- Do NOT run destructive git commands or change the user's checked-out branch without asking (aside from returning to the original branch after a user-approved stacked PR rebase).
