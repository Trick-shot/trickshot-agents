# trickshot-agents

Claude Code agents for running Trickshot.tech: finding clients, planning projects,
designing, building, reviewing and maintaining software.

- **[ARCHITECTURE.md](ARCHITECTURE.md)**: the agent roster, handoffs and approval gates.
- **[WORKFLOW.md](WORKFLOW.md)**: the standard workflow and where each output lives.
- **[CLAUDE.md](CLAUDE.md)**: house rules every agent follows (stack, principles, folders).
- **`.claude/agents/`**: one file per agent.
- **`ops/DEPLOY_RUNBOOK.md`**: VPS deploy template (Nginx + Gunicorn).
- **`pipeline/`**: ideal client profile and sender details used by outreach.
- **[docs/NEW_CLIENT_PROJECT.md](docs/NEW_CLIENT_PROJECT.md)**: how to start a client project and
  how the agents learn from each one.
- **`.claude/playbooks/`**: shared lessons from past projects; **`.claude/skills/`**: new-client-project, lesson, retro.
- **`scripts/install-agents`**: installs the agents and rules into a client repo.
- **`scripts/admin-get`**: read-only access to trickshot.tech admin data (needs `TRICKSHOT_AGENT_KEY`).

## Using it
Open this repo in Claude Code and ask in plain words, for example:

- "Use lead-scout to find 10 restaurants in Hongdae without a website."
- "Use outreach-writer to draft messages for the top 3 leads."
- "Run project-planner on projects/acme/brief.md."
- "Use user-tester to test the reservation flow as the customers in the plan."
- "Use ops-maintainer to triage Sentry for the last 24 hours."
- "Use client-relations to draft replies to this week's client messages."

Agents never send email, merge, or deploy on their own. You approve each of those steps.

## Setting up client-relations
- Connect the **Zoho Mail** connector for hello@trickshot.tech, and set its tool
  (`ZohoMCP_executeTool`) to **Ask before use** in your connector settings. Zoho's one tool can
  also send, so this is the hard block: you see and approve every mailbox action, and a send
  would never go through without you.
- Put the agent key from `manage.py agent_key create client-relations ...` in `TRICKSHOT_AGENT_KEY`
  on your computer (see `docs/AGENT_API.md` in Trick-shot/trickshotTech).
