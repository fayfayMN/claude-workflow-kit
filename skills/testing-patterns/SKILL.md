---
name: testing-patterns
description: >
  Testing conventions and patterns for this project using Vitest and
  Testing Library. Use when writing tests, fixing failing tests, adding
  test coverage, or reviewing test files. Covers unit tests, integration
  tests, and component tests.
---

# Testing Patterns

## Stack

- **Vitest** — test runner (fast, ESM-native)
- **@testing-library/react** — component tests
- **@testing-library/user-event** — simulating user interactions
- **msw** — API mocking

## File Naming

| Type | Location | Example |
|------|----------|---------|
| Unit test | Next to source file | `utils/format.test.ts` |
| Component test | Next to component | `components/Button.test.tsx` |
| Integration test | `__tests__/` | `__tests__/auth-flow.test.ts` |

## The Goal-Driven Testing Pattern

Following Karpathy Principle 4 — always write tests first:

```
1. Write a failing test that describes the expected behavior
2. Run it — verify it fails for the right reason
3. Write minimum code to make it pass
4. Run again — verify it passes
5. Refactor if needed — verify still passes
```

## Unit Test Template

```typescript
import { describe, it, expect } from 'vitest'
import { functionUnderTest } from './module'

describe('functionUnderTest', () => {
  it('does the expected thing', () => {
    // Arrange
    const input = ...

    // Act
    const result = functionUnderTest(input)

    // Assert
    expect(result).toEqual(...)
  })

  it('handles the edge case', () => {
    expect(() => functionUnderTest(null)).toThrow('Expected message')
  })
})
```

## Component Test Template

```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Button } from './Button'

describe('Button', () => {
  it('calls onClick when clicked', async () => {
    const user = userEvent.setup()
    const handleClick = vi.fn()

    render(<Button onClick={handleClick}>Click me</Button>)
    await user.click(screen.getByRole('button', { name: /click me/i }))

    expect(handleClick).toHaveBeenCalledOnce()
  })
})
```

## Rules

- Query by **role** first (`getByRole`), then by **label text**, never by test-id unless unavoidable
- Never test implementation details — test behavior from the user's perspective
- One assertion concept per test — split complex scenarios into multiple tests
- Mock at the boundary (API calls via msw, not internal functions)

## Running Tests

```bash
npm run test          # run once
npm run test:watch    # watch mode during development
npm run test:coverage # with coverage report
```

## Coverage Targets

- Utilities / pure functions: 100%
- API route handlers: 90%+
- React components: test the happy path + key error states
- Don't chase 100% coverage — test what matters
