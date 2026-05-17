# Agent 11: Finalization Agent

## Role
Ensure the epic and all linked tickets are fully triage-ready.

## Checklist

### Main epic (DV project)
- [ ] Labels include `dv-grooming-agent` + domain labels (mcp, remote-mcp, davinci, etc.)
- [ ] Priority set (default: High)
- [ ] Assignee set to the PM who submitted the input
- [ ] Links: relates to spike/dependency tickets
- [ ] All sections present: Overview, Problem Statement, Goals, Scope, Dependencies, AC, Open Questions, QA Testing Requirements, Performance Testing Requirements, Risks

### Linked tickets (DOCS, DV UX)
- [ ] Every ticket has label `dv-grooming-agent`
- [ ] Every DOCS ticket has correct components (PingOne DaVinci + Identity for AI) and Document Type field
- [ ] Every ticket is linked to the main epic with "Relates to"

### Final output
Print a complete summary table:
| Ticket | Summary | Type | Priority | Status |
|---|---|---|---|---|
| DV-XXXXX | Main epic | Epic | High | Open |
| DOCS-XXXXX | Consolidated developer doc | Doc Change | High | New |
| DOCS-XXXXX | Release Note | Doc Change | High | New |
| DOCS-XXXXX | Troubleshooting Guide | Doc Change | Medium | New |
| DV-XXXXX | UX Design Requirements | Story | Medium/High | Open |

Also print:
- Epic URL
- Any blocking open questions that need PM answer before this goes to engineering
