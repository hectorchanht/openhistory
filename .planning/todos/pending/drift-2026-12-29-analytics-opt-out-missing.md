# Give the page a working analytics opt-out

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D2
Evidence: `index.html:62`, `:240`; footer Privacy link at `:56`

Do: add a control that calls `DA.setOptOut(true/false)` on this origin. Other Dawn subdomains probably need it too, so consider the shared footer in dawn-studio first.

Done when: a visitor can opt out on this site, no events are sent afterwards, and the choice survives a reload.
