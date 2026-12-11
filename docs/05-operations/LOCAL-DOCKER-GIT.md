# Local Docker and Git Operating Rules

## Docker baseline

Docker is required for a reproducible local development environment.

Proposed services, subject to Phase 0 compatibility:
- PHP/Laravel application container.
- Web server (Nginx or existing supported setup).
- MySQL compatible with package requirements.
- Redis for cache/queue if required.
- Mailpit for local email testing.
- Node/Vite tooling for frontend assets.

Do not generate final Dockerfiles until exact PHP/Laravel/package requirements are verified.

## Docker rules

- Pin image versions; avoid floating `latest` tags.
- Use named volumes for persistent local database data.
- Keep secrets in untracked `.env` files.
- Commit `.env.example` with safe placeholders only.
- Do not mount production credentials.
- Use non-root runtime user where practical.
- Expose only required local ports.
- Provide documented start/stop/log/test commands.
- Include health checks where supported.
- Never run destructive volume deletion without explicit approval.

## Local Git baseline

- Repository starts local-only.
- Do not add a remote unless owner approves.
- No commit without explicit approval.
- No push, merge, rebase, reset, cherry-pick, tag, or history rewrite without explicit approval.
- No `.env`, dumps, credentials, customer files, generated secrets, or private uploads in Git.
- Review `git status` and full diff before any proposed commit.

## Future branch model

When remote Git is approved:
- `dev`: integration of accepted features.
- `stage`: release candidate and pre-production verification.
- `prod`: approved production release.
- `feature/<short-name>`: short-lived feature work.
- Protect all long-lived branches.
- Require human pull-request approval.
- CI must run tests and security checks.
- Deployment must require a manual environment approval.
- No agent receives production deployment credentials by default.

## Future promotion sequence

Feature → dev → stage → prod.

Every transition requires:
- Test evidence.
- Security status.
- Release notes.
- Database migration/backup plan.
- Rollback plan.
- Owner approval.

## Environment separation

Local, staging, and production must have separate:
- Environment variables/secrets.
- Databases.
- Storage.
- Mail/payment/API credentials.
- Logs and access permissions.

Never point local tests at staging or production databases.
