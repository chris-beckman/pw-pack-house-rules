# House Rules

House Rules is a Painted Wolf Code extension pack for reviewing changes.
Its [house-rules skill](skills/house-rules/SKILL.md) uses the selected review
depth and a [shared report format](skills/house-rules/references/report-shape.md)
to explain what it found and what it skipped.

| Review depth | What the reviewer checks |
| --- | --- |
| Quick | The diff and surrounding code for visible mistakes |
| Normal (default) | Quick checks plus affected callers, error handling and relevant tests |
| Thorough | Normal checks plus downstream effects, boundary cases and recovery paths |

## Check that a setting reaches the skill

1. With `foxden/house-rules` enabled, open **Settings → Extensions → Settings**.
2. Under `foxden/house-rules`, choose a different value for `review-depth`
   and select **Save settings**.
3. Ask the agent to read `house-rules` again and quote the review depth in force.
   Compare the result with the value you selected.
