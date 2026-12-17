# Trickshot.tech standard workflow

Every client job goes through the same stages. Each stage has one owner (an
agent or you), one output, and a gate where you approve before the next stage starts.

| # | Stage | Who | Output | Where it lives | Gate (you) |
|---|---|---|---|---|---|
| 1 | Find prospects | lead-scout | Scored prospects with evidence | `pipeline/prospects.md` | Pick who to contact |
| 2 | First contact | outreach-writer | Gmail drafts, visit scripts, KakaoTalk messages | Gmail drafts, `pipeline/outreach-log.md` | **You send every message** |
| 3 | Lead | you | Prospect replied or enquired | /admin › Leads (Add lead, or the site form) | — |
| 4 | Discovery + plan | project-planner | Feasibility, system analysis, architecture, estimate | `projects/<client>/plan.md` | Approve the plan |
| 5 | Quotation | project-planner → you | Line items ready to paste | /admin › Quotations | **You send the quotation** |
| 6 | Design | ux-designer | UX research, definition, sitemap + flows, wireframes; then design system + screens | `projects/<client>/ux/` + Figma | Agree the wireframes, then approve the design |
| 7 | Build | engineer → code-reviewer | Branch + PR with tests, review notes | Client's GitHub repo | **You merge** |
| 8 | Test as users | user-tester | Personas, journey runs, findings with severity and repro steps; Playwright e2e tests | `projects/<client>/qa/`, e2e PR | Decide what to fix before the demo or deploy |
| 9 | Deploy | ops-maintainer prepares, you run | Deploy checklist + commands | `ops/DEPLOY_RUNBOOK.md`, VPS | **You deploy** |
| 10 | Maintain | ops-maintainer | Sentry triage, fix PRs | `ops/triage-<date>.md`, Sentry | **You merge and deploy fixes** |
| 11 | Retro | `retro` skill | Reusable lessons promoted to `.claude/playbooks/` | Client repo `LESSONS.md` → PR here | **You merge the PR** |
| — | Client care (stages 5–10) | client-relations | Reply drafts to client messages, feedback and reviews | Zoho Mail drafts (hello@), `projects/<client>/reply-drafts.md`, `client-log.md` | **You send every reply** |

S1/S2 findings from stage 8 go back to the engineer (stage 7) and are re-tested before
stage 9. Run user-tester again at each milestone and before every weekly demo.

After stage 5 is agreed, the job continues as a Project in /admin › Projects; the client
follows it in the portal. Agents keep their working files in this repo; /admin stays the
record of truth for clients, money and project status.

## Per-client repo
Once a prospect asks for a quote (stage 3), the client gets their own private repo, set up with
the `new-client-project` skill (see `docs/NEW_CLIENT_PROJECT.md`). It holds the code and this folder:
```
projects/<client-slug>/
  brief.md           what the client asked for, call notes
  plan.md            project-planner output
  quotation.md       line items for /admin › Quotations
  ux/                research.md, definition.md, ia-and-flows.md, wireframes.md,
                     design-system.md (tokens + components, mirrors Figma)
  reply-drafts.md    client-relations drafts for /admin › Messages
  client-log.md      what the client asked and what was drafted
  qa/                user-tester personas, charter, reports and screenshots
  links.md           Figma file, GitHub repo, Sentry project, live URL
  retro-<date>.md    what the retro promoted
```
plus `LESSONS.md` at the repo root.

## Each new client project gets, from day one
- A GitHub repo (private) with this repo's agents, rules, skills and playbooks installed by
  `scripts/install-agents`.
- A Sentry project for backend and frontend, DSN in the server's `.env`.
- Its own systemd service + Nginx site on the VPS (see the runbook).

## Cadence (proposed; nothing is scheduled until you approve it)
- **Weekly**: lead-scout finds 10 prospects; outreach-writer drafts messages for the best 5.
- **Daily**: ops-maintainer triages new Sentry issues across all projects.
- **Daily**: client-relations drafts replies to unanswered client messages.
