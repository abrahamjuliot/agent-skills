---
name: draft-pr
description: Commits and pushes changes, creates/updates a draft PR with a condensed checklist via gh CLI, and outputs a Jira issue description.
disable-model-invocation: true
---

Generate 3 suggested PR titles, a JIRA issue description, and a condensed PR checklist for this PR, then commit, push, update the PR via `gh`, and post the JIRA issue in chat.

**Workflow:**
1. **Draft:** Generate the 3 PR titles, JIRA issue, and condensed PR checklist using the rules below.
2. **Commit & Push:** Stage and commit uncommitted changes using the **[Best]** PR title as the commit message, then push the current branch (`git push -u origin HEAD`).
3. **Create / Update Draft PR (`gh` CLI):**
   * Check if a PR already exists for the current branch (`gh pr view`). If not, create a draft PR with `gh pr create --draft` using the **[Best]** PR title (preserving any repo PR template if present).
   * Append the condensed PR checklist to the end of the PR description using `gh pr edit` as raw inline Markdown (do **not** wrap it in a Markdown code block).
4. **Respond in Chat:** Post the PR URL, the 3 suggested PR titles, and the JIRA issue description in chat for copying.

**Rules for PR Titles:**
* Suggest 3 descriptive PR titles using the Angular Conventional Commits format (e.g., `type(scope): subject`).
* Mark one of the titles as the **[Best]** option.

**Rules for JIRA Issue:**
* Write in the future tense (focusing on what we plan to do, not what was done).
* Keep it concise, clear, and conceptual for a technical audience of Product Managers and Security Engineers.
* **DO NOT** include file names, links to files, code samples, or variable names. Focus on system architecture, data flow, and security constraints.
* **Title:** Condensed version of the **[Best]** PR title, 3–5 words max, in Title Case.
* **Sections (What / Why / How):** Lead each section with a single clear 1-liner statement.
* **Bullets:** Only add supplemental bullet points to the **Why** and **How** sections (never **What**), and only if needed for clarity. Keep each bullet line very concise.

**Rules for PR Checklist:**
* Format as a completed checkbox checklist (`- [x]`) using inline Markdown (not inside a fenced code block) so it renders natively in the PR description.
* Consolidate the essential changes made.
* Skip non-essential changes like formatting and wording.
* Keep line lengths short and concise.

**PR Description Checklist Template (appended via `gh`):**

- [x] Add build-time data ingestion step
- [x] Parse upstream signal definitions
- [x] Generate internal reference structures
- [x] Configure build to halt on malformed definitions

**Chat Output Template:**

**PR:** https://github.com/org/repo/pull/123

**PR Titles:**
* **[Best]** feat(build): implement build-time code generation for dynamic features
* feat(client): add dynamic signal definition parsing to client build
* refactor(core): ensure client-server sync via build-time data ingestion

**JIRA Issue:**

**Title:** Build-Time Feature Code Generation

**What:**
Implement a build-time data ingestion step to parse upstream signal definitions and generate internal reference structures.

**Why:**
Prevent client-server synchronization drift caused by manual identifier mapping.
* Eliminate hardcoding maintenance overhead
* Keep client identifiers aligned with server expectations

**How:**
Configure the client build pipeline to ingest standardized core definitions and compile semantic references to backend identifiers.
* Halt build immediately if upstream definitions are missing or malformed
