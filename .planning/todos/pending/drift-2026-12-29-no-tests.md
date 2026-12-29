# Add the first tests

Priority: low
Source: `.planning/audits/drift-2026-12-29.md` D10
Evidence: `.planning/audits/coverage-2026-12-28.md:52-56`

Do: use `node:test` for the `isPublic` path table and the language toggle, and add a CI job. Leave analytics module tests to dawn-analytics; here only `check-inline` is needed.

Done when: the tests run in CI and fail when either behaviour breaks.
