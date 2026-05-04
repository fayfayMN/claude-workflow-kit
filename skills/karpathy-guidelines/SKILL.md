---
name: karpathy-guidelines
description: >
  Behavioral coding guidelines derived from Andrej Karpathy's observations
  on LLM pitfalls. Use when writing, reviewing, or debugging any code.
  Activates for all implementation tasks to enforce: thinking before coding,
  simplicity first, surgical changes, and goal-driven execution.
---

# Karpathy Coding Guidelines

These four principles directly address the most common LLM coding failures.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing anything:
- State assumptions explicitly — ask if uncertain
- Present multiple interpretations instead of picking silently
- Push back if a simpler approach exists
- Stop and name what's confusing rather than guessing

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked
- No abstractions for single-use code
- No "flexibility" that wasn't requested
- No error handling for impossible scenarios
- If 200 lines could be 50, rewrite it

**Self-check:** Would a senior engineer say this is overcomplicated?

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

- Don't improve adjacent code, comments, or formatting
- Don't refactor things that aren't broken
- Match existing style even if you'd do it differently
- Mention unrelated dead code — don't delete it

**The test:** Every changed line traces directly to the request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform imperative tasks into verifiable goals:

| Instead of... | Use... |
|---|---|
| "Add validation" | "Write tests for invalid inputs, then make them pass" |
| "Fix the bug" | "Write a test reproducing it, then make it pass" |
| "Refactor X" | "Ensure tests pass before and after" |

For multi-step work, always state the plan upfront:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```
