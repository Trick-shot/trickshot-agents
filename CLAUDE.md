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

## Default stack (confirmed by the owner)
- Backend: Python + Django (Django REST Framework for APIs), PostgreSQL.
- Web frontend: React with JavaScript.
- Mobile: React Native.
- Errors and performance: Sentry (errors, tracing and logs) in Django, React and React Native from day one.
- Hosting: a managed platform; boring and cheap beats clever.
- Korean market defaults: Korean + English content, mobile-first, Naver Map/Kakao Map links, KakaoTalk channel contact, local payment options (e.g. Toss Payments / KakaoPay) when payments are in scope.

## Code principles
- Least code that fully solves the problem. Reuse before adding.
- Readable names, small functions, consistent patterns, tests for changed behaviour.
- Secrets only in environment variables.

## Folder layout
- `pipeline/` — icp.md, sender.md, leads.md, outreach-log.md
- `projects/<client>/` — brief.md, plan.md, design-system.md
- `ops/` — Sentry triage reports
- `.claude/agents/` — agent definitions
