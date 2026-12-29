# Use one supported Node version in both workflows

Priority: low
Source: `.planning/audits/drift-2026-12-29.md` D8
Evidence: `.github/workflows/dawn-chrome.yml:12` uses 20; `dawn-publish.yml:18` uses 24

Do: set dawn-chrome to 24. The workflow may come from a shared template, so check dawn-studio first.

Done when: both workflows run on the same supported version and pass.
