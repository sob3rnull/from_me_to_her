# Security considerations

This is a source-based review of `3e1b927881bd`, prepared 29 November 2026; it is not a security certification or exhaustive penetration test.

## Trust boundaries

- The API checks sessions, owner/reader access and CSRF; these are the actual protection boundary.
- Personal questions are an experience layer, not a replacement for password and TOTP.
- Use fictional records in demonstrations and keep recovery material out of Git.

## Known implementation limits

- Public notebook writing is delivered to visitors; a hidden entrance cannot protect bundled content.
- Attachments, encrypted backup/restore and lifecycle automation remain future work according to docs/architecture.md.
- Earlier README deployment and test statements refer to a previous revision and must remain dated.

## Evidence

- [apps/public-web](../apps/public-web) — Public static notebook.
- [apps/vault-web](../apps/vault-web) — Private vault interface.
- [apps/api/app/main.py](../apps/api/app/main.py) — Authenticated entry and account API.
- [apps/api/app/security.py](../apps/api/app/security.py) — Authentication helpers.
- [apps/api/migrations](../apps/api/migrations) — Database migrations.
- [infrastructure/Caddyfile](../infrastructure/Caddyfile) — HTTPS reverse-proxy template.
- [apps/api/tests](../apps/api/tests) — Security and account checks.

## Verification still required

API tests, PostgreSQL tests and Playwright flows exist. HTTPS/private hosting requires a separate environment. This audit does not verify a live private vault.

Verify backup and restore before adding real archive data or automated lifecycle actions.

Do not put credentials, real personal records or internal topology into public issues or demonstration artifacts. Report suspected sensitive-data exposure privately to the maintainers; no dedicated security contact or response SLA is asserted here.
