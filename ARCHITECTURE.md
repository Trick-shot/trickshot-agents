# Agency agent system: architecture (draft v1)

A small team of Claude Code subagents that covers the agency's pipeline from
finding a client to keeping their software running. You stay the decision-maker;
the agents do the legwork and stop at clearly marked approval gates.

## The pipeline

```
 FIND & WIN            PLAN                 BUILD                                        RUN
 ───────────           ─────                ─────                                        ───
 lead-scout ──► outreach-writer ──► project-planner ──► ux-designer ──► engineer ──► code-reviewer ──► user-tester ──► ops-maintainer
     │               │  [GATE 1]           │  [GATE 2]       │ [GATE 3]      │            │ [GATE 4]          │               │ [GATE 5]
     ▼               ▼                     ▼                 ▼               ▼            ▼                   ▼               ▼
  prospects.md      Gmail DRAFTS only     proposal + spec    design system   code on a    review notes     persona tests,  Sentry triage,
  (scored)      (you press send)      + architecture     + screens       branch + PR  on the PR        findings + e2e  fix PRs, deploy
```

## Roster

| Agent | Job | Tools / connectors | Output |
|---|---|---|---|
| **lead-scout** | Finds businesses with a visible software problem that fits the agency (outdated site, no booking system, manual processes). Scores each lead and records *why* it is a fit. | Web search, browser (read-only) | `pipeline/prospects.md` |
| **outreach-writer** | Writes a short, specific first email per lead that names their actual problem and one concrete idea. Never generic. | Gmail **drafts only** | Gmail drafts + `pipeline/outreach-log.md` |
| **project-planner** | Turns a client brief into a feasibility study, system analysis (users, requirements, data), architecture, estimate, and risks. | Web search, Notion/Docs (optional), FigJam diagrams | `projects/<client>/plan.md` |
| **ux-designer** | Designs from the user's problem outward in 7 stages: UX research and competitor teardown, define, sitemap and flows with every "what if" state, wireframes (owner checkpoint), then a small token-based design system and screens, self-review, handoff. Explicit anti-"AI look" rules. | Figma, IconScout | `ux/` stage docs + Figma file + `design-system.md` |
| **engineer** | Implements the plan and design with small, readable, tested code. Follows the house rules in `CLAUDE.md`. | Code tools, GitHub | Branch + draft PR |
| **code-reviewer** | Reviews every PR for correctness, security, needless code, and maintainability before you see it. Read-only. | Code tools (read-only) | Review notes |
| **user-tester** | Builds personas from the plan and simulates those users end to end in a browser (phone sizes, Korean/English, slow network, keyboard and screen reader): UX, usability, functional correctness, error handling, accessibility. Reports findings with severity and repro steps; turns passing journeys into Playwright tests. Local or staging only. | Code tools, Playwright, axe | `qa/report-<date>.md` + e2e PR |
| **client-relations** | Reads client messages, feedback and reviews (work mailbox + Agent API) and drafts replies in the client's language. Flags scope, money and date questions for you. | Zoho Mail (hello@) **drafts only**, Agent API (read-only) | Zoho drafts + `reply-drafts.md` |
| **ops-maintainer** | Watches Sentry, groups and prioritises errors, finds root cause, opens a fix PR with a test, and handles deploy checklists. | Sentry, GitHub | Triage report + fix PRs |

## Approval gates (you, every time)

1. **Before any email or message reaches a real prospect or client.** Agents only create *drafts*. You read and press send. (Hard rule; the agents have no send tool.)
2. **Before a proposal or estimate goes to a client.**
3. **Before design is handed to engineering.**
4. **Before merging any PR.**
5. **Before any production deploy, rollback, or Sentry change** (resolving/ignoring issues, alert rules).

## Handoffs

Each agent writes a file the next one reads, so work survives between sessions
and you can edit anything in between:

`prospects.md → outreach-log.md → plan.md → design-system.md + Figma → PR → qa/report → Sentry triage report`

## How you'd run it (once installed in a repo)

- Ask in plain words: *"Use lead-scout to find 10 restaurants in Hongdae without a website."*
- Or chain: *"Run project-planner on projects/acme/brief.md, then ux-designer on the result."*
- Later, scheduled routines (only after you approve each): weekly lead search, daily Sentry triage.

## Decided
- Agency: Trickshot.tech, owner based in South Korea. Control center: trickshot.tech (/admin + client portal).
- Clients: restaurants and organisations without a (professional) site. See `pipeline/icp.md`.
- Stack: core is Django + React (TypeScript); database, mobile and hosting chosen per project in planning (defaults: MySQL, React Native, VPS). VPS with Gunicorn + Nginx. Sentry everywhere.
- Design: Figma + IconScout.
- Files live in this repo; clients, quotations, money and project status live in /admin.

## Still open
- Which city/area in Korea to search first (Korea only for now).
- A global payment method, and how Korean clients pay.
- Outreach channel mix, given Korea's consent rules for advertising email.
