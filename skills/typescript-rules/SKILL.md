---
name: typescript-rules
description: >
  TypeScript coding standards for this project. Use when writing or reviewing
  .ts or .tsx files, adding type annotations, fixing type errors, or
  designing interfaces and types.
---

# TypeScript Rules

## Strict Mode

Always use `strict: true`. This is non-negotiable.

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true
  }
}
```

## Never Use `any`

Use `unknown` and narrow it, or define a proper type.

```typescript
// ❌ Wrong
function process(data: any) { ... }

// ✅ Right
function process(data: unknown) {
  if (typeof data === 'string') { ... }
}
```

## Type vs Interface

- Use `type` for unions, intersections, and aliases
- Use `interface` only when you need declaration merging (rare)

```typescript
// ✅ Preferred
type User = { id: string; email: string }
type AdminUser = User & { role: 'admin' }

// For component props
type ButtonProps = {
  label: string
  onClick: () => void
  disabled?: boolean
}
```

## Naming Conventions

| Thing | Convention | Example |
|-------|-----------|---------|
| Types / Interfaces | PascalCase | `UserProfile` |
| Functions / Variables | camelCase | `getUserById` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_RETRIES` |
| React Components | PascalCase | `UserCard` |
| Files (components) | PascalCase | `UserCard.tsx` |
| Files (utils/hooks) | camelCase | `useAuth.ts` |

## Zod for Runtime Validation

All external data (API inputs, form submissions) must be validated with Zod.

```typescript
import { z } from 'zod'

const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
})

type CreateUserInput = z.infer<typeof CreateUserSchema>
```

## Use `satisfies` for Config Objects

```typescript
// ✅ Type-checks without widening the type
const config = {
  theme: 'dark',
  locale: 'en-US',
} satisfies AppConfig
```

## Validation Loop

After adding or changing types, ALWAYS run:
```bash
npm run typecheck   # tsc --noEmit
```
Fix all errors before proceeding. Never suppress errors with `// @ts-ignore` — fix the root cause.
