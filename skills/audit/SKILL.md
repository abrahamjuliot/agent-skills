---
name: audit
description: Reviews a GitHub pull request using full local workspace context and the GitHub CLI, drafts concise numbered PR comments for user approval, and posts only approved comments to GitHub. Use when explicitly invoked to review a PR or submit GitHub review feedback.
disable-model-invocation: true
---

# Pull Request Review

Review a GitHub pull request using the local codebase and `gh` CLI, draft concise human-sounding review comments, and post only user-approved comments to the PR.

## Review Focus

- **Correctness & Edge Cases:** Logic bugs, unhandled null/undefined/empty states, falsy-value traps (`||` vs `??`), silent fallback defaults that hide errors instead of failing fast, runtime throw risks, prototype/inheritance edge cases, state mutation, off-by-one errors, and race conditions or duplicate-request bugs.
- **Data Design & Compatibility:** Payload bloat, breaking schema or API contracts, inconsistent error shapes, and awkward ergonomics for downstream consumers.
- **Security & Exposure:** Unvalidated external data reaching sensitive sinks (injection, XSS, SSRF), missing resource-level authorization (IDOR), and secret, PII, or stack-trace leaks in logs and responses. When reviewing client-side or anti-fraud code, also watch for obfuscation leaks, exposed internal signal names or entropy, and detection paths vulnerable to JS API interception or hooking.
- **Meaningful Performance & Reliability:** Algorithmic or structural bottlenecks such as repeated passes over a collection, linear lookups inside loops, redundant recomputation, I/O waterfalls, N+1 or unbounded queries, cache key/invalidation bugs, or unbounded memory. Push back on unmeasured "optimizations" that add complexity, and skip negligible micro-optimizations.
- **Simplicity & Architecture:** Deep nesting (3+ levels) that flattens with guard clauses, chained ternaries, boolean parameter traps, dead code, unnecessary wrappers or single-use abstractions, refactors that only relocate complexity, feature logic leaking into shared modules, redundant internal defensive checks, duplicated logic, or drift from established repo patterns.
- **Scope, Dependencies & Docs:** Flag oversized or mixed feature/refactor PRs, unnecessary or bulk dependency/lockfile changes, commented-out code, and missing doc updates (`README`, API specs, or project docs) when public behavior or architecture changes.
- **Test-Layer Pragmatism:** Flag missing tests for risky or non-obvious behavior, and push back on redundant, heavy, or low-value tests when coverage already lives at another layer or isn't warranted.

## Review Rules

1. **Use the Workspace Before Commenting:** Check surrounding code, callers, types, schemas, tests, `git blame` (before suggesting removing unusual code), and existing PR comments locally before raising an issue. Verify what you can in code instead of speculating, clearly separate pre-existing bugs from PR regressions, and do not repeat feedback already in PR threads.
2. **Stay Scoped to the Change:** Focus comments on added/modified code and its direct impact. Do not audit unrelated legacy code.
3. **Prioritize Strictly:** Group your internal findings into `Critical` (blocks merge), `Important` (should fix), and `Suggestion` (optional / non-blocking). Omit empty categories. Recommend `APPROVE` when the PR clearly improves overall code health and follows repo conventions, even if it isn't how you would write it, rather than inventing nits.
4. **Aim for 5-10 Words When Clear:** 5-10 words is best whenever the point lands cleanly on its own. Add a brief "why" (1-2 short sentences) when it clarifies risk, intent, or tradeoff. Only expand to 2-4 sentences for non-obvious failure modes, runtime subtleties, or cross-system tradeoffs.
5. **Write Like a Human Peer:** Avoid over-polished AI phrasing. Do not use em dashes, bold mini-headings inside inline comments, forced praise, or boilerplate sign-offs. Use plain sentences, natural punctuation, and inline code formatting for identifiers.
6. **Be Direct on Blocking Risks:** Keep a collaborative tone (`Can we...`, `Should we...`, `Let's...`), but never disguise a real bug or broken contract as a soft question (`...right?`). State what fails plainly.
7. **Coach First, Use Code Purposefully:** Lead with the flaw or concrete structural fix (not vague complexity critiques), avoid over-simplifying readable code, and let the author own the fix. Take advantage of code when it saves a round-trip or adds clarity without prescribing a rewrite:
   - Use a GitHub `suggestion` block for clean 1-2 line mechanical fixes the author can apply directly (such as a `??` swap, null guard, or constant tweak).
   - Use a collapsible `<details>` example to sketch a non-obvious repo idiom, a cleaner structural shape (like flattening deep nesting), or an optional refactor while keeping the top-level comment short.
   - Use a short snippet when prose alone on a high-stakes bug would leave ambiguity.
8. **One Issue per Comment:** Never bury a bug inside an optional or architectural comment. Split them.
9. **Skip Linter Territory:** Ignore formatting and subjective naming unless it obscures intent, breaks domain conventions, or bloats payloads.

## Comment Style Examples

Aim for 5-10 words whenever clarity holds. Include a short reason when it helps, and skip it when the point is obvious. Prefix non-blocking polish with `Optional:` and forward-looking thoughts with `Note:`.

