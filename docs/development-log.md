# Development log

This is a retrospective reconstruction from Git evidence, prepared 29 November 2026. Dates below are recorded Git author timestamps with their original offsets, not independently verified dates when the work was performed. Commit subjects describe recorded changes, not proof that tests or deployments succeeded.

The table samples the earliest and later changes reachable from the reviewed default-branch commit `3e1b927881bdf40c93d7f1f4c373a527f712a1c6`. It is not a fabricated day-by-day log or an exhaustive list of commits.

| Recorded timestamp | Commit | Recorded subject | Changed paths (sample) |
|---|---|---|---|
| 2026-09-18T17:13:07+06:30 | [8b97ab87](https://github.com/sob3rnull/from_me_to_her/commit/8b97ab879288464e157205961644d39ed0451386) | Initial commit | `README.md` |
| 2026-09-18T17:14:44+06:30 | [81cae791](https://github.com/sob3rnull/from_me_to_her/commit/81cae791671430805680e8c48db04c500351ab07) | The initial idea for this project | `README.md` |
| 2026-11-04T21:55:51Z | [6f3c825f](https://github.com/sob3rnull/from_me_to_her/commit/6f3c825fb5430d94e686429e00c20afc9cfb1991) | Rebuild the public site as a spiral notebook you page through | `apps/public-web/package.json`, `apps/public-web/src/app/DreamSheet.tsx`, `apps/public-web/src/app/about/page.tsx`, `apps/public-web/src/app/dreams/page.tsx` (+12 other paths) |
| 2026-11-19T19:01:59+06:30 | [673ff32e](https://github.com/sob3rnull/from_me_to_her/commit/673ff32edb44dd8f66a35da4e45997239c7a108c) | Merge pull request #8 from sob3rnull/fix/direct-section-jumps | Merge or metadata change; inspect commit |
| 2026-11-19T19:36:05+06:30 | [3368e672](https://github.com/sob3rnull/from_me_to_her/commit/3368e6720201ed58de711b46adea5dec172ae3dd) | Merge pull request #12 from sob3rnull/fix/notebook-binding | Merge or metadata change; inspect commit |
| 2026-11-19T19:59:13+06:30 | [ff4f2205](https://github.com/sob3rnull/from_me_to_her/commit/ff4f22051085897a714ac40df9f5014e2792a78f) | Document the live notebook and current private vault milestone | `README.md`, `docs/architecture.md`, `docs/local-development.md`, `docs/next-steps.md` |
| 2026-11-19T20:12:55+06:30 | [3e1b9278](https://github.com/sob3rnull/from_me_to_her/commit/3e1b927881bdf40c93d7f1f4c373a527f712a1c6) | Refresh the public notebook cover and reading controls | `README.md`, `apps/public-web/package.json`, `apps/public-web/src/app/layout.tsx`, `apps/public-web/src/app/style.css` (+5 other paths) |

## What the record cannot establish

- The date the idea was first conceived, work done before Git, and unrecorded alternatives are unknown.
- A commit called final, fix or test does not establish completion, correctness or a passing check.
- Team contributions are not inferred from commit counts or authorship percentages.
- Other remote branches were inventoried; this log follows the reviewed default branch.

## Current verification

Runtime tests were not rerun for this repository during the documentation audit. Commands and source paths were checked against the snapshot; environment-dependent behavior remains unverified.

API tests, PostgreSQL tests and Playwright flows exist. HTTPS/private hosting requires a separate environment. This audit does not verify a live private vault.
