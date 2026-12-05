# Starting a new client project

You found a client (yourself, or through the agents). Here is how to run their project with
the agents, and how the agents get better with every project.

## The idea in one paragraph
This repo (trickshot-agents) is the agency's **headquarters**: the agents, the house rules,
and the shared **playbooks** (lessons from past projects). Every client gets **their own private
repo**. A script copies the agents, rules and playbooks into it, so when you open that repo in
Claude Code, the planner, designer, engineer, reviewer, user tester, ops and client-relations agents are all
there and already know how the agency works. While they work, they write down lessons. At the
end, the good lessons travel back to headquarters through a pull request you approve, and from
there into every other client repo.

```
          trickshot-agents (headquarters)
          agents · rules · playbooks
             │  install            ▲  retro PR (you merge)
             ▼                     │
     cafe-haneul-web repo ──── LESSONS.md
```

## When to start
When a prospect replies or asks for a quote, and you add them in /admin › Leads. The plan and
quotation are the first work in the new repo. If they decline, archive the repo; its lessons
still count.

## Step by step

### 1. Make the repo and install the agents
**In a Claude Code project on claude.ai (like this one)**, with trickshot-agents in the project:
> "New client: Cafe Haneul in Sokcho, wants a bilingual website with a menu and map.
> Set up their project."

Claude uses the `new-client-project` skill: it creates a private repo (for example
`cafe-haneul-web`), installs the agents, fills in the brief from what you said, and opens a
draft PR. Then add the new repo to the project (Project settings › Repositories) so later
threads can work in it. You can also make a separate Claude Code project per client, with both
the client repo and trickshot-agents in it; that keeps each client's threads apart.

**On your computer**, with both repos cloned side by side:
```
cd trickshot-agents
scripts/install-agents ../cafe-haneul-web cafe-haneul
```

The client repo now has:
```
CLAUDE.md                 project rules (imports the agency rules)
LESSONS.md                what this project learns
projects/cafe-haneul/     brief, links, client log (plan, quotation, design come later)
.claude/agents/           the seven project agents
.claude/skills/           lesson, retro
.claude/playbooks/        shared lessons from past projects
.claude/AGENCY.md         house rules (a copy; edit them in trickshot-agents)
```

### 2. Work through the stages, in the client repo
Ask in plain words. Each step stops at your approval gate.

| You say | What happens | You approve |
|---|---|---|
| "Run project-planner on projects/cafe-haneul/brief.md" | Plan + quotation line items | Plan, then you send the quote from /admin |
| "Use ux-designer on the plan" | Flows, design system, Figma screens | Design |
| "Use engineer to build the menu page" | Branch + draft PR with tests | — |
| "Use code-reviewer on the PR" | Review notes | **You merge** |
| "Use user-tester on the booking flow" | Personas, findings report, e2e tests PR | What gets fixed before the demo |
| "Use ops-maintainer to prepare the deploy" | Checklist + exact commands | **You run the deploy** |
| "Use client-relations to draft replies to Cafe Haneul" | Drafts in hello@ | **You send** |
| "Use ops-maintainer to triage Sentry" | Triage report, fix PRs | **You merge** |

Lead finding and outreach stay here in trickshot-agents.

### 3. How the agents learn
- **During the project:** when something surprises an agent (a bug that took two tries, a
  review comment, client feedback, a deploy gotcha), it adds a lesson to `LESSONS.md` with the
  `lesson` skill. You can too: "/lesson the client wants prices without VAT shown".
- **Before every task**, agents read the playbooks and `LESSONS.md`, so a lesson is used from
  the next task on.
- **At a milestone and at launch**, say "/retro". It sorts the lessons into "only this client"
  and "useful everywhere", and opens a pull request in trickshot-agents that adds the useful ones
  to `.claude/playbooks/` (or to an agent's instructions). Nothing changes until you merge it.
- **Spreading it:** after the merge, update other client repos: "Update the agents in
  cafe-haneul-web" (or run `scripts/install-agents` again). Only the shared files change; the
  project's own files are never overwritten.

### 4. Change how an agent works
Edit it here in trickshot-agents (or ask Claude to), merge, then update the client repos. Don't
edit `.claude/agents/` inside a client repo: the next update would overwrite it.

## Good to know
- Agents never email clients, merge, deploy, or touch /admin; those stay with you.
- Promoted lessons never contain client names, prices or personal data.
- `.claude/AGENCY_VERSION` in a client repo shows which version of the agents it has.
