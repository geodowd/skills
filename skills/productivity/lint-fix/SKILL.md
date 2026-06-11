---
name: lint-fix
description: >
  Run yarn lint, fix any issues found, then re-run until lint passes clean.
  Use when the user wants to lint-fix the project, says "fix lint errors",
  "run lint and fix", "lint the project", or invokes /lint-fix.
---

Run `yarn lint`, fix all reported issues, then re-run until lint exits clean.

## Steps

1. Run `yarn lint` and capture output.
2. If lint passes (exit 0, no errors), report success and stop.
3. If lint reports errors or warnings that need fixing:
   - First try `yarn lint --fix` (or the project's auto-fix equivalent) to apply automatic fixes.
   - For any remaining issues that cannot be auto-fixed, read the reported files and fix them manually using Edit.
   - Do not guess at fixes — read each flagged file and line before editing.
4. After all fixes are applied, run `yarn lint` again.
5. Repeat from step 2 until lint is clean, or until you hit 5 iterations without progress (report the stuck issues and stop).

## Rules

- Fix only what lint reports. Do not clean up adjacent unrelated code.
- Match existing code style exactly — the goal is green lint, not prettier code.
- If a rule violation requires a large refactor to fix correctly, report it to the user rather than attempting a risky automated fix.
- If the same errors persist after two consecutive fix attempts, stop and report them — do not loop endlessly.
- Report a summary at the end: how many issues were fixed, how many iterations were needed, and any issues that could not be auto-resolved.

## Common fix strategies

- `yarn lint --fix` handles most ESLint auto-fixable rules (spacing, semicolons, quotes, unused imports flagged as fixable).
- For TypeScript type errors surfaced by lint, read the file and fix the type at the source.
- For import order violations, reorder imports in the file directly.
- For `no-unused-vars` that are not auto-fixed, remove the unused declaration if safe, or prefix with `_` if it is a required parameter signature.
