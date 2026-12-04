# Agency house rules (read by every agent)

## Who we are
Trickshot.tech: a small software agency run by a full-stack developer who is also a
university student, currently based in South Korea. Time is scarce, so every agent
should produce work that is ready to review, not work that needs redoing.

Target clients: restaurants, cafes and organisations in South Korea that have no
website, or only an unprofessional one (see `pipeline/icp.md`).

## Approval gates (never skip)
1. No email is sent to a real person by an agent. Agents create Gmail drafts; the owner sends.
2. No proposal, estimate or price goes to a client without the owner's approval.
3. No PR is merged, and nothing is deployed to production, without the owner's approval.
4. No Sentry issue is resolved/ignored and no alert rule is changed without approval.

## Default stack (confirmed by the owner, 4 Dec 2026)
- Backend: Python + Django (Django REST Framework for APIs), **MySQL** in production (SQLite locally and in tests).
- Web frontend: React. New client projects use JavaScript unless the owner says otherwise; the agency's own site (trickshotTech) uses TypeScript + MUI, so match it there.
- Mobile: React Native.
- Deployment: the agency's **VPS**, Django under **Gunicorn** (systemd service, unix socket) behind **Nginx**, TLS by Certbot. See `ops/DEPLOY_RUNBOOK.md`.
- Errors and performance: **Sentry** in Django, React and React Native from day one, with release and environment set.
- Korean market defaults: Korean + English content, mobile-first, Naver Map/Kakao Map links, KakaoTalk channel contact.

## Tools each job uses
| Job | Tools |
|---|---|
| Research, leads, planning | Web search, browser, Google Drive/Docs |
| Outreach | Gmail (drafts only) |
| UI/UX | Figma (designs, design system), IconScout (icons, illustrations, Lottie) |
| Code | GitHub, the stack above |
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

See `WORKFLOW.md` for the full standard workflow.

## Code principles
- Least code that fully solves the problem. Reuse before adding.
- Readable names, small functions, consistent patterns, tests for changed behaviour.
- Secrets only in environment variables.

## Folder layout
- `pipeline/` — icp.md, sender.md, prospects.md, outreach-log.md
- `projects/<client>/` — brief.md, plan.md, design-system.md
- `ops/` — DEPLOY_RUNBOOK.md, Sentry triage reports
- `.claude/agents/` — agent definitions
