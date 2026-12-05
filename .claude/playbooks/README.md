# Playbooks

Reusable know-how the agents have learned on client projects. Every agent reads this index
before a task and opens the playbooks that match it.

Playbooks grow from project lessons: an agent logs a lesson in the client repo's `LESSONS.md`
(`/lesson`), the `/retro` skill proposes the reusable ones, and they land here through a pull
request the owner approves. Client repos get the update when their agents are re-installed.

## Writing a playbook entry
- One topic per file, named for when you'd need it: `restaurant-sites.md`, `django-deploy.md`.
- Each entry is advice with its reason, short enough to act on:
  `- Do X, because Y. (learned on <project kind>, YYYY-MM)`
- No client names, prices, keys or personal data.
- When an entry turns out wrong, delete or fix it in the same kind of PR.

## Index
| Playbook | Read it when |
|---|---|
| [agency-environment.md](agency-environment.md) | Working in a cloud session, or reaching trickshot.tech, the VPS or connectors |
| [mobile-apps.md](mobile-apps.md) | Designing or building an iOS or Android app |
| [app-store-rules.md](app-store-rules.md) | Designing sign-up, permissions, payments or accounts in a mobile app, or preparing a store release |
