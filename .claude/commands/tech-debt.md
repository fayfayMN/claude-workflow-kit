# Tech Debt Audit

Scan the codebase for technical debt and generate a prioritized report.

## What to look for

### 🔴 High Priority (causes bugs or blocks features)
- TypeScript errors or `any` types in critical paths
- Missing input validation on API routes
- No tests on business-critical logic
- TODO/FIXME comments that are blocking

### 🟡 Medium Priority (slows development)
- Duplicated logic that should be extracted
- Overly complex functions (> ~50 lines, doing too many things)
- Inconsistent patterns (e.g. mixing fetch styles)
- Outdated dependencies with known issues

### 🔵 Low Priority (nice to clean up)
- Unused imports, variables, dead code
- Inconsistent naming conventions
- Missing type annotations on exported functions
- Out-of-date comments

## Output format

```markdown
## Tech Debt Report — [date]

### 🔴 High Priority
- [FILE:LINE] [Issue] — [Why it matters] [Estimated fix: S/M/L]

### 🟡 Medium Priority
- [FILE:LINE] [Issue] — [Why it matters] [Estimated fix: S/M/L]

### 🔵 Low Priority
- [FILE:LINE] [Issue] [Estimated fix: S/M/L]

### Summary
Total issues: [N]
Estimated total effort: [hours]
Recommended first fix: [most impactful item]
```

## Rules
- Follow Surgical Changes — only report, don't fix unless asked
- Don't flag things that are intentional design decisions (check ARCHITECTURE.md)
- Prioritize by impact on correctness and development velocity
