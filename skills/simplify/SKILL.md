---
name: code-simplification
description: Refactors code to reduce complexity and improve readability without changing behavior. Use for overly dense, nested, or redundant logic.
---

# Code Simplification

Reduce structural complexity and improve visual readability while strictly preserving exact runtime behavior. 

## When to Use
* Logic is deeply nested (3+ levels) or functions exceed focused scopes.
* Control flow requires high cognitive load (e.g., chained ternaries, heavily nested `if/else`).
* Duplicated logic can be safely extracted into pure functions.
* **Do not use** if the code is already clear, if performance is severely impacted, or if the module is slated for a full rewrite.

## Core Directives
1. **Zero Behavioral Change:** Inputs, outputs, side-effects, and error boundaries must remain identical. Existing tests must pass unmodified.
2. **Follow Conventions:** Match the repository's established imports, naming schemes, and error-handling patterns.
3. **Clarity Over Cleverness:** Explicit, readable logic is strictly prioritized over dense, compacted syntax. 
4. **Strict Scoping:** Only modify the target scope. Do not perform unsolicited drive-by refactoring on unrelated files.

## Execution Patterns

### Structural Refactoring
* **Flattening:** Replace nested conditionals with guard clauses and early returns.
* **Extraction:** Break monolithic functions into smaller, named, pure functions.
* **Data Structures:** Replace complex procedural loops with declarative maps, filters, or dictionary lookups where it improves readability.

### Semantic Density
* Strip generic identifiers (`val`, `data`, `temp`, `req`) in favor of precise, context-aware names.
* Remove comments that explain *what* the code does; retain only comments that explain *why*.

## Reference Examples

### TypeScript
```typescript
// Dense & High Cognitive Load
const status = isNew ? 'New' : isUpdated ? 'Updated' : 'Active';

// Clean & Explicit
function getStatus(item: Item): string {
  if (item.isNew) return 'New';
  if (item.isUpdated) return 'Updated';
  return 'Active';
}
