# New Feature — Interview & Spec

Start the spec process for a new feature: $ARGUMENTS

## Instructions

Use the `AskUserQuestion` tool to interview the user about this feature.

Ask about (in this order, but adapt based on answers):
1. The core user problem — who has it, how often, how painful?
2. The simplest version that would be useful
3. What it should NOT do (out of scope)
4. Key user flows — step by step what the user does
5. Edge cases — what happens when things go wrong?
6. Data model implications — what needs to be stored?
7. UI/UX — any specific requirements or constraints?
8. Integration points — what existing parts of the system does this touch?
9. Success criteria — how will we know it's done and working?

## Rules
- Don't ask more than 2 questions at once
- If the user's answer raises a new question, ask it before moving on
- Push back if something sounds overcomplicated for the stated goal
- Keep interviewing until you've covered all 9 areas above

## After the interview

Write a complete spec to `SPEC.md` using the template in that file.

Then say:
> "Spec written to SPEC.md. Start a **fresh Claude Code session** to implement it — paste this to begin: 'Implement the feature described in SPEC.md. Check ARCHITECTURE.md first for design context.'"
