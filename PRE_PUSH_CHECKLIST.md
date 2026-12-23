# Pre-Push Checklist — stanleyutility.com

The agent commits locally only; **you push**. Everything committed to `main` is publicly readable on GitHub and (once Pages is enabled) served on `https://stanleyutility-web.github.io/website/`. Run through this before every push, especially before the first production launch.

## 1. See exactly what is going out

```bash
git status --short
git diff --stat origin/main..main 2>/dev/null || git show --stat HEAD
git ls-files
```

`git ls-files` is the full list of files that would be published. Confirm there is nothing unexpected — no spreadsheets, `.env`, credentials, personal files, or `../Stanley` content.

## 2. Secrets & private data

- [ ] No API tokens, passwords, private keys, `.env`, or personal data in tracked files.
- [ ] Web3Forms `access_key` in `careers.html` is a public form key (safe to expose by design), but confirm its configured recipient inbox is `info@stanleyutility.com`.
- [ ] No stray phone numbers beyond `(352) 633-7624`; no conflicting addresses or legal names.

## 3. Test-state guardrails (remove only at launch)

While on the temporary `*.github.io` test URL, all of these must be present:

- [ ] `<meta name="robots" content="noindex, nofollow">` in both `index.html` and `careers.html`
- [ ] Visible `TEST SITE` banner on both pages
- [ ] `robots.txt` with `Disallow: /`
- [ ] Empty `sitemap.xml`

At production launch, remove all four together in one commit and verify before switching DNS.

## 4. Content & accessibility sanity

- [ ] One `<h1>` per page, logical heading order, explicit `<label for>` on every visible form field.
- [ ] All links `https://`, `tel:+13526337624`, or `mailto:info@stanleyutility.com`; no `#` placeholders.
- [ ] Canonical NAP consistent across header, footer, `index.html` JSON-LD, and `careers.html`.

## 5. Push (you do this)

```bash
git remote -v   # expect https://github.com/stanleyutility-web/website.git
git push -u origin main
```

Then enable GitHub Pages (Settings → Pages → Deploy from branch `main` / root) and verify `https://stanleyutility-web.github.io/website/` and `/careers.html` before touching GoDaddy DNS.

## 6. DNS (GoDaddy — you edit all records)

Snapshot the zone first. Never touch MX (`mx1-us.emailsecurity.app`, `mx2-us.emailsecurity.app`), TXT (SPF, `apple-domain-verification`), Microsoft 365 CNAMEs (`autodiscover`, `enterpriseenrollment`, `enterpriseregistration`, `lyncdiscover`, `msoid`, `sip`), or SRV (`_sip._tls.@`, `_sipfederationtls._tcp.@`). Only edit `@` `A` records and `www` `CNAME` after the Pages URL is verified. Submit a test application and check `info@stanleyutility.com` plus `emailsecurity.app` quarantine/junk.

---

*Compiled with assistance from OpenCode, model: `opencode/hy4-flash-free`.*
