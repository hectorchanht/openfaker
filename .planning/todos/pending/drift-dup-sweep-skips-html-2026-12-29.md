# Duplicate-code sweep skips HTML

Severity: low. Source: `.planning/audits/drift-2026-12-29.md` D7, checked at `c822aa0`. The fix belongs in agent-board.

## Evidence
`FORMATS` in agent-board `tools/dup-sweep/sweep.js:28` has no HTML, so this repo reports 0 clones from 50 lines and the 198-line analytics copy in `index.html` is missed.

## Do
In agent-board, scan inline `<script>` blocks in HTML, or run dawn-analytics `check-inline.mjs` on each product. Until then, do not read "0 clones" as clean for single-page sites.
