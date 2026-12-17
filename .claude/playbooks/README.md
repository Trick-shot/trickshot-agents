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
| [standout-websites.md](standout-websites.md) | Designing or building a marketing site that should feel premium: interactive tools, scroll motion, what to avoid |
| [anti-slop.md](anti-slop.md) | Designing, building or reviewing any UI: the "never" and "always" lists from the most-starred anti-AI-slop skills |
| [scroll-motion-and-assets.md](scroll-motion-and-assets.md) | Designing a scroll-driven page (pinned scenes, image sequences, relights), making 3D layers, exploded views and short clips, presenting work in device mockups, or picking a paid motion or 3D tool |
| [figma-library-principles.md](figma-library-principles.md) | Designing or reviewing any screen: the measurable checklist (grid, type, contrast, targets, motion), states, tokens, trust rules, and how to prompt AI images and clips |
| [ui-sound.md](ui-sound.md) | Designing any product: which events get a sound, the free snd-lib kit, volume and priority rules, how to present sound in a demo |
| [books-interface-and-usability.md](books-interface-and-usability.md) | Designing any screen or flow: rules from Getting Real, Task-Centered UI Design, Design Methods, NN/g, Laws of UX |
| [books-visual-craft.md](books-visual-craft.md) | Choosing type, colour, icons, spacing and hierarchy |
| [books-systems-and-process.md](books-systems-and-process.md) | Starting a project, building a design system, planning research |
| [books-owned-copies.md](books-owned-copies.md) | Reviewing clarity, copy and psychology, planning research or testing, framing hypotheses |
| [ux-mistakes-ledger.md](ux-mistakes-ledger.md) | Starting any design task: every mistake that gave the owner a bad output, and the rule that prevents it (the ux-critic checks each row) |
| [books-library.md](books-library.md) | Which UX books were read, which not, and where each one's rules live |
- `paid-tools.md`: everything IconScout and Figma offer, and when to use each feature (read at the start of every design project).
