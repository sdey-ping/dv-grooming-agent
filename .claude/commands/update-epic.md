# /update-epic

Re-groom an existing Jira epic in place — refresh its AC, open questions, QA requirements, performance requirements, and risks without creating duplicate tickets.

## Usage

```
/update-epic DV-XXXXX
```

The epic key is required. Optionally, the user can include updated context or new decisions to incorporate:

```
/update-epic DV-XXXXX
Scope has changed: UI Studio Objects are now out of scope.
Auth mechanism is confirmed as OAuth PKCE — remove from open questions.
```

## What this does

1. Reads the current epic description from Jira using the provided key
2. Runs Agents 3–7 in parallel against the current epic content (Engineer Review, QA, Performance, AC, Risk) — incorporating any updated context the user provided
3. Runs Agent 8 (PM Agent) to synthesize the refreshed outputs and update the epic description in place
4. Does NOT re-run Agent 1 (Prompt Creator), Agent 2 (Jira Creator), Agent 9 (Docs), Agent 10 (UX), or Agent 11 (Finalization) — existing tickets are not duplicated or modified

## Rules

- Read all relevant agent instructions from the `agents/` directory before running each agent
- The epic description update must be a complete replacement (single `editJiraIssue` call) — not a partial patch
- Preserve all sections that are not being refreshed (Overview, Problem Statement, Goals, Scope, Dependencies) exactly as they are in the current epic
- Only update: Acceptance Criteria, Open Questions (Engineering), QA Testing Requirements, Performance Testing Requirements, Risks
- If the user provided scope changes or new decisions in their message, incorporate them before running the parallel agents
- At the end, print a short summary: what changed and any new blocking questions
