# Agency environment

- Cloud Claude Code sessions can't reach trickshot.tech, so `scripts/admin-get` only works from
  the owner's computer (or after the owner adds the host to the cloud environment's network
  allowlist). Plan admin lookups for a local session. (learned setting up the Agent API, 2026-12)
- Cloud sessions don't load plugins or marketplaces declared in a repo, so shared agents are
  copied into each client repo with `scripts/install-agents` instead. (2026-12)
