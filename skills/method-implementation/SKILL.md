---
name: method-implementation
description: "Read before writing or changing code, tests, scripts or configuration in any repository."
license: MIT
metadata:
  author: "Smaraputra"
  version: "1.0.0"
---

# Implementation

## Before you edit

- Read the code you are about to change and the code that calls it. Match its naming, structure, error handling and test style.
- Know how the project checks itself: find its test, lint and typecheck commands in its scripts or docs before you change anything.
- For a non-trivial change, say the approach in a few lines and wait for the user when the request leaves a real choice open.
- A new dependency, template, plugin or service needs the adopt-or-build skill and the user's agreement first. Never install one silently.

## While you edit

- Add behaviour test first: write the test, run it, see it fail for the expected reason, then write the code.
- Fix a bug by first reproducing it in a failing test.
- Keep the diff inside the task. No drive-by refactors, renames or reformatting of untouched code.
- Implement fully. No placeholders, TODOs in place of logic, stubbed returns or commented-out code.
- Never weaken a test, add `.skip` or `.only`, or silence a lint or type error to get green. Fix the cause or report it.

## Before you call it done

- Run the tests that cover the change, then the project's lint and typecheck, and read the output.
- For user-facing UI, also check it in a real browser through a browser automation tool such as Playwright, at desktop and phone widths.
- Leave no stray files: no scratch scripts, debug logs or untracked output in the repository.
- Report each check as the command and the last lines of its output. A check you did not run is "not run", never "passed".
