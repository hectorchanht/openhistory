# Add a sitemap, structured data and a web app manifest

Priority: medium
Source: `.planning/audits/drift-2026-12-29.md` D5
Evidence: `index.html:1-12`; live `/sitemap.xml` is 404

Do: add `sitemap.xml`, JSON-LD and a manifest, and list the new files in `_routes.json` (`dawn-publish.mjs sync .`). `/robots.txt` is served by Cloudflare; decide how it should name the sitemap.

Done when: the new files answer 200 live, the JSON-LD validates, and `dawn-publish.mjs check .` passes.
