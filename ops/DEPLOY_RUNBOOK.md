# Deploy runbook: Django + React on the VPS (Nginx + Gunicorn)

Template for every client project. Agents prepare and check these steps; **the owner runs
them**. Agents never SSH into the server or hold its keys. Fill in `<project>`.
(The agency's own site has its exact steps in `trickshotTech/frontend/DEPLOY.md`.)

## Layout on the server (ASSUMPTION: mirrors trickshotTech; confirm per project)
| Thing | Value |
|---|---|
| Code | `/var/www/projects/<project>` |
| Virtualenv | `myenv/` |
| Service | `<project>.service`: gunicorn, runs as `www-data`, socket `/run/<project>.sock` |
| Nginx | `/etc/nginx/sites-available/<project>`, TLS by Certbot |
| Database | MySQL database + user per project |
| Secrets | `.env` on the server only (SECRET_KEY, DB_*, SENTRY_DSN, SENTRY_RELEASE, EMAIL_*) |

## Before every deploy (agent checks, owner confirms)
- [ ] Tests, type check and lint pass on the commit being deployed.
- [ ] New migrations reviewed; backwards-compatible or downtime agreed.
- [ ] New environment variables listed and set on the server.
- [ ] Frontend built with the right `base` and production env values.
- [ ] `SENTRY_RELEASE` set to the commit SHA.
- [ ] Rollback written down: previous commit SHA, and whether migrations reverse.

## Deploy (owner runs)
```bash
cd /var/www/projects/<project>
git fetch && git checkout <sha>
myenv/bin/pip install -r requirements.txt
myenv/bin/python manage.py migrate
myenv/bin/python manage.py collectstatic --noinput
sudo systemctl restart <project>.service
```

## After deploy
- [ ] Open the live site and check the **body** of key pages, not just the status code.
- [ ] Check Sentry for new issues in this release within 15 minutes.
- [ ] Note the release in `projects/<client>/links.md`.

## Rollback
`git checkout <previous-sha>`, reverse migrations if needed, restart the service.

## Recommended hardening (from trickshotTech/docs/CI_PLAN.md)
Deploy as a `deploy` user allowed only `systemctl restart <project>.service`, not as root,
and move build + deploy into GitHub Actions so the tested artefact is the one that ships.
