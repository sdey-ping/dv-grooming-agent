# DaVinci Jira Grooming Agent

An AI-powered pipeline that takes your rough epic idea and produces a fully groomed, engineering-ready Jira epic — with acceptance criteria, open questions, risk register, QA/performance requirements, and all linked documentation and UX tickets — in one shot.

Built for DaVinci PMs to speed up quarterly planning grooming.

---

## What it produces

From a few sentences of rough input, the pipeline creates:

| Output | Description |
|---|---|
| **Jira Epic (DV project)** | Fully structured with overview, scope, 14 AC, engineering open questions, QA requirements, performance requirements, risk register |
| **DOCS ticket — Developer Doc** | Consolidated: setup guide + auth reference + tool reference + migration guide + architecture |
| **DOCS ticket — Release Note** | GA announcement with breaking changes and links |
| **DOCS ticket — Troubleshooting Guide** | Auth errors, tool call failures, client-specific quirks (created only if relevant) |
| **UX ticket (UX project)** | Single consolidated ticket covering all UX surfaces (created only if UI work is genuinely needed) |

All tickets are labeled `dv-grooming-agent` and linked to the epic.

---

## Prerequisites

You need **Claude Code** running with the **Atlassian MCP** connected to `pingidentity.atlassian.net`.

If you don't have this set up yet, ask Saparja Dey (sdey@pingidentity.com).

---

## How to use it

### Step 1 — Clone the repository to your machine

If you haven't done this before: cloning downloads a copy of this repository from GitHub onto your computer so you can use it locally.

Open a terminal (on Mac: press `Cmd + Space`, type `Terminal`, press Enter) and run:

```
git clone https://github.com/sdey_pingcorp/dv-grooming-agent.git
```

This creates a folder called `dv-grooming-agent` wherever your terminal is currently pointing. If you want it in a specific place, `cd` into that folder first. For example, to put it in your home folder:

```
cd ~
git clone https://github.com/sdey_pingcorp/dv-grooming-agent.git
```

> **Already cloned it before?** Just pull the latest changes instead:
> ```
> cd dv-grooming-agent
> git pull
> ```

### Step 2 — Open Claude Code in the repo folder

Navigate into the folder you just cloned and launch Claude Code:

```
cd dv-grooming-agent
claude
```

If you cloned it somewhere other than your home folder, adjust the path accordingly — for example `cd ~/Documents/dv-grooming-agent` if you cloned it into Documents.

Claude will automatically read `CLAUDE.md` and know all the pipeline rules.

### Step 3 — Paste your epic input into the chat

Copy the template below into the Claude Code chat and fill in the fields. You don't need to edit any files — Claude writes the working input file automatically.

```
## Epic Title
Migrate DaVinci MCP Server from Local to Remote (Hosted) MCP

## Context
The DaVinci MCP Servers are currently local MCP Servers. We want to move that
to Hosted/Remote MCP Server mode so that no separate infra setup is required.
Goal is to have the DaVinci MCP Server hosted in PingOne's Infra. All existing
read-only tools should be available. Authentication should be secure.

## Jira Project
DV

## Known Dependencies
DV-23363 (spike on hosting options)
```

The template is also available in `inputs/epic_input.sample.md` for reference.

**You don't need to be detailed or polished.** The pipeline is designed to work from rough notes. The more context you give, the better the output — but a few sentences is enough to start.

### Step 4 — Run the pipeline

After pasting your input, type:

```
/groom
```

That's it. Claude runs all 11 agents, creates all the Jira tickets, and gives you a summary with links at the end.

---

## Available commands

| Command | What it does |
|---|---|
| `/groom` | Full pipeline — structures your input, creates the epic and all linked tickets |
| `/dry-run` | Preview only — shows you the fully groomed epic description without creating any Jira tickets |
| `/update-epic DV-XXXXX` | Refresh an existing epic — re-runs the review agents and updates AC, open questions, QA, performance, and risks in place, without creating duplicate tickets |

### When to use each

- **Starting a new epic?** → `/groom`
- **Not sure if the epic is ready to go into Jira yet?** → `/dry-run` first, then `/groom` when it looks right
- **Scope changed after grooming, or engineering pushed back?** → `/update-epic DV-XXXXX`

---

## What happens under the hood

The pipeline runs 11 agents in a specific order:

