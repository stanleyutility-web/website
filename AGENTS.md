# Stanley-Website — Agent Instructions

Static website rebuild for `stanleyutility.com`. This is a **separate project and a separate local git repo** from `../Stanley/` (spreadsheets, SQLite DB, Knowify/payroll tooling). Do not conflate the two.

## What applies here

- `../AGENTS.md` (parent OpenCode preferences): attributions in summaries, blunt/direct tone, proper tools over workarounds, project-folder containment, preserve source files, ask before destructive or ambiguous steps, sudo routed through user.
- `stanley-utility-rebuild-brief.md` in this folder: the authoritative project brief, scope, content rules, accessibility checklist, and DNS guardrails.

## What does NOT apply

- `../Stanley/AGENTS.md` does **not** apply. Spreadsheet themes, Knowify time conventions, `db/stanley.db`, and the Stanley data repo's git rules are irrelevant to this website.

## Project rules

- **Stack:** static HTML, CSS, and `assets/` only. No CMS, database, PHP, blog, or frameworks. Keep form markup standard so the Web3Forms `action` is a one-line swap.
- **Canonical NAP (single source of truth):** Stanley Utility Contractors Inc · 103 Lee St., Leesburg, FL 34748 · (352) 633-7624 (`tel:+13526337624`) · Florida & Alabama (verify before publishing). Use nowhere else's phone numbers.
- **Git:** one local git repo rooted at this folder on `main`, **no remote**. This repo is for the website only; never commit or reference `../Stanley/.git`. Stage explicitly; do not use `git add .`.
- **DNS:** stays at GoDaddy. Snapshot the zone before any change; do not touch MX, TXT, autodiscover/Office CNAMEs, or SRV records. The user edits all DNS records; we only guide timing and verify GitHub Pages on its `*.github.io` URL first.
- **Source assets:** preserve originals; copy into `assets/` rather than moving files out of other projects.

---

*Compiled with assistance from OpenCode, model: `opencode/hy4-flash-free`.*