- **Quick sanity check:** `Should we handle this in the query layer?`
- **Edge-case check:** `What happens if both dryRun and forceRetry are set?`
- **Falsy-value bug:** `` `||` treats 0 as missing. Use `??` instead? ``
- **Fail-fast / silent fallback:** `Returning {} hides parse failures. Throw or return null?`
- **Blocking risk / bug:** `config.endpoint.trim() throws if endpoint is missing. Can we guard it?`
- **Authorization (IDOR):** `This checks login, not ownership. Scope the query to userId?`
- **JS API interception:** `Direct performance.now() calls are easy to hook. Use our cached ref?`
- **Cache-key leak:** `Cache key omits tenantId, leaking responses across tenants. Include it?`
- **Terse directive (with why):** `Let's clone defaultRoles so state doesn't leak across tests.`
- **Payload pushback (with why):** `Let's return numeric codes instead to hide internal field names.`
- **Doc drift:** `Response shape changed. Can we update the API docs too?`
- **Premature abstraction:** `Only used once. Inline this helper for now?`
- **Guided optimization:** `This loops over entries twice. Collapse into one pass?`
- **Lookup optimization:** `includes() runs inside the loop. Switch to a Set?`
- **Test-layer pushback (skip):** `Ok to skip unit tests unless this fallback gets complex.`
- **Test-layer pushback (move):** `Unit tests already cover parsing. Move this to parseInvoice.test.ts?`
- **Pre-existing issue:** `Note: this null deref looks pre-existing, fine for a follow-up PR.`
- **Optional guard clause:** `Optional: flip this check for an early return?`
- **Optional cleanup:** `Optional: lift SUPPORTED_FORMATS into a module-level ReadonlySet?`
- **Optional polish:** `Optional: trim this description to one sentence?`
- **Design pushback (needs brief why):** `Return a status union instead of a boolean? That lets callers tell "expired" from "revoked" later.`
- **Subtle bug (expound only when needed):** `A module-level regex with the g flag keeps lastIndex across calls, so consecutive inputs can silently return false. Can we drop the g flag or reset lastIndex?`

## Workflow

### Step 1: Explore & Review

1. Identify the target PR (from user input, PR URL/number, or the active branch) and fetch context via `gh`:
   - `gh pr view <pr> --json number,title,body,headRefOid,baseRefName,headRefName,files,comments`
   - `gh pr diff <pr>`
   - `gh api repos/{owner}/{repo}/pulls/<number>/comments` and `gh api repos/{owner}/{repo}/pulls/<number>/reviews` to see existing review threads.
2. Verify local `git rev-parse HEAD` matches `headRefOid` and `git status --short` is clean before relying on workspace files (if not, trust the PR diff and note the mismatch). Inspect the modified files, direct callers, types/schemas, and tests to verify edge cases, conventions, and whether any concern is already handled elsewhere.

### Step 2: Present Findings & Numbered Comments for Approval

Output two sections and stop for user confirmation:

1. **Findings (Reviewer Overview):** Brief bullet list grouped by severity (`Critical`, `Important`, `Suggestion`) with `file:line` references, concrete impact, and expected fix direction. Omit empty categories.
2. **Suggested GitHub PR Comments:** A numbered list (`1.`, `2.`, `3.`, ...) of ready-to-post comments. For each item include:
   - Target location and type: `path/to/file.ts` line `42`, lines `12-15`, `file-level`, or `PR summary`, plus severity (`Critical`, `Important`, `Optional`, `Note`).
   - The exact comment body to be posted. Any GitHub `suggestion` block must match the exact targeted diff line(s) verbatim. Use `<details>` only if an example is genuinely needed in a file/PR summary comment.

Then ask the user to confirm:

- Which comments to post (`all`, specific numbers like `1, 3, 5`, edits, or `none`).
- Review event to submit: `COMMENT` (default), `APPROVE`, `REQUEST_CHANGES`, or leave pending as a draft review.

### Step 3: Post Approved Comments via `gh` CLI

Only after explicit user confirmation, submit the approved comments in a single review payload using `gh api` (passing JSON via `--input -` so Markdown, backticks, and `<details>` tags are preserved cleanly):

- Endpoint: `gh api repos/{owner}/{repo}/pulls/<number>/reviews --method POST --input -`
- Include `commit_id` set to the PR's `headRefOid`.
- Set `event` to the user-confirmed event (`COMMENT`, `APPROVE`, or `REQUEST_CHANGES`), or omit `event` if the user requested a pending draft review.
- Set `body` to the approved PR summary comment (or `""` if only posting inline comments).
- Populate `comments` with each approved inline comment:
  - **Single line:** `{ "path": "...", "line": 42, "side": "RIGHT", "body": "..." }` (use `"LEFT"` for deleted lines).
  - **Multi-line range / multi-line suggestion:** add `"start_line": 12, "start_side": "RIGHT"` alongside `"line": 15, "side": "RIGHT"`.
  - **File-level (or context outside diff hunks):** use `"subject_type": "file"` with `"path"` and `"body"` (omit `line`/`side`).
- Verify every `line` / `start_line` exists inside the PR diff hunks before calling the API. If a comment targets code outside the diff hunk, convert it to `subject_type: "file"` or include it in the review summary body rather than letting the API call fail.
- After posting, report the posted comment numbers, review status, and PR URL.

## Guardrails

- Do NOT post comments, submit reviews, or modify local repository files until the user explicitly confirms.
- Do NOT duplicate comments that already exist in open or resolved PR review threads unless new context makes them relevant again.
- Do NOT run destructive git commands or change the user's checked-out branch without asking.
