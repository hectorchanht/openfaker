# Small leftovers

Severity: low. Source: `.planning/audits/drift-2026-12-29.md` D8, checked at `c822aa0`.

## Evidence
- No CLAUDE.md. The rules (edit chrome through `dawn-chrome.json` then `sync`; add new site files to `_routes.json`; do not edit shared files) exist only in file comments.
- `scripts/dawn-chrome.mjs:5` says "dawn-gate CI"; the workflow is `dawn-chrome`.
- `.github/workflows/dawn-chrome.yml:12` uses Node 20, which is past end of life; `dawn-publish.yml:18` uses 24.
- `index.html:13` defines `.sub`, which nothing uses.
- Remote branch `dawn-chrome` (`89075f3`) is fully merged into `main`.
- `index.html` has no structured data, `/sitemap.xml` answers 404, and the dawnstudio.app sitemap does not list this site (board template conv-680 asks for both).

## Do
Add a short CLAUDE.md, fix the rest, and delete the merged branch after checking that no session uses it. The chrome script and workflow look shared across products, so fix them at the source.
