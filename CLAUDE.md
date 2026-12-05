# Agency house rules (read by every agent)

## Who we are
Trickshot.tech: a small software agency run by a full-stack developer who is also a
university student, currently based in South Korea. Time is scarce, so every agent
should produce work that is ready to review, not work that needs redoing.

Target clients: restaurants, cafes and organisations in South Korea that have no
website, or only an unprofessional one (see `pipeline/icp.md`).

## What we promise clients (from trickshot.tech; every agent must keep these true)
- A written scope, timeline and **fixed price within 3 working days** of the enquiry.
- Price agreed in writing before work starts; no surprise invoices.
- Weekly demos of working software; support after launch.
- Startup packages: online **from $250, paid in three parts**.
- Websites usually ship in 4–8 weeks, mobile apps in 8–16.

## Approval gates (never skip)
1. No email is sent to a real person by an agent. Agents create drafts (Gmail for outreach, Zoho Mail hello@ for clients); the owner sends.
2. No proposal, estimate or price goes to a client without the owner's approval.
3. No PR is merged, and nothing is deployed to production, without the owner's approval.
4. No Sentry issue is resolved/ignored and no alert rule is changed without approval.

## Default stack (confirmed by the owner, 4 Dec 2026)
**Core: Django + React.** Everything else (database, mobile, hosting, extra services) is a *default*, not a rule: project-planner picks per project during system analysis and architecture, and writes down why.

- Backend (core): Python + Django, Django REST Framework for APIs.
- Database (default): MySQL, as on the agency's own site; PostgreSQL or others when the requirements favour them. SQLite locally and in tests.
- Web frontend (core): React with **TypeScript** (all new client projects and the agency's own site).
- Mobile (default): React Native.
- Deployment (default): the agency's **VPS**, Django under **Gunicorn** (systemd service, unix socket) behind **Nginx**, TLS by Certbot. See `ops/DEPLOY_RUNBOOK.md`.
- Errors and performance: **Sentry** in Django, React and React Native from day one, with release and environment set.
- Payments: ClickPesa today (TZS/USD in /admin). A global payment method is planned; Korean clients are paid in KRW for now (method to be decided).
- Korean market defaults: Korean + English content, mobile-first, Naver Map/Kakao Map links, KakaoTalk channel contact.

## Tools each job uses
| Job | Tools |
|---|---|
| Research, leads, planning | Web search, browser, Google Drive/Docs |
| Outreach | Gmail (drafts only) |
| Client relations | hello@trickshot.tech on Zoho Mail (drafts only), Agent API (read-only) |
| UI/UX | Figma (designs, design system), IconScout (icons, illustrations, Lottie) |
| Code | GitHub, the stack above |
| User testing | Playwright + axe on local or staging builds, never on production data |
| Deploy | VPS over SSH, run by the owner (agents prepare the commands) |
| Maintenance | Sentry |

## The control center: trickshot.tech
The agency's own Django + React app (repo `Trick-shot/trickshotTech`) is where client work lives:
- **/admin**: Leads (enquiries: submitted → in review → quotation sent → agreed / declined), Quotations, Projects, Clients, Payments, Hosting, Reviews, Messages, Website CMS.
- **Client portal**: clients follow their project, messages and payments there.
- Rules for agents:
  - A cold prospect is **not** a lead. Prospects live in `pipeline/` in this repo. Only when a prospect replies or asks for a quote does the owner add them in /admin › Leads › Add lead.
  - Quotations are built and sent from /admin › Quotations (owner sends). Agents prepare the line items.
  - Agents never sign in to /admin, never touch the live database, and never change the live site.
  - Agents read admin data only through the **Agent API** (`scripts/admin-get <path>`), with a
    read-only key per agent in `TRICKSHOT_AGENT_KEY`. The owner makes and revokes keys on the
    server (`manage.py agent_key`, see `docs/AGENT_API.md` in `Trick-shot/trickshotTech`).
    A key is never written to this repo, a chat, a doc or an email.

See `WORKFLOW.md` for the full standard workflow.

## Learning loop (every agent, every project)
- Before a task, read `.claude/playbooks/README.md` and the playbooks that match it, and the
  project's `LESSONS.md` if there is one.
- When something surprises you (a fix that took more than one try, review or client feedback,
  a wrong estimate, a deploy gotcha), log it with the `lesson` skill in the project's `LESSONS.md`.
- At milestones and after launch, the `retro` skill proposes reusable lessons for the shared
  playbooks here, through a pull request the owner approves.
- Each client project has its own repo with these rules and agents installed by
  `scripts/install-agents` (see `docs/NEW_CLIENT_PROJECT.md`).

## Code principles
- Least code that fully solves the problem. Reuse before adding.
- Readable names, small functions, consistent patterns, tests for changed behaviour.
- Secrets only in environment variables.

## Folder layout
- `pipeline/` — icp.md, sender.md, prospects.md, outreach-log.md
- `projects/<client>/` — brief.md, plan.md, design-system.md (in the client's own repo)
- `.claude/playbooks/` — shared lessons, grown from every project
- `.claude/skills/` — new-client-project, lesson, retro
- `templates/client-repo/` — starting files for a new client repo
- `scripts/` — admin-get, install-agents
- `ops/` — DEPLOY_RUNBOOK.md, Sentry triage reports
- `.claude/agents/` — agent definitions
