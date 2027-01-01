# No analytics opt-out that works on this site

Severity: medium. Source: `.planning/audits/drift-2026-12-29.md` D4, checked at `c822aa0`.

## Evidence
`index.html:62` promises an opt-out in "footer/settings", but nothing calls `DA.setOptOut` (`index.html:240`). The footer links to `dawnstudio.app/privacy` (`index.html:56`), whose opt-out is saved for that origin only and does not reach this site.

## Do
Add an opt-out on this site that calls `DA.setOptOut`. The shared footer (dawn-chrome) is probably the best place, since other product subdomains may have the same gap; check them first.
