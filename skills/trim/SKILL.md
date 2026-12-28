---
name: trim
description: Fast, lightweight PR diff check for over-engineering, premature abstractions (YAGNI), needless indirection, and scope creep. Use for quick sanity checks, tight context budgets, or sub-agent review passes—not for deep architectural reviews, bug hunting, or style nitpicks.
disable-model-invocation: true
---

# Trim — Fast PR Complexity Check

Review this PR diff strictly for over-engineering, unnecessary complexity, and out-of-scope changes. Flag only concrete issues such as premature abstractions (YAGNI), needless indirection, reinventing existing utilities, or unrelated refactors. Ignore minor style nitpicks and legitimate complexity needed for correctness, security, or edge cases.

For each finding, cite the file/lines, explain the maintainability cost, and propose a concrete simpler alternative. If the implementation is already appropriately simple and well-scoped, state "No over-engineering detected" rather than forcing feedback.
