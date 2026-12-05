---
name: method-code-review
description: "Read before reviewing a diff, pull request, plan or design, or before acting on review findings from a worker or another tool."
license: MIT
metadata:
  author: "Smaraputra"
  version: "1.0.0"
---

# Code review

## Finding

- Read the whole change and the code around it: the callers, the tests and any guard that already handles the case.
- A finding needs a trigger: the concrete input, state or sequence that produces the wrong result. Trace it through the code you read. No trigger, no finding.
- Before you report, check the premise. Does the code really take that path? Does a caller, a type or an earlier check already prevent it? About a quarter of past worker review findings rested on a wrong premise.

## Reporting

- Most severe first: correctness and security, then data loss, then behaviour regressions, then maintainability.
- For each finding give `file:line`, what is wrong, the trigger, the code you read, and a label: CONFIRMED when you traced or ran it, PLAUSIBLE when it is reasoning only.
- No style or naming findings unless the user asks for them.
- Say plainly when an area is clean. Never pad a review to look thorough.

## Acting on findings

- Treat findings from workers, other models or tools as leads. Verify each against the code before changing anything.
- Push back with evidence when a finding is wrong. Do not apply a fix you cannot justify.
