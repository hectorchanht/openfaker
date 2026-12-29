# Page claims a template index that is not there

Severity: medium. Source: `.planning/audits/drift-2026-12-29.md` D3, checked at `c822aa0`.

## Evidence
`index.html:48` (status) and `index.html:50` (roadmap v0) say a template index slice is on this page. No version of the page has contained one. Both READMEs (line 9) point to the page for the current status.

## Do
Change the status and roadmap to what is live, or add the index. Decide `drift-product-differs-from-spec` first.