```
Input
  └─ Agent 1: Prompt Creator        ← structures your rough notes
  └─ Agent 2: Jira Creator          ← creates the epic in Jira

Then in parallel:
  ├─ Agent 3: Engineer Review       ← surfaces technical gaps + open questions
  ├─ Agent 4: QA Review             ← functional, security, parity test requirements
  ├─ Agent 5: Performance Review    ← latency, load, soak, quota test requirements
  ├─ Agent 6: Acceptance Criteria   ← 14 Given/When/Then criteria
  └─ Agent 7: Risk Agent            ← security, privacy, availability, supply chain risks

  └─ Agent 8: PM Agent              ← consolidates all outputs, updates the epic

Then in parallel:
  ├─ Agent 9: Documentation Agent   ← creates max 3 DOCS tickets
  └─ Agent 10: UX Agent             ← creates max 1 UX ticket (if needed)

  └─ Agent 11: Finalization         ← labels, links, priority, summary
```

Total runtime: approximately 5–10 minutes.

---

## Input guide — what makes a good input

| Field | Required? | Tips |
|---|---|---|
| **Epic Title** | Yes | One line, clear verb + noun. "Migrate X to Y", "Add X to Z". |
| **Context** | Yes | What is it, why are we doing it, what constraints exist. Rough is fine. |
| **Jira Project** | Yes | Usually `DV`. |
| **Known Dependencies** | Recommended | Any spike tickets, related epics, or Confluence pages. Copy the ticket key (e.g. `DV-23363`) or full URL. |

You can also add any of the following to your pasted input:

| Optional addition | Example |
|---|---|
| **What to skip** | "Skip UX agent" or "Skip troubleshooting doc" |
| **Notes for PM Agent** | "Auth mechanism is confirmed OAuth PKCE — do not open this as a question." |

---

## Rules the pipeline follows automatically

You don't need to remind Claude of these — they're encoded in `CLAUDE.md`:

- **`dv-grooming-agent` label** is added to every ticket created, in every project
- **QA and Performance Testing** are always separate sections (different teams own them)
- **Max 1 UX ticket** per epic — all UX surfaces consolidated into one description
- **Max 3 DOCS tickets** — 1 consolidated dev doc + 1 release note + 1 troubleshooting (only if relevant)
- **DOCS project fields** — correct `components` and `Document Type` set automatically

---

## Customizing for your epic

### Skip an agent
Include this in your pasted input:
```
Skip UX agent
Skip troubleshooting doc
```

### Change the Jira project
Set `## Jira Project` to any project key in your pasted input. The pipeline will create the epic there.

### Lock in decisions before the agents run
Add a "Notes for PM Agent" section to your pasted input to pre-answer questions or prevent the agents from re-opening decisions you've already made:
```
## Notes for PM Agent
- Hosting platform is confirmed as Helix — do not list this as an open question
- This epic has no UI surface — skip UX agent
- Release note is not needed for this quarter
```

---

## Folder structure

```
dv-grooming-agent/
├── README.md                    ← you are here
├── CLAUDE.md                    ← pipeline rules (read by Claude automatically)
├── .claude/
│   └── commands/
│       ├── groom.md             ← /groom slash command
│       ├── dry-run.md           ← /dry-run slash command
│       └── update-epic.md       ← /update-epic slash command
├── inputs/
│   └── epic_input.sample.md     ← template to copy into your chat (never edited by the pipeline)
├── agents/
│   ├── 01_prompt_creator.md     ← agent instructions
│   ├── 02_jira_creator.md
│   ├── 03_engineer_review.md
│   ├── 04_qa_review.md
│   ├── 05_performance_review.md
│   ├── 06_acceptance_criteria.md
│   ├── 07_risk.md
│   ├── 08_pm_agent.md
│   ├── 09_docs_agent.md
│   ├── 10_ux_agent.md
│   └── 11_finalization.md
└── outputs/                     ← (optional) save past run summaries here
```

---

## Tips for best results

- **More context = better questions.** The Engineer Review agent asks better questions when it knows about existing architecture, related epics, or constraints.
- **Include spike tickets.** If there's a research spike in progress, add it as a dependency — the pipeline will read it and incorporate its findings.
- **Run early in the quarter.** The pipeline produces a list of open questions that engineering needs to answer. The earlier you have those, the more time you have to get answers before planning sessions.
- **Review the Open Questions section before sending to engineering.** Remove questions you already know the answer to. This makes the handoff cleaner.
- **Save your output.** After each run, copy the Claude summary into `outputs/YYYY-QN-epic-name.md` so you have a record of what was generated and when.

---

## Maintained by

Saparja Dey — sdey@pingidentity.com  
DaVinci Product Management
