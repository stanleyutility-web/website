# Stanley Utility Contractors Inc (`stanleyutility.com`) — Static Rebuild & Launch Brief

## 1. Goal & Scope

* **Primary objective (#1):** Replace the compromised/defaced WordPress site with a clean, fast, neglect-proof static site so referrals, GCs, prime contractors, and job applicants see a credible business presence.
* **Secondary objective (#2):** Provide a working "Apply Here" form on a dedicated Careers page wired to the existing dedicated recruiting email address (via **Web3Forms**).
* **Not in scope:** Competing with national players (Pike, Hypower, Telamon) for cold inbound SEO, running a blog, CMS, database, PHP, or third-party WordPress plugins.

---

## 2. Canonical Company Identity (Single Source of Truth)

Use these exact details everywhere (header, footer, `careers.html`, JSON-LD, and Google Business Profile):

* **Legal Name:** Stanley Utility Contractors Inc
* **Description:** Telecom and right-of-way utility infrastructure contractor
* **Address:** 103 Lee St., Leesburg, FL 34748
* **Phone:** (352) 633-7624 (`tel:+13526337624`)
* **Service Area:** Florida & Alabama (verify final states if changed)

---

## 3. Architecture & Hosting Plan

* **Development & versioning:** Local Git repo built in OpenCode (`index.html`, `careers.html`, `styles.css`, `assets/`).
* **Hosting:** **GitHub Pages** (zero server maintenance, native support for apex `A` records and `www` `CNAME` while keeping DNS at GoDaddy).
* **Form backend:** **Web3Forms** (plain HTML `<form>` POST to the dedicated recruiting inbox). Keep the markup standard so swapping providers later is a one-line `action` change.
* **DNS:** **Stays at GoDaddy for now.** Do not delegate nameservers until the site is live and stable.

---

## 4. Repository Structure

```text
stanleyutility-site/
├── index.html          # Main landing page (overview, capabilities, service area, single NAP)
├── careers.html        # Open roles + Web3Forms "Apply Here" form + phone/email fallback
├── styles.css          # Single lightweight stylesheet (no frameworks required)
├── robots.txt          # Allow crawling + point to sitemap.xml
├── sitemap.xml         # List index.html and careers.html
└── assets/
    ├── logo-globe.png  # Existing ribbon-globe icon (used for header + favicon)
    └── *.webp / *.jpg  # 3–5 compressed crew/equipment photos with descriptive filenames
```

---

## 5. Content & SEO Hygiene (Fixes from Previous Audit)

* **Delete all legacy rot:** No *Lorem ipsum*, fake testimonials ("robert / Walmart Inc", "Genie / Automattic Inc"), "Certified Contractors" boilerplate, unfilled counters ("3 Professionals / 2 Services"), dead social links, or contradictory history ("20+ years" vs. "eight decades").
* **Single source of truth (NAP):** Use **only** `Stanley Utility Contractors Inc`, `103 Lee St., Leesburg, FL 34748`, and `(352) 633-7624` everywhere—remove the conflicting `(239) 243-6503` and `(469) 294-9100` numbers.
* **Fix broken links & mixed content:** All links `https://`, real `tel:` and `mailto:` links (no `#` placeholders).
* **Basic discovery tags:**
  * Unique `<title>` and `<meta name="description">` on both `index.html` and `careers.html`.
  * `LocalBusiness` JSON-LD block in `<head>` of `index.html` using the canonical NAP above.
  * Clean `robots.txt` and `sitemap.xml`.
* **Legacy URL note:** Avoid resurrecting misspelled slugs (like the old `Maintainenace` URL).

---

## 6. Accessibility (`a11y`) & Alt-Text Checklist

Include these from day one in OpenCode:

* **Image `alt` text:**
  * **Meaningful photos:** Describe what's actually in the photo (e.g., `alt="Bucket truck crew installing overhead fiber optic cable"`), never generic filenames like `fiber1.jpg` or `network-1.jpg`.
  * **Logo icon:** Use `alt="Stanley Utility Contractors Inc logo"` if it sits inside a link to home (or `alt=""` if adjacent visible company text already labels the link clearly).
  * **Decorative shapes/dividers:** Use empty `alt=""` and `aria-hidden="true"` so screen readers skip them.
* **Color contrast (crucial with your bright globe icon!):**
  * The icon uses saturated blue, green, orange, and red ribbons. **Do not** use those bright hues for body text or light-background buttons—they will fail WCAG AA contrast (`4.5:1` for normal text, `3:1` for large text).
  * Reserve the icon colors strictly for small accents (top border bar, subtle hover underline, icon badge) and use deep slate/charcoal text on crisp white/off-white backgrounds.
* **Semantic HTML & landmarks:** Use `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>`. Only **one `<h1>` per page**, with headings descending logically (`h1` → `h2` → `h3`).
* **Form accessibility (`careers.html`):**
  * Every `<input>`, `<select>`, and `<textarea>` must have an explicit `<label for="...">`—never rely on `placeholder` text alone.
  * Mark required fields clearly and include a honeypot field hidden from both users and screen readers (`tabindex="-1" autocomplete="off" aria-hidden="true"`).
  * Provide a clear confirmation message or redirect after submission, plus a visible phone/email fallback using `(352) 633-7624`.
* **Keyboard & focus:** Visible `:focus-visible` outlines on all links, buttons, and form inputs; ensure tap targets on mobile are at least `44x44px`.
* **Page metadata:** Set `<html lang="en">` and a proper `<meta name="viewport" content="width=device-width, initial-scale=1">`.

---

## 7. GoDaddy DNS Cutover Guardrails

1. **Snapshot the full DNS zone** before touching anything.
2. **Do NOT touch:**
   * `MX`: `mx1-us.emailsecurity.app` and `mx2-us.emailsecurity.app`
   * `TXT`: `v=spf1 include:spf.protection.outlook.com -all` and `apple-domain-verification=...`
   * `CNAME`: `autodiscover`, `enterpriseenrollment`, `enterpriseregistration`, `lyncdiscover`, `msoid`, `sip`
   * `SRV`: `_sip._tls.@`, `_sipfederationtls._tcp.@`
3. **Only edit web records** (`@` `A` records and `www` `CNAME`) once GitHub Pages is verified on its default `*.github.io` URL.
4. **Email delivery test:** After wiring Web3Forms, submit a test application and check the dedicated inbox **and** `emailsecurity.app` quarantine/junk folders.
5. User will edit all of the DNS records you do not need to edit just guide timing.

---

## 8. Prompt Primers for Molding the Look & Feel (for HY4 Flash / Design Iteration)

Your only existing brand asset is the **multi-color ribbon globe icon** (logo.png) (cobalt blue, grass green, safety orange, crimson red on white). Here are three copy-paste primers to steer the visual direction without copying competitors:

### Primer A — Establishing the Visual System

> "Build a clean, modern industrial-utility landing page template for Stanley Utility Contractors Inc using a neutral light canvas (`#FFFFFF` / `#F8FAFC`), deep slate ink (`#0F172A`), and one primary anchor color pulled from our globe icon (deep utility blue `#0066B2` darkened as needed for WCAG AA contrast). Treat the icon's green, orange, and red ribbons as tiny visual accents only—never as large background blocks. Keep typography crisp and legible (system sans-serif or Inter), generous whitespace, subtle 1px borders, and zero flashy animations."

### Primer B — Tone & Layout Direction

> "This site is for Stanley Utility Contractors Inc, a telecom and right-of-way utility infrastructure contractor based at 103 Lee St., Leesburg, FL 34748, where referrals drive business. It should feel reliable, field-ready, and understated—not like a Silicon Valley SaaS startup or a flashy marketing agency. Structure `index.html` with a tight top bar (globe icon + company name + `(352) 633-7624` + 'Careers' button), a straightforward hero with a one-sentence value proposition, a clean 2x2 grid of core capabilities, a compact service-area callout, and a grounded footer with the Leesburg address and phone number only."

### Primer C — Polishing the Careers Form

> "Design `careers.html` as a distraction-free application page that matches `index.html`. Keep the form single-column with clear labels above every field, generous padding, high-contrast submit button, accessible focus states, a hidden honeypot input for spam, and a plain note below for applicants who prefer to call `(352) 633-7624` or email directly."
