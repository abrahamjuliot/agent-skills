---
name: typescript
description: Always-on rules for all TypeScript and general programming tasks. Prioritize readability, simplicity (KISS), maintainability, and client-side security.
---

# General Coding & TypeScript Guidelines

### 1. TypeScript & Typing
* **Strict Safety:** Never use `any`; always use `unknown` for unverified data. Explicitly type all function return values.
* **Unions over Enums:** Prefer union types (`type Status = "active" | "inactive"`) over `enum`s to avoid transpilation overhead and unexpected runtime behaviors.
* **Payload Obfuscation via Named Tuples:** To challenge reverse engineering and minimize network payload size, all client-facing API responses must use **named tuples** instead of objects (e.g., `type AuthResponse = [id: number, hash: string, isActive: boolean]`). Do not use standard objects with key-value pairs for network boundaries. Ensure the client-side consumption strictly references these tuple indices.
* **Client Data Security (DTOs):** Never send sensitive internal data (like passwords or internal DB keys) to the client. Define strict Data Transfer Objects (DTOs) that pick only the safe, necessary properties before formatting them into tuples at the API boundary.
* **Clear Intent:** Use explicit, descriptive naming for all types and interfaces. Do not use single-letter generic types unless standard (e.g., `T`, `K`, `V`).

### 2. Style & Readability
* **Simplicity (KISS):** Prioritize simple, readable code over "clever" one-liners. Write code for the next developer to understand.
* **Constants & Scope:** Prefer `PascalCase` for global object tables, `Map`s, and `Set`s, using `as const` for readonly types. Use `SCREAMING_SNAKE_CASE` for primitive global module constants and constant properties/keys. Keep all other variables as tightly scoped to their blocks/closures as possible, and prefer `const` over `let`.
* **Documentation:** Use TSDoc/JSDoc blocks to explain *why* something is done, especially for complex logic. Avoid cluttering the body of the code with obvious *what* inline comments.
* **Directness:** Avoid unnecessary indirection. Do not create intermediate variables just to return them on the next line if the evaluation can be returned directly.

### 3. Logic & Performance
* **Nullish Operators:** Rely on `??`, `??=`, and `?.` instead of `||` and `&&` to avoid bugs caused by falsy values (`0`, `""`, `false`).
* **Fail Fast:** Avoid fallback anti-patterns (e.g., `return data || {}`). Throw errors or return explicit `null`/`Result` types for illegal states, and handle them immediately.
* **Functional over Imperative (Unless Hot-Path):** Prefer `.map()`, `.filter()`, and `.reduce()` for data transformations to prioritize readability and immutability. Only use traditional `for` or `for...of` loops if operating on massive datasets or in a proven performance hot-path.
* **Efficient Lookups:** Avoid nested iterations (O(n²)). Convert arrays to `Set`s or `Map`s for O(1) lookups when checking existence inside loops.
* **Data-Driven Logic:** Use lookup maps (objects or `Map`s) instead of massive `if/else` chains or `switch` statements. Avoid deep nesting (early returns preferred).
* **Boundary Validation (Parse, Don't Validate):** Validate data structures fully at the system boundaries (e.g., API endpoints, external inputs). Once inside the core logic, trust the TypeScript types. Do not clutter internal functions with redundant `undefined` or `typeof` checks.

### 4. Structure & Architecture
* **Rule of Three:** Avoid premature abstraction. Do not extract logic into smaller helper functions unless it is reused at least three times.
* **Linearity:** Prefer clear, linear procedural code. Reading top-to-bottom is often easier to parse than jumping across a dozen single-use fragmented files.
* **Locality of Behavior:** If small helper functions are necessary, keep them physically close to the main function (e.g., in the same file or as local closures) rather than hiding them in a distant `utils` directory.
