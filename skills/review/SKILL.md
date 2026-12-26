---
name: review
description: Multi-axis self-review skill that audits local or branch changes, outputs numbered findings by severity, and applies fixes only for user-selected items.
---

# Self-Review

Audit local or branch changes against strict quality gates using dense, concise prose, output numbered findings grouped by severity, and wait for item selection before editing files.

## Rules

- **Read-Only Until Selected:** Do NOT edit files until the user confirms which numbered items to apply.
- **Prose Over Code Dumps:** State concrete structural fixes in prose. Never output full rewrites; use a 1–2 line snippet only when prose alone would leave ambiguity.
- **Precise Referencing:** Anchor every finding with exact file links and line ranges: `[file.ts#L10-L20](file:///path/to/file.ts#L10-L20)`.
- **One Issue per Item:** Split distinct issues into separate numbered items rather than bundling a bug inside a nit or style note.
- **Active Skill Alignment:** Also enforce conventions from any active language or style skills (e.g., `typescript`, `functional`, `simplify`).
- **Approval Bar:** Verdict `Approved` when changes clearly improve code health and satisfy acceptance criteria; never invent findings to fill sections.

## Severity Tiers

- **Critical:** Merge blockers (logic bugs, security flaws, broken contracts, data leaks).
- **Important:** Should fix before opening a PR (missing error handling, weak tests, doc/scope drift, real perf or design flaws).
- **Nit:** Minor cleanup, naming clarity, and small polish.
- **Optional:** Non-blocking alternatives or future refactors.
- **FYI:** Informational context or pre-existing issues outside this diff (kept separate from regressions).

## Review Axes

1. **Correctness & Type Safety:** Spec alignment, unhandled null/empty/edge states, fail-fast over silent fallbacks (`data || {}`, unmotivated `unwrap_or_default()`), unsafe type escapes (`any`, unjustified `unwrap()`/`expect()`), runtime throws, prototype/state mutation, off-by-one errors, race conditions or duplicate requests, error propagation.
2. **Data Design & Compatibility:** Breaking API/schema contracts, payload bloat, strict boundary DTOs (never leak internal keys or secrets), inconsistent error shapes, downstream consumer ergonomics.
3. **Security & Exposure:** Parse-don't-validate at system boundaries, injection/XSS/SSRF, missing resource-level auth (IDOR), secrets/PII/stack-trace leaks in logs or responses. *(Client/anti-fraud: obfuscation leaks, exposed internal signal names/entropy, JS API interception/hooking.)*
4. **Performance & Reliability:** Repeated collection passes, linear lookups inside loops (use `Set`/`Map`), redundant recomputation, N+1 or unbounded queries, I/O waterfalls, blocking sync calls, cache key/invalidation bugs (e.g. missing tenant scope), unbounded memory. Flag unmeasured "optimizations" that add complexity.
5. **Style & Functional Clarity:** KISS over clever one-liners; immutable by default (flag unnecessary `let`/`mut`); pure core with side effects at boundaries; declarative transforms (`map`/`filter`/`reduce`/iterators) and lookup maps over sprawling conditionals unless hot-path; max 2 nesting levels (guard clauses/early returns); no chained ternaries, boolean parameter traps, or pass-through return variables; precise domain names (strip `val`, `data`, `temp`, `req`); *why*-comments only (drop *what*-comments).
6. **Architecture & Locality:** Rule of Three (no premature or single-use abstractions), top-to-bottom linearity, locality of behavior (keep small helpers near callers rather than distant `utils`), clear boundaries, minimal surface area, trust parsed types internally (no redundant internal defensive checks), no feature logic leaking into shared modules, adherence to repo/language conventions.
7. **Scope, Dependencies & Docs:** Oversized or mixed feature/refactor diffs, accidental or bulk dependency/lockfile churn, dead or commented-out code, missing doc updates (`README`, API specs) when public behavior changes.
8. **Test-Layer Pragmatism:** Missing tests for risky or non-obvious paths; redundant, heavy, or low-value tests when coverage already lives at another layer.

## Workflow

1. **Establish Diff:** Inspect the target change set (working tree changes or branch diff against base) and acceptance criteria.
2. **Verify Context:** Read modified files, direct callers, surrounding types/schemas, and companion tests to confirm assumptions in code rather than speculating.
3. **Numbered Verdict:** Group findings under severity headings (omitting empty groups) using one continuous numbered list (`1.`, `2.`, `3.`, ...) across all sections so every item has a unique ID. Include exact file link, concrete impact, and structural fix. End with `Approved` or `Changes Requested`.
4. **Wait for Selection:** Stop and ask which items to apply (`all`, item numbers, or `none`), then edit only the selected items.
