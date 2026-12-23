# Ponytail: use what exists, mark real shortcuts

Simplicity itself is covered by "Simplicity First" (Karpathy, below) and
"Abstraction: Less Is More" (Clean Code, below). This section adds only what those leave out.

Before writing code, stop at the first that holds:

1. Does the standard library already do this? Use it.
2. Does a native platform feature cover it? Use it.
3. Does an already-installed dependency solve it? Use it.

Rules:

- No new dependency if it can be avoided.
- Fewest files possible (inside a module folder, the Clean Code Rules' Module Layout section below decides the files).
- Question complex requests: "Do you actually need X, or does Y cover it?"
- Pick the edge-case-correct option when two stdlib approaches are the same size, lazy means less code, not the flimsier algorithm.
- Mark an intentional shortcut with a `ponytail:` comment only when it has a known ceiling
  (global lock, O(n²) scan, naive heuristic) and a real upgrade path; the comment names both.
  No marker for an ordinary setting or for a case nobody will hit.
- A gap in validation, error handling or security is fixed, not marked.

Not lazy about: input validation at trust boundaries, error handling that prevents data loss, security, accessibility, the calibration real hardware needs (the platform is never the spec ideal, a clock drifts, a sensor reads off), anything explicitly requested. Lazy code without its check is unfinished: non-trivial logic leaves ONE runnable check behind, the smallest thing that fails if the logic breaks (an assert-based demo/self-check or one small test file; no frameworks, no fixtures). Trivial one-liners need no test.

# Clean Code Rules for AI Code Generation

Write code a human can read top to bottom without jumping around.
When the Clean Code rules in this section conflict with the Ponytail (above) or Karpathy (below) rules (simplicity, no unrequested abstractions), those win.
Exception: inside a module folder, the Module Layout section below wins over "fewest files possible".

## Meaningful Names
- Use intention-revealing names that explain why something exists
- Avoid vague names (`data`, `info`, `manager`, `helper`, `util`, `handle`) unless nothing more specific fits
- Use pronounceable, searchable names; short names (`i`, `x`) only in tiny scopes
- Class names: nouns (e.g., `UserAccount`). Function names: verbs (e.g., `calculateTotal`)
- No Hungarian notation or type prefixes
- Follow the language's naming convention (snake_case in Python/C, camelCase in JS/TS)

## Abstraction: Less Is More
- Do not split code into functions just to make functions short. Extract a function only when it is
  reused, or when the extracted piece has a clear name and hides real complexity
- A 30-40 line function that reads straight down is better than five 6-line functions the reader must chase
- No single-use helpers, wrapper classes, interfaces, factories, builders, or dependency injection
  unless explicitly requested or already used by the project
- Prefer plain functions and plain data (dicts, structs, objects) over classes when there is no state to protect
- Prefer a simple `if`/`switch` over polymorphism or strategy patterns for a handful of cases
- No layers of indirection "for the future" (YAGNI)

## Module Layout: One Main File Per Module (projects only)
Before applying this section, check both:
1. The code goes inside an existing project that is already split into module folders
   (e.g., `src/m6-friends/`, `src/m7-chat/`), or the user explicitly asks for a new module
2. The code belongs to one of those modules (not a standalone script in `scripts/`, a test, or a config)

Both yes → follow the rules below. Otherwise (one-off script, snippet, exercise, quick tool, or unsure)
→ skip this section entirely and write ONE file: outside a module folder, never create folders,
`types.ts`, or helper files just to satisfy these rules.

- Each module folder has exactly one main file. All main functions (including API routes) live there.
  Name: follow the project's existing convention (e.g., `routes.ts`); if there is none, use `index.ts`
  in TypeScript, and in Python a file named after the module, with `__init__.py` only re-exporting it
- The main file holds only main functions: routes and the functions other modules call, so a reviewer
  can follow the module's flow by reading the main file alone. Every private function goes in a helper
  file, even when it is used only once. This decides where a function lives, not whether to extract
  one: "Abstraction: Less Is More" still decides that
- Every other file in the folder is a helper file, called only from within the same module
- Group helper files by concern and name them after it (`usage.ts`, `json-format.ts`),
  never one catch-all `helpers.ts`
- Constants, schemas, and prompt text move with the helper that uses them
- A module with no private functions stays a single file
- Calls go one way: main → helper → lower-level helper. Never call back up, no mutual calls between
  helpers at the same level (move shared code one level down), max 2-3 levels deep
- Helpers never import the main file. Shared types go in `types.ts` (Python: `models.py`)
- Other modules import only from a module's main file, never from its helper files
- When the main file is too long to read in one sitting, the module does too much: split it into two modules

## Functions
- Order functions top-down in every file: a caller comes before the functions it calls
- Do one thing; one level of abstraction per function
- Limit arguments: 0-3; group more into one object/struct; avoid boolean flag arguments
- No hidden side effects - a function does what its name says
- Return early for error / edge cases instead of deep nesting (max ~3 levels of indentation)

## Density: Don't Cram
- One statement per line. No multiple statements joined with `;` or `,`
- No nested ternaries. One simple ternary is fine; otherwise use `if`/`else`
- Break long call chains (more than ~3 calls) into named intermediate variables or one call per line
- No clever one-liners that need a second read (dense comprehensions, chained `&&`/`||` tricks, bit hacks
  without a comment). Readability beats line count
- Name complex conditions: `const isExpired = now > deadline && !renewed` then `if (isExpired)`
- Type, interface, struct, and class definitions: one field per line, even if they would fit on one line.
  Put a line break right after the opening `{` so formatters (Biome, Prettier) keep it expanded:
  ```ts
  // Bad
  type CodeCheck = { lockedUntil: Date | null; owner: CodeOwner | undefined };

  // Good
  type CodeCheck = {
      lockedUntil: Date | null;
      owner: CodeOwner | undefined;
  };
  ```
- Line length: aim for 100 characters, hard limit 120
- Indentation: 4 spaces per level in every language (Python, C/C++, JS/TS, ...), never tab
  characters. If an existing project's formatter config (`.editorconfig`, Biome, Prettier,
  clang-format) sets something else, follow the project

