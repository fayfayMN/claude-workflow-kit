# ADR-001 — [Decision Title]

> **Architecture Decision Record**
> These documents log important "why" decisions so they don't get relitigated.
> Claude reads these to understand constraints before suggesting changes.

---

**Date:** YYYY-MM-DD
**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXX
**Deciders:** [who was involved in this decision]

---

## Context

<!-- What situation forced this decision? What were the constraints? -->

## Decision

<!-- What did we decide? State it clearly in one sentence. -->

**We chose [X] over [Y] and [Z].**

## Options Considered

### Option A: [Chosen option]
- ✅ [Pro]
- ✅ [Pro]
- ❌ [Con]

### Option B: [Alternative]
- ✅ [Pro]
- ❌ [Con]
- ❌ [Con]

### Option C: [Alternative]
- ✅ [Pro]
- ❌ [Con]

## Consequences

**Positive:**
- [What becomes easier]

**Negative:**
- [What becomes harder or what we give up]

**Risks:**
- [What could go wrong with this decision]

---

## Example ADR

---

# ADR-001 — Use Prisma over raw SQL

**Date:** 2025-01-15
**Status:** Accepted

## Context

We need a database access layer for PostgreSQL. The team is TypeScript-first
and wants type-safe queries. We considered raw SQL, Drizzle, Knex, and Prisma.

## Decision

**We chose Prisma over Drizzle and raw SQL.**

## Options Considered

### Option A: Prisma (chosen)
- ✅ Excellent TypeScript integration with auto-generated types
- ✅ Schema-as-source-of-truth with migration history
- ✅ Well-documented, large ecosystem
- ❌ Slightly slower than raw SQL for complex queries
- ❌ Larger bundle size

### Option B: Drizzle
- ✅ Lighter weight, faster
- ✅ SQL-like syntax feels natural
- ❌ Smaller ecosystem, less documentation
- ❌ Team unfamiliar with it

### Option C: Raw SQL
- ✅ Maximum performance and control
- ❌ No type safety without manual effort
- ❌ Migration management is manual

## Consequences

**Positive:** Developers get type-safe queries for free. Schema is the single source of truth.

**Negative:** We accept Prisma's abstraction layer — complex queries may need raw SQL fallback via `prisma.$queryRaw`.

**Risks:** If Prisma's performance becomes a bottleneck, migrating is painful.
