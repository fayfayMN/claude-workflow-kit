# PR Review

Review the current branch's changes as a pull request.

## Step 1 — Get the diff
```bash
git diff main...HEAD
```

## Step 2 — Run the code review checklist

Apply the `code-review` skill checklist to every changed file.

For each issue found, output it in this format:
```
[FILE] line [N]
Severity: 🔴 Blocker / 🟡 Should Fix / 🔵 Suggestion / 📝 Nit
Problem: [what is wrong and why]
Fix: [exactly what to change]
```

## Step 3 — Check tests and types
```bash
npm run test
npm run typecheck
npm run lint
```

Report: ✅ pass or ❌ fail with the exact error message.

## Step 4 — Summary

Output a summary block:
```
## Review Summary
Files changed: [N]
Issues found: [N] (🔴 [n] blockers, 🟡 [n] should-fix, 🔵 [n] suggestions)
Tests: [pass/fail]
Typecheck: [pass/fail]
Lint: [pass/fail]

Verdict: [APPROVED / REQUEST CHANGES]
Reason: [one sentence]
```
