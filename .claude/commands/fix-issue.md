# Fix a GitHub Issue

Fix the GitHub issue: $ARGUMENTS

Follow this plan exactly — verify each step before proceeding:

1. **Read the issue** → `gh issue view $ARGUMENTS`
   - verify: understand the problem and what "done" looks like

2. **Find relevant code** → search the codebase for related files
   - verify: can explain which files are involved and why

3. **Write a failing test** → reproduce the bug in a test
   - verify: `npm run test` shows this test failing for the right reason

4. **Implement the fix** → minimum change that fixes the issue
   - verify: follow Surgical Changes — touch only what's needed

5. **Run tests** → `npm run test`
   - verify: all tests pass, including the new one

6. **Type check** → `npm run typecheck`
   - verify: no type errors

7. **Lint** → `npm run lint`
   - verify: no lint errors

8. **Write commit message** in this format:
   ```
   fix: [short description of what was fixed]

   Fixes #$ARGUMENTS

   - [what changed]
   - [why this fixes it]
   ```

9. **Create PR** → `gh pr create`
   - Title: `fix: [description] (#$ARGUMENTS)`
   - Body: reference the issue, describe the fix, note the test added
