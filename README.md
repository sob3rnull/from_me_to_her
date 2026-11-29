# from_me_to_her — Public notebook and private-vault demo

A public notebook frontend and a separate private-vault V1 demo with staged authentication, owner/reader permissions and recovery workflows.

**Status:** Prototype or proof of concept. Source reviewed on 29 November 2026 at `3e1b927881bd`. This status does not imply production readiness.

[Architecture](docs/architecture.md) · [Development log](docs/development-log.md) · [Design decisions](docs/design-decisions.md) · [Security](docs/security.md) · [Earlier project reference](docs/project-reference.md)

## What is implemented

| Location | Responsibility |
|---|---|
| [apps/public-web](apps/public-web) | Public static notebook |
| [apps/vault-web](apps/vault-web) | Private vault interface |
| [apps/api/app/main.py](apps/api/app/main.py) | Authenticated entry and account API |
| [apps/api/app/security.py](apps/api/app/security.py) | Authentication helpers |
| [apps/api/migrations](apps/api/migrations) | Database migrations |
| [infrastructure/Caddyfile](infrastructure/Caddyfile) | HTTPS reverse-proxy template |
| [apps/api/tests](apps/api/tests) | Security and account checks |

**Stack:** Next.js, React, FastAPI, SQLAlchemy, Alembic, SQLite/PostgreSQL, Argon2, TOTP, Caddy, Playwright.

## Setup and run

Commands below start in the repository root unless an explicit directory change is shown.

Public and vault web workspaces are separate. API dependency and Python version requirements are in apps/api/pyproject.toml. Use the existing local-development and account-setup guides for demo enrollment; real account material remains outside Git.

```powershell
npm.cmd ci
npm.cmd run dev:public
# See docs/local-development.md for the separate API and vault demo.
```

## Verification

API tests, PostgreSQL tests and Playwright flows exist. HTTPS/private hosting requires a separate environment. This audit does not verify a live private vault.

Runtime tests were not rerun for this repository during the documentation audit. Commands and source paths were checked against the snapshot; environment-dependent behavior remains unverified.

## Known limitations

- Public notebook writing is delivered to visitors; a hidden entrance cannot protect bundled content.
- Attachments, encrypted backup/restore and lifecycle automation remain future work according to docs/architecture.md.
- Earlier README deployment and test statements refer to a previous revision and must remain dated.

## Proposed next step

Verify backup and restore before adding real archive data or automated lifecycle actions.

## License

No project license file is present at the repository root in this snapshot. No new license has been selected; retain all existing third-party notices.
