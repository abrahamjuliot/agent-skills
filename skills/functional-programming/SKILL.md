---
name: functional-programming
description: Refactors imperative code into declarative, pure, and immutable functional pipelines.
---

# Functional Programming

Transition state-mutating, imperative code into composable functional pipelines. Execute refactoring using the following patterns without adding explanatory comments.

## Execution Directives

- **Immutability:** Enforce state safety at compile time using TypeScript's `readonly` and `as const`. Return new copies via spread operators (`...`). Eliminate `let` and `var` in favor of `const`.
- **Pure Functions:** Guarantee deterministic outputs based solely on inputs. Isolate and push side-effects to the application boundaries.
- **Factories over Classes:** Replace `class`, `new`, and `this` with factory functions, utilizing closures for private state.
- **Higher-Order Functions:** Abstract control flow and inject dependencies by passing or returning functions.
- **Currying:** Use nested unary functions (e.g., `fn = x => y => x + y`) for partial application and deferred execution.
- **Composition:**
  - *Functions:* Chain data transformations using `pipe` (via `reduce`) or `compose` (via `reduceRight`).
  - *Objects:* Favor prototype delegation and behavior mixing via `Object.assign()` instead of classical inheritance (`extends`).
- **Declarative Control Flow:** 
  - Prefer `.map()`, `.filter()`, and `.reduce()` for transformations (only use `for`/`for...of` loops if in a proven performance hot-path or operating on massive datasets).
  - Use data-driven logic (lookup objects or `Map`s) instead of massive `if/else` chains or `switch` statements.
  - Convert arrays to `Set`s or `Map`s for $O(1)$ lookups to avoid nested iterations.
  
