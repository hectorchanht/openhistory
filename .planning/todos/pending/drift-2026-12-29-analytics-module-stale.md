# Update the inlined Dawn Analytics module from v1.1.0 to the canonical version

Priority: high
Source: `.planning/audits/drift-2026-12-29.md` D1
Evidence: `index.html:64-261`, version at `:148`

Do: in a checkout of `hectorchanht/dawn-analytics`, run `node scripts/check-inline.mjs --write <path to index.html>`. Add a CI step here that runs `check-inline` against the canonical module. openfuture has the same todo, so use the same CI step in both.

Done when: `check-inline` exits 0 on `index.html` and on the live URL, and CI fails when the copy is stale.
