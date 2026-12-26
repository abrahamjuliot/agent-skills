---
name: review
description: Multi-axis self-review skill that audits local or branch changes, outputs numbered findings by severity, and applies fixes only for user-selected items.
disable-model-invocation: true
---

# Self-Review

Audit local or branch changes against strict quality gates using dense, concise prose, output numbered findings grouped by severity, and wait for item selection before editing files.

## Operational Rules

- **Read-Only Until Approved:** Do NOT modify files or run compilers, tests, or linters during review. Prior verification is authoritative. Edit files only after the user selects numbered items to fix.
- **Zero Code Dumps:** Do NOT output code snippets or full rewrites in findings. State concrete structural remedies purely in text.
- **Bounded Verification:** Inspect modified files, direct callers, surrounding types/schemas, and companion tests to verify assumptions in code instead of speculating. Do NOT run `git blame` or broad codebase searches.
- **Precise Referencing:** Anchor every finding with exact file links and line ranges: `[file.ts#L10-L20](file:///path/to/file.ts#L10-L20)`.
- **One Issue per Item:** Never bundle a bug inside a nit or style note. Split them into separate numbered items.

## Severity & Standards

- **Approval Standard:** Verdict `Approved` when changes clearly improve code health and satisfy acceptance criteria. Do not invent findings to fill sections; omit empty severity groups.
- **Severity Prefixes:** Prefix every finding:
  - `Critical:` Merge blockers (logic bugs, security flaws, broken contracts, data leaks).
  - `Important:` Should fix before opening a PR (missing error handling, weak tests, doc/scope drift, real perf or design flaws).
  - `Nit:` Minor cleanup, naming clarity, dead or commented-out code, small polish.
  - `Optional:` Non-blocking alternatives or future refactors.
  - `FYI:` Informational context or pre-existing issues outside this diff (clearly separated from regressions).
- **Actionable Remedies:** Give concrete structural fixes (e.g. "add early return on null", "swap `||` for `??`", "replace nested scan with a `Set`") rather than vague critiques.

## Review Axes

1. **Correctness & Type Safety:** Spec alignment, unhandled null/empty/edge states, fail-fast over silent fallbacks (`data || {}`, unmotivated `unwrap_or_default()`), unsafe type escapes (TS `any`, unjustified Rust `unwrap()`/`expect()`), missing explicit return types on public/non-trivial functions, runtime throws, prototype/state mutation, off-by-one errors, race conditions or duplicate requests, error propagation. *(TS: falsy traps—prefer `??`/`?.` over `||`/`&&`.)*
2. **Data Design & Compatibility:** Breaking API/schema contracts, payload bloat, strict boundary DTOs (never leak internal DB keys or secrets), inconsistent error shapes, downstream consumer ergonomics. *(TS: unions over `enum`; named tuples over objects at client-facing API boundaries where applicable.)*
3. **Security & Exposure:** Parse-don't-validate at system boundaries, injection/XSS/SSRF, missing resource-level auth (IDOR), secrets/PII/stack-trace leaks in logs or responses. *(Client/anti-fraud: obfuscation leaks, exposed internal signal names/entropy, JS API interception/hooking.)*
4. **Performance & Reliability:** Repeated collection passes, linear lookups inside loops (use `Set`/`Map`), redundant recomputation, N+1 or unbounded queries, I/O waterfalls, blocking sync calls, cache key/invalidation bugs (e.g. missing tenant scope), unbounded memory. Flag unmeasured "optimizations" that add complexity.
5. **Style & Functional Clarity:** KISS over clever one-liners; immutable by default (flag unnecessary `let`/`mut`); pure core with side effects pushed to boundaries; declarative transforms (`map`/`filter`/`reduce`/iterators) and lookup maps over sprawling `if`/`switch` chains unless hot-path; max 2 nesting levels (guard clauses/early returns); no chained ternaries, boolean parameter traps, or pass-through return variables; precise domain names (strip `val`, `data`, `temp`, `req`); keep *why*-comments only (drop *what*-comments).
6. **Architecture & Locality:** Rule of Three (no premature or single-use abstractions), top-to-bottom linearity, locality of behavior (keep small helpers near callers rather than distant `utils`), clear boundaries, minimal surface area, trust parsed types internally (no redundant internal defensive checks), no feature logic leaking into shared modules, adherence to repo/language conventions. *(TS: factories/closures over `class`/`extends`.)*
7. **Scope, Dependencies & Docs:** Oversized or mixed feature/refactor diffs, accidental or bulk dependency/lockfile churn, dead or commented-out code, missing doc updates (`README`, API specs) when public behavior changes.
8. **Test-Layer Pragmatism:** Missing tests for risky or non-obvious paths; redundant, heavy, or low-value tests when coverage already lives at another layer.

## Workflow

1. **Establish Diff:** Inspect the target change set (working tree changes or branch diff against base) and acceptance criteria.
2. **Targeted Verification:** Read modified files, direct callers, types/schemas, and companion tests. Separate regressions introduced by the diff from pre-existing issues (`FYI:`).
3. **Numbered Verdict:** Group findings by severity (omitting empty groups) using one continuous numbered list (`1.`, `2.`, `3.`, ...) across all sections so every item has a unique ID. Include exact file link, severity prefix, concrete impact, and structural fix. End with `Approved` or `Changes Requested`.
4. **Wait for Selection:** Stop after presenting the verdict and ask which items to address (`all`, specific numbers like `1, 3, 5`, a severity tier like `all Critical and Important`, or `none`). Apply changes only for selected items.
