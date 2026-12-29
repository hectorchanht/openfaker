# No behaviour tests for the publish guard or page scripts

Severity: low. Source: `.planning/audits/drift-2026-12-29.md` D6, checked at `c822aa0`.

## Evidence
The repo has no test files. `.planning/audits/coverage-2026-12-28.md:37-54` lists the gaps in priority order.

## Do
- `functions/_middleware.js` is a shared, frozen file: check whether dawn-studio's `dawn-publish.mjs` self-tests already cover path spellings, HEAD and 404 headers, and add missing cases there, not here.
- Here, add a `node --test` file for the language toggle. The analytics module has its own tests in dawn-analytics; this repo only needs the freshness check from `drift-stale-analytics-copy`.
- Keep any test folder off the allowlist in `_routes.json`.
