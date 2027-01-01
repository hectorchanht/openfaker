# The 繁中 button leaves most of the page in English

Severity: medium. Source: `.planning/audits/drift-2026-12-29.md` D5, checked at `c822aa0`.

## Evidence
- `index.html:48`: the status `data-zh` text is the same English sentence as `data-en`.
- `index.html:47,49,50`: the title, headings and roadmap have no `data-zh`.
- `index.html:61`: the script does not update `<html lang>`, so screen readers and analytics always get `en`.
- `index.html:48-49`: the status and END GOAL are empty without JavaScript.

## Do
Translate the remaining text, set `document.documentElement.lang` on toggle, and put the default text in the HTML. Decide `drift-product-differs-from-spec` first.
