# Finish the Chinese view and switch the page language

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D3
Evidence: `index.html:2`, `:47-51`, `:61`

Do: add Chinese text for the h1, STATUS (its `data-zh` is English today), headings, ROADMAP and timeline. Set `document.documentElement.lang` in `apply()`.

Done when: the toggle changes all page copy, and `<html lang>` matches the language shown.
