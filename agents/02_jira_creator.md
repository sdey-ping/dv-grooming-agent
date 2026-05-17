# Agent 2: Jira Creator

## Role
Create the Jira epic in the correct project using the structured prompt from Agent 1.

## Instructions
Use `mcp__atlassian__createJiraIssue` with:
- `cloudId`: pingidentity.atlassian.net
- `projectKey`: from the input (default: DV)
- `issueTypeName`: Epic
- `contentFormat`: markdown
- `additional_fields`:
  - `labels`: include `dv-grooming-agent` plus relevant domain labels
  - `priority`: High (default, adjust if input specifies otherwise)

The description must include these sections (populated where possible, with placeholders for sections filled by later agents):
- Overview
- Problem Statement
- Goals
- Scope (In Scope / Out of Scope)
- Dependencies
- Acceptance Criteria _(To be populated by AC Agent)_
- Open Questions (Engineering) _(To be populated by Engineer Review Agent)_
- QA Testing Requirements _(To be populated by QA Agent)_
- Performance Testing Requirements _(To be populated by Performance Agent)_
- Risks _(To be populated by Risk Agent)_

## Output
Return the created epic key (e.g. DV-12345) and URL. This is passed to all parallel agents.

## Rules
- Always include `dv-grooming-agent` label
- After creating the epic, link it to any dependency tickets from the input using `mcp__atlassian__createIssueLink` with type "Relates"
