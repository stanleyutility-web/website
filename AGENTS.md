# Stanley-Website — Agent Instructions

Static website rebuild for `stanleyutility.com`. This is a **separate project and a separate local git repo** from `../Stanley/` (spreadsheets, SQLite DB, Knowify/payroll tooling). Do not conflate the two.

## What applies here

- `../AGENTS.md` (parent OpenCode preferences): attributions in summaries, blunt/direct tone, proper tools over workarounds, project-folder containment, preserve source files, ask before destructive or ambiguous steps, sudo routed through user.
- `stanley-utility-rebuild-brief.md` in this folder: the authoritative project brief, scope, content rules, accessibility checklist, and DNS guardrails.

## What does NOT apply

- `../Stanley/AGENTS.md` does **not** apply. Spreadsheet themes, Knowify time conventions, `db/stanley.db`, and the Stanley data repo's git rules are irrelevant to this website.

## Project rules

- **Stack:** static HTML, CSS, and `assets/` only. No CMS, database, PHP, blog, or frameworks. Keep form markup standard so the Web3Forms `action` is a one-line swap.
- **Canonical NAP (single source of truth):** Stanley Utility Contractors Inc · 103 Lee St., Leesburg, FL 34748 · (352) 633-7624 (`tel:+13526337624`) · Florida & Alabama (confirmed). Use nowhere else's phone numbers. Recruiting email: `info@stanleyutility.com`.
- **Git:** one local git repo rooted at this folder on `main`, remote `https://github.com/stanleyutility-web/website.git` (HTTPS only; SSH key authenticates as `tombair` and has no access). **The agent commits locally only; the user performs all pushes.** Never push, never add or change remotes without asking, never commit or reference `../Stanley/.git`. Stage explicitly; do not use `git add .`.
- **Public-facing firewall:** before any commit that could go public, check `PRE_PUSH_CHECKLIST.md`. No secrets, credentials, private data, or unverified claims in tracked files. Web3Forms `access_key` in `careers.html` is a public form key (not a secret), but its destination inbox must be verified before launch.
- **Test vs. launch state:** while deploying to the test GitHub Pages URL, both pages carry `<meta name="robots" content="noindex, nofollow">` and a visible `TEST SITE` banner, `robots.txt` disallows all, and `sitemap.xml` is empty. Remove all four before production launch.
- **DNS:** stays at GoDaddy. Snapshot the zone before any change; do not touch MX, TXT, autodiscover/Office CNAMEs, or SRV records. The user edits all DNS records; we only guide timing and verify GitHub Pages on its `*.github.io` URL first.
- **Source assets:** preserve originals; copy into `assets/` rather than moving files out of other projects.

---

*Compiled with assistance from OpenCode, model: `opencode/hy4-flash-free`.*
