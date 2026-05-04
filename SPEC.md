# SPEC.md — Feature Specification

> **How to use:** Before writing any code, fill out this document.
> Use Claude's interview mode to generate it:
> *"I want to build [X]. Interview me using AskUserQuestion. Ask about implementation, UX, edge cases, and tradeoffs. Then write a complete spec here."*
> Once complete, start a **fresh session** to execute against it.

---

## Feature Name
<!-- e.g. "User Authentication with Google OAuth" -->

## Status
- [ ] Draft
- [ ] In Review
- [ ] Approved
- [ ] In Progress
- [ ] Done

## Problem Statement
<!-- What user problem does this solve? Why does it need to exist? -->

## Goals
<!-- What does success look like? Be specific. -->
- 
- 
- 

## Non-Goals
<!-- What is explicitly out of scope? Prevents scope creep. -->
- 
- 

---

## User Stories

| As a... | I want to... | So that... |
|---------|-------------|------------|
|         |             |            |
|         |             |            |

---

## Functional Requirements

### Core Behavior
<!-- The must-have functionality. Number each requirement. -->
1. 
2. 
3. 

### Edge Cases
<!-- What happens at the boundaries? What can go wrong? -->
- 
- 

### Error States
<!-- How should the system behave when things fail? -->
- 
- 

---

## Technical Design

### Data Model
<!-- What data structures / DB tables are needed? -->
```
// Example Prisma model
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  createdAt DateTime @default(now())
}
```

### API Endpoints
<!-- List any new routes needed -->
| Method | Path | Description | Auth |
|--------|------|-------------|------|
|        |      |             |      |

### Component Tree
<!-- For UI features: sketch the component hierarchy -->
```
Page
└── FeatureContainer
    ├── ComponentA
    └── ComponentB
```

---

## Acceptance Criteria
<!-- Concrete, testable. Claude uses these as the success criteria loop. -->

```
Given [context]
When  [action]
Then  [expected outcome]
```

1. Given an unauthenticated user, when they visit `/dashboard`, then they are redirected to `/login`
2. 
3. 

---

## Open Questions
<!-- Things not yet decided. Resolve before implementation starts. -->
- [ ] 
- [ ] 

## Dependencies
<!-- Other features, external services, or PRs this depends on -->
- 

---

*Last updated:*
*Author:*
