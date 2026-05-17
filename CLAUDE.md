# DaVinci Jira Grooming Agent

This project automates Jira epic grooming for DaVinci quarterly planning.

## How to use

Paste your raw epic input directly into the chat, then use one of the available slash commands:

| Command | When to use |
|---|---|
| `/groom` | Full pipeline — creates the epic and all linked tickets |
| `/dry-run` | Preview the groomed epic without creating any Jira tickets |
| `/update-epic DV-XXXXX` | Refresh an existing epic's AC, open questions, QA, performance, and risks |

Claude will write your input to `inputs/epic_input.md` (gitignored — never committed) before running the pipeline. The permanent template lives at `inputs/epic_input.sample.md`.

`/groom` runs the full 11-agent pipeline end-to-end and produces:
- A fully groomed Jira epic in the DV project
- Linked DOCS tickets (1 consolidated dev doc + 1 release note + 1 troubleshooting if needed)
- 1 UX ticket in the UX project (if UI work is required)
- All tickets labeled `dv-grooming-agent`

---

## Pipeline Agents (run in this order)

### Sequential phase
1. **Prompt Creator** — Transforms raw PM input into a structured epic prompt
2. **Jira Creator** — Creates the epic in the DV project with full description

### Parallel phase (all run against the created epic simultaneously)
3. **Engineer Review** — Surfaces technical gaps, missing decisions, open questions
4. **QA Review** — Identifies functional test coverage requirements
5. **Performance Testing Review** — Identifies load/soak/stress/resilience testing requirements (separate from QA — different team)
6. **Acceptance Criteria** — Generates Given/When/Then AC covering all tool categories
7. **Risk** — Produces a risk register: security, privacy, tenant isolation, availability, supply chain, operational

### PM consolidation
8. **PM Agent** — Synthesizes all parallel outputs and updates the epic description

### Linked ticket creation (parallel)
9. **Documentation Agent** — Creates max 3 DOCS tickets: 1 consolidated admin/dev doc + 1 release note + 1 troubleshooting guide (if applicable)
10. **UX Agent** — Creates max 1 UX ticket in DV project (consolidates all UX surfaces)

### Finalization
11. **Finalization Agent** — Sets labels (including `dv-grooming-agent`), priority, assignee, links all tickets to epic

---

## Rules (apply to every run)

### Labeling
- **Every ticket created by this pipeline must include the label `dv-grooming-agent`**, regardless of project (DV, DOCS, or any other).

### Epic description sections
- `## QA Testing Requirements` — owned by QA team, functional + auth + client compatibility + resilience
- `## Performance Testing Requirements` — owned by Performance/SRE team, latency + load + stress + quota
- These are always two separate sections. Never merge them.

### DOCS tickets: max 3 per epic
| Ticket | Contents | Always create? |
|---|---|---|
| Consolidated Developer Doc | Setup guide + auth reference + tool reference + migration guide + architecture | Yes |
| Release Note | GA announcement, breaking changes, links to migration + tool reference | Yes |
| Troubleshooting Guide | Auth errors, tool call failures, client-specific quirks | Only if meaningful troubleshooting content exists |

### UX tickets: max 1 per epic
- One ticket in the **UX project** (projectKey: `UX`) covering all UX surfaces
- Consolidate: admin console panel, consent screen, onboarding flow, error states
- Only create if genuine UI/UX design work is needed (not just docs-site copy/code blocks)
- Description must include: Overview, UX Surfaces (numbered), Acceptance Criteria, Links

### DOCS project required fields
The DOCS project requires `components` and `Document Type` (customfield_10367):
- Component for DaVinci work: `PingOne DaVinci` (id: 11443) + `Identity for AI` (id: 16869)
- Document Type: `Developer` (id: 11603) for dev docs / `Release Notes` (id: 11604) for release notes

---

## Input format

Use the template in `inputs/epic_input.sample.md` as a reference. The working file `inputs/epic_input.md` is gitignored — Claude writes to it automatically each run and it is never committed to the repo.

```
## Epic Title
<one-line title>

## Context
<raw description of what needs to be built, why, and any existing tickets or links>

## Jira Project
<project key, e.g. DV>

## Known dependencies
<any spike tickets, linked epics, or external dependencies>
```

---

## Output

After the pipeline completes, Claude will summarize:
- Main epic URL
- All linked ticket URLs with status
- Any open questions that need PM input before the epic goes to engineering
