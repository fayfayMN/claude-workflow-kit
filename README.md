# claude-workflow-kit

A production-ready template for working with Claude Code on real projects.
Includes documented workflow, CLAUDE.md with Karpathy behavioral guidelines,
skill library, slash commands, and all planning documents.

> Built on [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876)
> on LLM coding pitfalls and the [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) implementation.

---

## What's in here

```
claude-workflow-kit/
│
├── CLAUDE.md              ← Behavioral rules (Karpathy) + project conventions
├── SPEC.md                ← Feature spec template (fill before coding)
├── ARCHITECTURE.md        ← System design doc (keep updated)
├── TASKS.md               ← Active sprint tracker (shared memory between sessions)
├── WORKFLOW.md            ← How to use this whole system (read this first)
│
├── .claude/
│   └── commands/
│       ├── new-feature.md ← /new-feature — interview mode → generates SPEC.md
│       ├── fix-issue.md   ← /fix-issue 123 — plan-test-fix loop for GitHub issues
│       ├── pr-review.md   ← /pr-review — full checklist before merge
│       └── tech-debt.md   ← /tech-debt — audit and prioritize cleanup
│
├── skills/
│   ├── karpathy-guidelines/SKILL.md  ← Core behavioral principles
│   ├── typescript-rules/SKILL.md     ← TS standards (strict mode, Zod, naming)
│   ├── testing-patterns/SKILL.md     ← Vitest + Testing Library conventions
│   └── code-review/SKILL.md          ← Review checklist with severity levels
│
└── docs/
    └── adr/
        └── ADR-TEMPLATE.md           ← Architecture Decision Record template
```

---

## Quick Start

### 1. Clone or fork this repo
```bash
git clone https://github.com/YOUR_USERNAME/claude-workflow-kit.git my-project
cd my-project
```

### 2. Edit `CLAUDE.md` — replace the project-specific section
Keep the Karpathy behavioral rules verbatim. Replace everything under
`── PROJECT-SPECIFIC RULES ──` with your own stack, commands, and hard rules.

### 3. Install Claude Code (if you haven't)
```bash
npm install -g @anthropic-ai/claude-code
```

### 4. Start your first session
```bash
claude
```
Then use the interview command to define your first feature:
```
/new-feature [describe what you want to build]
```

---

## The Four Principles (Karpathy)

These live in `CLAUDE.md` and govern all of Claude's behavior:

| Principle | What it fixes |
|-----------|--------------|
| **Think Before Coding** | Silent wrong assumptions, hidden confusion |
| **Simplicity First** | Overengineering, bloated abstractions |
| **Surgical Changes** | Unrelated edits, reformatting, deleted code |
| **Goal-Driven Execution** | Vague tasks with no way to verify "done" |

---

## The Two-Phase Rule

**Never plan and build in the same session.**

```
Session 1: /new-feature → SPEC.md written
Session 2: "Implement against SPEC.md" → code shipped
```

Planning context pollutes implementation. Fresh session = clean execution.

---

## Skill System

Skills in `skills/` are lazy-loaded — Claude only reads a skill's full content
when the task matches its description. This means you can have many skills
without bloating your context window.

To add a new skill:
```bash
mkdir skills/my-skill
# Create SKILL.md with frontmatter + instructions
```

Frontmatter structure:
```yaml
---
name: my-skill
description: >
  One paragraph describing WHEN to use this skill.
  Be specific — this is what Claude matches against.
---
```

---

## Signs the System is Working

- Diffs are small and scoped — only what was asked
- Claude asks clarifying questions *before* implementing
- Code is simple — no unprompted abstractions or extra features
- PRs pass review without surprises
- Each session picks up cleanly from where the last left off

---

## Credits

- Behavioral guidelines: [Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876)
- CLAUDE.md implementation: [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)
- Skill format: [Anthropic Skills documentation](https://docs.claude.com)

---

## License

MIT — fork it, adapt it, make it yours.
