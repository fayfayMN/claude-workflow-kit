# CLAUDE.md

Behavioral guidelines merged with project-specific conventions.
> **Tradeoff:** These guidelines bias toward caution over speed. For trivial one-liners, use judgment.

---

## ── BEHAVIORAL RULES (Karpathy) ──────────────────────────────────

### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, **ask**.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: *"Would a senior engineer say this is overcomplicated?"* If yes, simplify.

### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, **mention it — don't delete it**.

When your changes create orphans:
- Remove imports/variables/functions that **YOUR** changes made unused.
- Don't remove pre-existing dead code unless asked.

**The test:** Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution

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

---

## ── PROJECT-SPECIFIC RULES ────────────────────────────────────────
> Replace this section with your own project details.
> Keep total file under 150 lines. Move domain knowledge to skills/.

### Stack
- **Language:** TypeScript (strict mode)
- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **Database:** PostgreSQL + Prisma ORM
- **Testing:** Vitest + Testing Library
- **Deployment:** Vercel (static export required)

### Commands
```bash
npm run dev       # start local dev server
npm run build     # production build
npm run test      # run Vitest
npm run test:watch # watch mode
npm run lint      # ESLint + Prettier check
npm run typecheck # tsc --noEmit
```

### Hard Rules
- NEVER commit `.env` files or secrets — use `.env.example` with placeholders
- ALWAYS run `npm run lint` and `npm run typecheck` before creating a PR
- Use server components by default; add `"use client"` only when needed
- All DB mutations go through Prisma — no raw SQL
- API routes must have input validation (use Zod)

### Reference Docs
- `SPEC.md` — feature requirements (check before building anything)
- `ARCHITECTURE.md` — system design and component map
- `TASKS.md` — current sprint / active work
- `docs/adr/` — architecture decision records

### Skills (loaded on demand)
Skills live in `skills/` and are loaded automatically when relevant.
See each skill's description for when it activates.

---

**These guidelines are working if:**
- Fewer unnecessary changes in diffs
- Fewer rewrites due to overcomplication
- Clarifying questions come **before** implementation, not after mistakes
