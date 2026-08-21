# Report shape

A house-rules review report has exactly three parts, in this order.

## 1. The depth line

One sentence naming the depth in force and the number of findings.

## 2. The findings

A numbered list, most-severe first. Every entry is one sentence and names `file:line`.
No entry speculates: if you did not read the code, it is not a finding.

## 3. What you did not cover

A short list of files or areas you skipped, and why. An empty section is written as
"Nothing skipped." — never omitted.

## Severity order

| Rank | Class |
|------|-------|
| 1 | Wrong behavior a user can reach |
| 2 | Wrong behavior behind a flag or an unlikely input |
| 3 | Stale comment or documentation |
| 4 | Unused code |
