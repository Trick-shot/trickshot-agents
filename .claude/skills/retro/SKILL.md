---
name: retro
description: Review this project's lessons and propose the reusable ones for the agency's shared playbooks. Use at a milestone, after launch, at the end of a project, or when the owner says "retro" or "what did we learn".
---

# Retro

1. Read `LESSONS.md`. Pick the entries with `Status: new`.
2. Also look back over the period for lessons nobody logged: PR review comments, reverted
   commits, Sentry issues, scope or date changes in `projects/<slug>/client-log.md`. Log those
   with the `lesson` format first.
3. For each `new` lesson, decide:
   - `local`: only true for this client. Change its status to `local`.
   - Promote: useful on other projects. Decide where it belongs in trickshot-agents:
     a playbook in `.claude/playbooks/` (most lessons), an agent's instructions in
     `.claude/agents/<agent>.md` (a change to how an agent works), or `CLAUDE.md` (a house rule;
     rare, the owner decides).
4. Write `projects/<slug>/retro-YYYY-MM-DD.md`: one line per lesson with the decision, and for each
   promotion the exact text to add and the file it goes in. Keep wording general: no client
   names, prices or personal data in anything promoted.
5. If the trickshot-agents repo is available (a folder next to this one, or in this cloud
   project), make the promotions there on a branch `lessons/<slug>-YYYY-MM-DD`, update
   `.claude/playbooks/README.md` if you add a playbook, and open a draft PR that links the retro
   file. The owner merges it. Then mark those lessons `Status: promoted` here.
   If it isn't available, stop after step 4 and tell the owner to run
   "promote the lessons in <client repo>/projects/<slug>/retro-YYYY-MM-DD.md" in trickshot-agents.
6. Tell the owner: how many lessons, how many promoted, and the PR link. After the merge, other
   client repos get the lessons when their agents are updated (`new-client-project` skill).
