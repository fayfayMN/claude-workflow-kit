# ARCHITECTURE.md — System Design

> This document is the source of truth for how the system is built.
> Claude reads this at the start of sessions to understand the existing design.
> Update it whenever you make a structural decision.

---

## System Overview
<!-- One paragraph describing what this system does and how it works at a high level. -->

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Frontend | Next.js 14 (App Router) | SSR + RSC support |
| Styling | Tailwind CSS | Utility-first, fast iteration |
| Language | TypeScript (strict) | Type safety, better DX |
| Database | PostgreSQL | Relational, reliable |
| ORM | Prisma | Type-safe queries, migrations |
| Auth | NextAuth.js | Handles OAuth complexity |
| Testing | Vitest + Testing Library | Fast, ESM-native |
| Deployment | Vercel | Zero-config Next.js hosting |

---

## Folder Structure

```
src/
├── app/                  # Next.js App Router pages
│   ├── (auth)/           # Auth route group (login, register)
│   ├── (dashboard)/      # Protected route group
│   └── api/              # API routes
├── components/
│   ├── ui/               # Primitive UI components (Button, Input, etc.)
│   └── features/         # Feature-specific components
├── lib/
│   ├── db.ts             # Prisma client singleton
│   ├── auth.ts           # NextAuth config
│   └── validations/      # Zod schemas
├── hooks/                # Custom React hooks
└── types/                # Shared TypeScript types

prisma/
├── schema.prisma         # DB schema
└── migrations/           # Migration history
```

---

## Data Flow

```
Browser Request
    │
    ▼
Next.js Middleware (auth check)
    │
    ├─► Server Component (reads DB via Prisma directly)
    │       │
    │       └─► Renders HTML
    │
    └─► API Route (mutations, external calls)
            │
            ├─► Prisma → PostgreSQL
            └─► External APIs
```

---

## Database Schema

<!-- Keep this in sync with prisma/schema.prisma -->

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

---

## Key Design Decisions

See `docs/adr/` for the full decision log. Summary of major decisions:

| Decision | Choice | Reason |
|----------|--------|--------|
| Auth strategy | NextAuth with Google OAuth | Reduces auth complexity |
| Data fetching | Server Components first | Fewer round trips, no loading states |
| State management | React state + Server Actions | Avoids unnecessary client complexity |
| Styling | Tailwind (no CSS modules) | Consistent, co-located styles |

---

## Environment Variables

```bash
# .env.example — copy to .env and fill in values
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
NEXTAUTH_SECRET=generate-with-openssl-rand-base64-32
NEXTAUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

---

## Performance Considerations
- Server Components are default — avoid `"use client"` unless needed for interactivity
- Prisma queries: always select only needed fields, never `findMany` without `take`
- Images: use `next/image` with explicit dimensions

## Security Considerations
- All API routes validate session with `getServerSession()`
- Input validation via Zod on all API endpoints
- No raw SQL — Prisma handles parameterization
- Secrets never in source code — always via env vars

---

*Last updated:*
*Maintainer:*
