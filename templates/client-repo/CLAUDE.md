# {{slug}}: client project

This repo is a Trickshot.tech client project. The agency's house rules, approval gates and
default stack apply here in full:

@.claude/AGENCY.md

## This project
- Client: {{slug}} (full name, contact and status live in trickshot.tech /admin › Projects).
- Project files: `projects/{{slug}}/` (brief, plan, quotation, design system, client log, links).
- Stack decisions for this project: see `projects/{{slug}}/plan.md`. Where it differs from the
  agency defaults, the plan wins.
- Lessons: `LESSONS.md`. Add one with `/lesson` whenever something surprises you.

## Agents available here
project-planner, ux-designer, engineer, code-reviewer, user-tester, ops-maintainer, client-relations
(in `.claude/agents/`). Lead finding and outreach stay in the trickshot-agents repo.

## Before you start any task
1. Read `.claude/playbooks/README.md` and every playbook that matches the task.
2. Read `LESSONS.md` for what this project has already learned.

Shared files (`.claude/agents/`, `.claude/skills/`, `.claude/playbooks/`, `.claude/AGENCY.md`) are
copied from trickshot-agents (version in `.claude/AGENCY_VERSION`). Don't edit them here: change
them in trickshot-agents and re-install, so every project gets the change.
