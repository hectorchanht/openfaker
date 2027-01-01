# Inline analytics module is stale (1.1.0, canonical 1.5.0)

Severity: high. Source: `.planning/audits/drift-2026-12-29.md` D2, checked at `c822aa0`.

## Evidence
`index.html:64-261`. `node ~/repos/dawn-analytics/scripts/check-inline.mjs index.html` exits 1, and so does the same check on the live site. A visit that ends within 5 seconds sends no events; longer visits lose `session_end`. Events do not set `$ip`.

## Do
1. Replace the module with dawn-analytics `browser/dawn-analytics.js`, byte for byte. Keep the `DA.init` block at `index.html:263-285`.
2. Run `check-inline.mjs` in CI so the copy cannot go stale again.
3. After deploy, run it against https://openfaker.dawnstudio.app/.

Note: from 1.3.0 the module also reports uncaught page errors by default.
