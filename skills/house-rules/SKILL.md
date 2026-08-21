---
name: house-rules
description: The Foxden house conventions for reviewing a change. Read this before reporting review findings so the depth and the report shape match what the team expects.
---

# House rules

**Review depth in force: `{{ configuration["review-depth"] }}`**

If that line reads `normal`, `quick`, or `thorough`, the setting reached this skill body. If it
reads `0` or is empty, it did not — say so in your report.

## Entry check

Use this skill when you are about to report review findings on a change. Skip it when you are
only answering a question about the code.

## Steps

1. Read [the report shape](references/report-shape.md) and follow it exactly.
2. State the review depth from the line above in your first sentence, so the reader knows
   which pass they got.
3. List findings most-severe first. Each one names a file and a line.
4. Stop after the list. Do not fix anything unless you were asked to.

## Worked example

> Depth: normal. Three findings.
> 1. `src/auth.go:88` — the error from `Decode` is dropped, so a malformed token reads as an
>    empty claim set rather than a rejection.
> 2. `src/auth.go:140` — comment describes the old two-step exchange.
> 3. `src/util.go:12` — `strings` imported, never used.

## Report back

The depth in force, the finding count, and any file you could not read.
