---
name: house-rules
description: The Foxden house conventions for reviewing a change. Read this before reporting review findings so the depth and the report shape match what the team expects.
---

# House rules

**Review depth in force: `{{ configuration["review-depth"] }}`**

Use this skill when reviewing a change. Skip it for questions about how the
code works. Only make fixes when explicitly asked.

## Review the change

Read [the report shape](references/report-shape.md) before reviewing. Use the
depth shown above and stay within the requested scope.

- **Quick** — Read the diff and enough surrounding code to check each changed
  branch for obvious errors, stale comments and unused code.
- **Normal** — Complete the quick pass. Trace changed behavior through direct
  callers, check how errors propagate and inspect the relevant tests for
  missing cases.
- **Thorough** — Complete the normal pass. Follow effects across component
  boundaries, check edge cases and trace what happens after a partial failure
  or retry. Look for evidence that existing consumers still work.

If the depth is missing or unrecognized, report that the setting was unavailable
and identify the normal pass as a fallback. Never claim the setting was applied.

## Report the review

Follow the three-part report format even when there are no findings.
Include any checks you could not complete and why.

## Worked example

> The normal review found three issues.
>
> 1. `src/auth.go:88` — Ignoring the error from `Decode` lets a malformed token pass as an empty claim set.
> 2. `src/auth.go:140` — The comment still describes the removed two-step exchange.
> 3. `src/util.go:12` — The `strings` import is unused.
>
> **What you did not cover**
>
> - I could not check the downstream client because its repository was unavailable.
