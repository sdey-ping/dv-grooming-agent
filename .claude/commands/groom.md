# /groom

Run the full 11-agent grooming pipeline against the epic input provided in this conversation.

## What this does

1. Writes the user's input to `inputs/epic_input.md` (gitignored)
2. Runs Agent 1 (Prompt Creator) to structure the raw input
3. Runs Agent 2 (Jira Creator) to create the epic in Jira
4. Runs Agents 3–7 in parallel (Engineer Review, QA, Performance, AC, Risk)
5. Runs Agent 8 (PM Agent) to consolidate all outputs and update the epic
6. Runs Agents 9–10 in parallel (Docs, UX)
7. Runs Agent 11 (Finalization) to set labels, links, and print the summary

## Expected input

The user must have pasted their epic input in this conversation before invoking `/groom`. The input should follow the format in `inputs/epic_input.sample.md`:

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

## Rules

- Read all agent instructions from the `agents/` directory before running each agent
- Follow the exact pipeline order defined in `CLAUDE.md`
- Every ticket created must have the `dv-grooming-agent` label
- Do not skip any agents unless the user explicitly asked to skip one in their input
- At the end, print the full summary table from Agent 11 and list any blocking open questions
