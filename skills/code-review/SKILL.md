---
name: code-review
description: >
  Code review checklist and standards. Use when reviewing a PR, auditing
  existing code, or self-checking before committing. Covers correctness,
  simplicity, security, and style.
---

# Code Review Guidelines

## Review Checklist

Run through these categories in order. Flag issues with severity level.

### 1. Correctness
- [ ] Does the code do what was asked? (check against SPEC.md)
- [ ] Are all edge cases handled?
- [ ] Are error states handled gracefully?
- [ ] Are async operations awaited correctly? No dangling promises?
- [ ] No off-by-one errors in loops or array access?

### 2. Simplicity (Karpathy Principle 2)
- [ ] Is there a simpler way to solve this?
- [ ] Are there abstractions that only exist for this one use case?
- [ ] Is any code written "for future flexibility" that wasn't asked for?
- [ ] Could any block of logic be extracted into a well-named function?

### 3. Surgical Scope (Karpathy Principle 3)
- [ ] Are all changed lines traceable to the feature/fix?
- [ ] Are there reformatting changes mixed with logic changes?
- [ ] Are there any unrelated refactors in this PR?

### 4. Security
- [ ] Is all user input validated (Zod schemas)?
- [ ] Are API routes checking authentication?
- [ ] No secrets or credentials in code?
- [ ] No raw SQL — Prisma only?

### 5. Types
- [ ] No `any` types?
- [ ] External data validated with Zod before use?
- [ ] `npm run typecheck` passes?

### 6. Tests
- [ ] New behavior is tested?
- [ ] Tests test behavior, not implementation?
- [ ] `npm run test` passes?

### 7. Performance
- [ ] No `findMany` without `take` limits?
- [ ] No N+1 queries? (check for Prisma queries inside loops)
- [ ] No unnecessary `"use client"` directives?

---

## Severity Levels

When flagging issues, use these labels:

| Label | Meaning |
|-------|---------|
| 🔴 **Blocker** | Must fix before merge — correctness or security issue |
| 🟡 **Should Fix** | Not a blocker, but creates real problems if left |
| 🔵 **Suggestion** | Optional improvement — take it or leave it |
| 📝 **Nit** | Tiny style thing — only mention once, not worth blocking |

---

## How to Request a Review from Claude

```
Review this PR against the code review checklist in the code-review skill.
For each issue found, label it with severity (🔴/🟡/🔵/📝) and
explain what the problem is and how to fix it.
```
