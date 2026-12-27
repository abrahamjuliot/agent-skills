---
name: vet
description: Vets local or branch diffs for bloat and bugs, applies clear fixes directly, and reports a concise walkthrough.
---

# Vet

Inspect diff, callers, and tests vs. acceptance criteria. Enforce active skills.

- **Zoom out first (YAGNI):** Delete or simplify via repo helpers, stdlib, or platform without cutting safety or validation.
- **Fix directly:** Apply all clear fixes (bugs, silent fallbacks, security/contract leaks, real perf/scope issues, test gaps/bloat). Never invent churn; leave clean diffs untouched.
- **Verify & walk through:** Run relevant checks/tests, then report a concise walkthrough of edits with `[file#L1-L2](file:///abs/path#L1-L2)` links, check results, and any ambiguous or out-of-scope items left untouched.
