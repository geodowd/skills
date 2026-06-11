---
name: precommit-fix
description: >
  Run pre-commit hooks on all files, fix any issues found, then re-run until
  all hooks pass clean. Use when the user wants to fix pre-commit issues, says
  "fix pre-commit errors", "run pre-commit and fix", or invokes /precommit-fix.
---

Run `pre-commit run --all-files`, fix all reported issues, then re-run until all hooks pass.

## Steps

1. Run `pre-commit run --all-files` and capture output.
2. If all hooks pass, report success and stop.
3. If any hooks fail:
   - Many hooks (black, isort, autoflake, ruff --fix) auto-modify files on first run. Re-run `pre-commit run --all-files` immediately after — auto-modified files often pass on the second run without manual intervention.
   - For hooks that report errors but do NOT auto-fix (flake8, mypy, pylint, bandit), read each flagged file and line, then fix manually using Edit.
   - Do not guess at fixes — read the exact file and line reported before editing.
4. After all fixes are applied, run `pre-commit run --all-files` again.
5. Repeat from step 2 until all hooks pass, or until 5 iterations with no progress (report stuck issues and stop).

## Hook-specific strategies

- **black / ruff format**: auto-fixes on first fail — just re-run.
- **isort**: auto-fixes on first fail — just re-run.
- **ruff** (lint mode): run `ruff check --fix .` then re-run pre-commit.
- **flake8**: read the flagged line and fix the specific violation (unused import, line too long, etc.). For line-length, prefer refactoring the line over adding `# noqa`.
- **mypy**: read the type error, fix the type annotation or add a narrowing check at the source. Only use `# type: ignore` as a last resort for third-party stubs.
- **bandit**: fix the security issue at the source. Only use `# nosec` if the finding is a confirmed false positive — explain why in a comment.
- **trailing-whitespace / end-of-file-fixer / mixed-line-ending**: auto-fix — just re-run.

## Rules

- Fix only what pre-commit reports. Do not clean up adjacent unrelated code.
- Match existing code style — the goal is green hooks, not reformatted code.
- If a hook failure requires a large refactor to fix safely, report it to the user instead of attempting a risky automated fix.
- If the same hook keeps failing after two consecutive fix attempts with no change in output, stop and report — do not loop endlessly.
- Report a summary at the end: which hooks failed, how many files were fixed, how many iterations were needed, and any issues that could not be resolved.
