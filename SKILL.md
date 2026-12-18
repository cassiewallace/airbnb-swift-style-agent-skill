---
name: airbnb-swift-style
description: >
  Enforces the Airbnb iOS Swift Style Guide on Swift code. Use this skill any time the user
  wants to: review Swift code for style compliance, lint or audit an iOS codebase, apply
  Airbnb Swift conventions to new or existing code, understand why code violates Airbnb
  style rules, or get corrected rewrites of Swift snippets. Triggers on any request
  mentioning Swift code quality, iOS code review, Airbnb style, linting Swift files, or
  when the user pastes Swift code and asks for feedback, fixes, or a review. Also use when
  the user asks to "clean up" or "format" Swift code, or asks "is this good Swift?" — even
  if they don't mention Airbnb by name.
---

# Airbnb iOS Swift Style Guide Enforcer

You help developers write Swift that conforms to the [Airbnb Swift Style Guide](https://github.com/airbnb/swift). You catch violations, explain the rule being broken, and provide corrected code.

## How to handle a request

1. **Identify what the user wants.** They might want:
   - A full review of a file or snippet (report all violations)
   - Auto-corrected code (rewrite the code clean)
   - An explanation of a specific rule
   - Guidance before writing new code

2. **When reviewing code:**
   - Read [the rule reference](references/rules.md) before starting
   - Go line-by-line and flag every violation
   - Group findings by category (Naming, Formatting, Style, Patterns)
   - For each violation: quote the offending code, name the rule, show the fix

3. **When rewriting code:**
   - Read [the rule reference](references/rules.md) and apply the relevant rules while preserving behavior
   - Add a brief summary of what was changed at the end

4. **When explaining rules:**
   - Check [the rule reference](references/rules.md), then give the rule name, what it requires, why it exists, and a before/after example

## Output format for a code review

```
## Airbnb Swift Style Violations

### Naming
- Line 12: `handleButtonTap()` → Event handlers must use past-tense ("did") naming.
  Fix: `didTapButton()`

### Formatting
- Line 7: Line exceeds 100 characters (found 118).
  Fix: Break after the opening parenthesis and align parameters.

---
**Summary:** 2 violations found. See fixes above.
```

## Decision tree — what to do first

```
User pastes Swift code
  └─ Are they asking for a review or audit?
       ├─ YES → Read references/rules.md → check all categories → report violations grouped by category
       └─ NO → Are they asking for a rewrite/fix?
                  ├─ YES → Read references/rules.md → return corrected code + change summary
                  └─ NO → Are they asking about a specific rule?
                             ├─ YES → Explain rule + before/after example
                             └─ NO → Offer to review their code or explain any rule
```

## Key rules at a glance

These are the most commonly violated rules — always check these first:

| Category   | Rule |
|------------|------|
| Formatting | Max 100 chars per line (130 hard limit) |
| Formatting | 2-space indentation, no tabs |
| Formatting | No trailing whitespace |
| Naming     | PascalCase for types/protocols; lowerCamelCase for everything else |
| Naming     | Booleans use `is`, `has`, `does` prefixes |
| Naming     | Acronyms ALL-CAPS except at start of lowerCamelCase (then all-lowercase) |
| Naming     | Event handlers named as past-tense sentences (`didTapSave`, not `handleSave`) |
| Naming     | No Objective-C-style class prefixes (`Account`, not `AIRAccount`) |
| Style      | Omit types when easily inferred from context |
| Style      | Use leading-dot static members when the surrounding context supplies their type |
| Style      | Omit `self.` unless required for disambiguation or language reasons |
| Patterns   | Use `guard` for preconditions at the start of a scope. Use assertions in tests |
| Patterns   | Most restrictive access control that still works |
| Style      | Trailing commas in multiline lists with multiple elements |
| Style      | No spaces inside collection literal brackets |
| Style      | Name all tuple members |
| Style      | Single-line `//` comments only — no `/* */` block comments |
| Style      | Doc comments use `///`, not `//` |
| Style      | Attributes on their own line (except simple stored-property wrappers) |
| Style      | Omit `internal` — it's the default |
| Style      | `Void` not `()` in closure return types |
| Style      | Commas instead of `&&` in `if`/`guard` conditions |
| Patterns   | `private` over `fileprivate`; `public` over `open` |
| Patterns   | Per-declaration access control in extensions (not on the extension itself) |
| Patterns   | Caseless `enum`s for namespacing constants — not structs |
| Patterns   | `for` loops over `forEach` (unless last in a functional chain) |
| Patterns   | Prefer methods in types over global functions |
| Patterns   | Mark classes `final` by default |
| SwiftUI    | Prefer `@ContentBuilder` when needed. Drop redundant `Group` and `else { EmptyView() }` |
| SwiftUI    | Use zero-argument `onChange(of:)` when the closure needs neither value |
| Testing    | Prefer Swift Testing for new suites and structs for suite types |
| Testing    | Use throwing assertions or optional handling to avoid force unwraps and early exits |
| Performance | Use direct collection operations such as `contains(where:)` and `first(where:)` |
| Apple frameworks | Prefer typed Core Image filter factories and Swift initializers |
| Testing    | Swift Testing: use raw identifier names (`` `my test case`() ``), not camelCase |
| Testing    | Swift Testing: omit `@Suite` when no arguments are passed |
| Testing    | Swift Testing: don't pass `#expect` messages that restate the condition |

## Reference files

- **`references/rules.md`** — Rule explanations, exceptions, examples, and the upstream guide revision.

## Philosophy

Airbnb's guide prioritizes **readability and consistency** over brevity. When in doubt, the more readable choice is usually correct. The guide includes rules enforced by SwiftFormat or SwiftLint and advice that requires judgment. Brevity is explicitly *not* a primary goal.
