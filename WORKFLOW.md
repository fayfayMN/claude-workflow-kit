# WORKFLOW.md — How to Work with Claude Code

This document is your playbook. Read it once, then refer back when you're unsure
what to do next or how to start a session correctly.

---

## The Core Mental Model

```
CLAUDE.md       → loaded every session automatically (behavioral rules + project context)
skills/         → loaded on demand (domain knowledge, loaded only when relevant)
SPEC.md         → what to build (written before coding)
ARCHITECTURE.md → how it's built (updated when you make structural decisions)
TASKS.md        → current work (updated throughout every session)
docs/adr/       → why decisions were made (write after major decisions)
```

**Rule of thumb:** If Claude keeps making the same mistake, the answer lives in one of these files. Either update the file, or the file has grown too long and is being ignored (trim it).

---

## The Two-Phase Rule

**Never plan and build in the same session.**

| Phase | Session Goal | Output |
|-------|-------------|--------|
| Plan | Interview → write spec | `SPEC.md` filled out |
| Build | Implement against spec | Working code + updated `TASKS.md` |

Why: The context used for planning (requirements, alternatives, tradeoffs) pollutes the implementation context. Starting fresh forces Claude to read the spec as the source of truth.

---

## Starting a Session

### For a new feature
```
/new-feature [brief description]
```
Claude will interview you and write `SPEC.md`. Then start a fresh session.

### For active work (continuing a feature)
```
I'm continuing work from TASKS.md. 
Check the "In Progress" section and pick up where we left off.
Read SPEC.md §[N] first for context.
```

### For a bug fix
```
/fix-issue [issue number]
```

### For a code review
```
/pr-review
```

---

## During a Session

1. **Check TASKS.md** — understand what's in progress
2. **Reference SPEC.md** — before building anything, check the requirements
3. **Let Claude drive with criteria** — give it verifiable success criteria, not step-by-step instructions
4. **Update TASKS.md as you go** — check off sub-steps, add notes on blockers
5. **End with a "Next session" note** in TASKS.md

---

## Slash Commands

| Command | When to use |
|---------|------------|
| `/new-feature [description]` | Starting any new feature — generates SPEC.md |
| `/fix-issue [number]` | Fixing a GitHub issue — full plan-test-fix loop |
| `/pr-review` | Before merging — runs full checklist |
| `/tech-debt` | When velocity slows — audit and prioritize cleanup |

---

## Writing Good Prompts (Goal-Driven)

**Weak (imperative):** "Add input validation to the login form"

**Strong (declarative):**
```
Add input validation to the login form.

Success criteria:
1. Submitting with empty email shows "Email is required"
2. Submitting with invalid email format shows "Invalid email"
3. Submitting with empty password shows "Password is required"
4. Valid inputs submit successfully

Write tests for each case first, then implement.
```

The difference: Claude can verify it's done. It will loop until all criteria pass.

---

## Maintaining Your CLAUDE.md

**Prune first, then add.** If Claude keeps ignoring a rule:
1. Check if CLAUDE.md is over 150 lines → if yes, cut before adding
2. Check if the rule is ambiguous → rewrite it more specifically
3. Add `IMPORTANT:` or `YOU MUST` to critical rules as a last resort

**Move domain knowledge to skills.** If you're adding more than 2-3 lines about
a specific technology or workflow, it belongs in `skills/` not `CLAUDE.md`.

---

## When Something Goes Wrong

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Claude ignores rules | CLAUDE.md too long | Prune to under 150 lines |
| Claude over-engineers | Principle 2 not registering | CLAUDE.md may be too long — rules buried |
| Claude changes too much | Principle 3 not registering | Same — trim CLAUDE.md |
| Claude makes wrong assumptions | Principle 1 not registering | Same — or rule is ambiguously worded |
| Wrong architecture choices | ARCHITECTURE.md outdated | Update it to reflect current design |
| Claude rebuilds context each time | TASKS.md not updated | Add "next session" notes at end of each session |

---

## Checking It's Working

These are the signs the system is healthy:

- ✅ Diffs are small and scoped — only requested changes appear
- ✅ Claude asks clarifying questions *before* implementing, not after
- ✅ Code is simple the first time — no unprompted abstractions
- ✅ Claude states a plan + success criteria before multi-step work
- ✅ PRs pass review with no surprises