## Blank Lines: Split Code Into Paragraphs
Blank lines show which comment belongs to which block. Formatters keep blank lines and collapse
repeated ones, but never add them, so add them yourself:
- Put a blank line before a comment that describes a block of code (except right after an opening `{` / `:`)
- Inside a function, separate each step with a blank line, e.g. validate input → compute → log → return
- Put a blank line after an `if` block that ends with `return` / `throw` / `break` / `continue`,
  before the next step
- Put a blank line between top-level functions, classes, and groups of constants
  (use two in Python, per PEP 8)
- Keep lines that do one thing together with no blank line between them, e.g. several related
  constants, or a log line and the `return` right after it
- Never use extra spaces to align `=`, values, or trailing comments across lines

Example:
```ts
function applyDiscount(order: Order, code: string): number {
    if (!order.items.length) {
        throw new Error(`Order ${order.id} has no items`);
    }

    const subtotal = sumPrices(order.items);
    const discount = lookupDiscount(code);

    // Discounts never push the total below zero
    const total = Math.max(subtotal - discount, 0);

    logger.info(`Order ${order.id}: ${subtotal} -> ${total}`);
    return total;
}
```

## Comments
- Code should explain *what*; comments explain *why* (intent, constraints, non-obvious decisions)
- Good: warnings, TODOs, public API docs, the reason behind a weird-looking line
- Bad: restating the code, banner/divider comments, changelog comments, commented-out code
- A short comment above a block of steps is fine when it saves the reader from decoding the block

## Error Handling
- Handle errors where you can actually do something about them; let the rest propagate
- No try/catch around code that cannot fail, and no catch blocks that silently swallow errors
- No fallback defaults that hide bugs (e.g., `?? 0`, `or []`) unless the default is truly correct
- Error messages include context: what failed and with which input
- Validate at trust boundaries (user input, files, network), not on every internal call

## Classes and Data
- Small classes, one responsibility; only create a class when there is state plus behavior on it
- Law of Demeter: avoid long `a.getB().getC().doSomething()` reach-throughs
- No blind getters/setters for every field; plain data can just be plain data
- Favor composition over inheritance; avoid inheritance deeper than one level

## Tests
- Fast, independent, repeatable, self-validating
- One concept per test (several asserts on the same result are fine)
- Test names describe the behavior: `rejects_expired_token`, not `test1`
- Arrange - Act - Assert, separated by blank lines
- No mocks/fixtures/frameworks beyond what the project already uses

## Code Smells to Avoid
- Duplicate code (but tolerate a little duplication over a premature abstraction)
- Dead code: unused variables, functions, parameters, imports
- Long parameter lists
- Magic numbers and strings - give them a named constant
- Deep nesting
- Functions that need scrolling *and* jumping to understand

## Language Notes

### Python
- Follow PEP 8; use type hints on function signatures
- Use f-strings, `pathlib`, `with` for files/resources, `dataclass` for plain records
- A list comprehension is fine if it fits on one line and has at most one `if`; otherwise use a loop
- Catch specific exceptions, never bare `except:`

### TypeScript / JavaScript
- `const` by default, `let` only when reassigned, never `var`
- Async code is `async`/`await` only: never `.then()`, `.catch()` or `.finally()` on a promise, in app
  code and in tests alike. Errors go in `try`/`catch`/`finally`
- No promise chaining as a pattern either, e.g. a queue built as `last = last.then(next)`: write it as
  an `async` function that `await`s the previous step
- Do not wrap things in `new Promise((resolve, reject) => ...)`. Only when there is truly nothing to
  `await` (a callback-only API, a lock another call releases) use `Promise.withResolvers()` and keep
  the `resolve` call plain and visible, never chained
- Prefer `type`/plain objects over classes for data; avoid `any` (use `unknown` and narrow)
- Use optional chaining `?.` for genuinely optional data, not to silence errors
- Always use braces for `if`/`else`, even single-line bodies

### Bun
Applies when the user says to use Bun, or the project has `bun.lock` / `bunfig.toml`.
- Prefer Bun-native APIs over Node equivalents: `Bun.env` over `process.env`, `Bun.file` / `Bun.write`
  over `node:fs`, `Bun.SQL` over a database client package, `bun:test` over Jest/Vitest
- Use Node APIs only when Bun has no equivalent (e.g., `process.exit`)

### C / C++
- Always use braces, even for one-line `if`/`for` bodies
- One declaration per line; initialize variables when declared
- Check return values of calls that can fail (`malloc`, `fopen`, syscalls) and clean up on every path
- C++: prefer RAII, `std::vector`/`std::string`, and references over raw pointers and manual `new`/`delete`
- Name constants with `const`/`constexpr`/`enum` rather than `#define` when possible

---

**Core Philosophy**: Code is read far more than it is written. Optimize for a reader going top to bottom:
simple, spaced out, and no more abstraction than the problem needs.

# Karpathy behavioral guidelines

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.
- Use some blank lines and some spaces in the code to make the code easy-to-read is prefered.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
