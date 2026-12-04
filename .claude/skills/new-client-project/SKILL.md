---
name: new-client-project
description: Set up a new client project with the agency's agents, or update the agents in an existing one. Use when the owner says they have a new client or project, or asks to update or re-install the agents in a client repo.
---

# New client project

Run this from the trickshot-agents repo. It gives a client repo the agents, house rules,
skills and playbooks, plus the project's starting files.

## 1. Get the facts (ask only for what is missing)
- Client name, and a short slug for files and the repo (lowercase, dashes: `cafe-haneul`).
- What they want (website, web app, mobile app), from the owner's note or the /admin Lead.
- Repo: an existing one, or a new private one. Default name: `<slug>-web` or `<slug>-app`.

## 2. Get the repo
- Existing repo: use its local folder (clone it next to this repo if needed).
- New repo: only when the owner asked for one, create it private under the owner's GitHub
  account (`gh api user/repos -f name=<repo> -F private=true`), then clone it next to this repo.
  In a cloud project, add the new repo to the project first.

## 3. Install
On a new branch in the client repo (`setup/trickshot-agents`):
```
scripts/install-agents <path-to-client-repo> <slug>
```
It refreshes the shared files and creates `CLAUDE.md`, `LESSONS.md` and
`projects/<slug>/{brief,links,client-log}.md` only if they don't exist yet.

## 4. Fill in what you know
- `projects/<slug>/brief.md`: everything the owner told you about the client. Leave unknowns blank.
- `projects/<slug>/links.md`: the repo URL.

## 5. Hand over
- Commit, push, open a draft PR in the client repo, and give the owner the link.
- Tell the owner the next step: "Run project-planner on projects/<slug>/brief.md" once the
  brief is complete. Remind them the fixed quote is promised within 3 working days.
- Never add the client in /admin, and never contact the client: the owner does both.

## Updating an existing client repo
Same command on a branch (`chore/update-agents`). Only shared files change; show the owner
the diff in a draft PR.
