# Design decisions

## Evidence and interpretation

Existing docs/architecture.md explains the public/private split and SQLite development versus PostgreSQL secure mode. Retrospective trade-off: separate deployments reduce accidental content coupling but require operational verification for the vault.

## Source anchors

- [apps/public-web](../apps/public-web) — Public static notebook.
- [apps/vault-web](../apps/vault-web) — Private vault interface.
- [apps/api/app/main.py](../apps/api/app/main.py) — Authenticated entry and account API.
- [apps/api/app/security.py](../apps/api/app/security.py) — Authentication helpers.
- [apps/api/migrations](../apps/api/migrations) — Database migrations.
- [infrastructure/Caddyfile](../infrastructure/Caddyfile) — HTTPS reverse-proxy template.
- [apps/api/tests](../apps/api/tests) — Security and account checks.

## Trade-offs visible in the implementation

- Public notebook writing is delivered to visitors; a hidden entrance cannot protect bundled content.
- Attachments, encrypted backup/restore and lifecycle automation remain future work according to docs/architecture.md.
- Earlier README deployment and test statements refer to a previous revision and must remain dated.

## Proposed improvement

Verify backup and restore before adding real archive data or automated lifecycle actions.

This proposal is retrospective reviewer analysis, not an accepted roadmap or an implemented feature. No record proving a comparison with unspecified alternative technologies was found in the reviewed material. Existing project guides remain the source for any explicitly documented original rationale.
