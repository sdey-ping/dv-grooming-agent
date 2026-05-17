# /dry-run

Preview the fully groomed epic as it would appear in Jira — without creating any tickets.

## What this does

1. Writes the user's input to `inputs/epic_input.md` (gitignored)
2. Runs Agent 1 (Prompt Creator) to structure the raw input
3. Runs Agents 3–7 in parallel (Engineer Review, QA, Performance, AC, Risk) — using the structured prompt directly, since no Jira epic exists yet
4. Runs Agent 8 (PM Agent) to consolidate all outputs into a single complete epic description
5. Prints the full epic description as it would appear in Jira — formatted markdown, all sections populated

**No Jira calls are made.** Agents 2, 9, 10, and 11 are skipped entirely.

## Expected input

The user must have pasted their epic input in this conversation before invoking `/dry-run`. Same format as `/groom`:

```
## Epic Title
...

## Context
...

## Jira Project
DV

## Known Dependencies
...
```

## Output

Print the complete epic description in a markdown code block, followed by:
- A short list of any blocking open questions surfaced by the Engineer Review agent
- A note indicating which DOCS tickets and UX ticket *would* be created if `/groom` were run

## Rules

- Read all agent instructions from the `agents/` directory before running each agent
- Do not call any Jira MCP tools — this is a read/preview-only run
- Make clear in the output that this is a preview and no tickets were created
- The output should be complete enough that the user can review and decide whether to proceed with `/groom`
