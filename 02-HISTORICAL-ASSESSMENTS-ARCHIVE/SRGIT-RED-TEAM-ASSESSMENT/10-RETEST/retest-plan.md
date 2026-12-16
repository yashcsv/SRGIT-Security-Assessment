# Remediation Verification & Retest Plan (`10-RETEST/`)

> Concrete, non-destructive verification procedures for SRGIT engineering and security teams to confirm remediation effectiveness before scheduling an independent Phase 14 Retest (`main_prompt.md` §21).

## 1. Prerequisites Before Retest Scheduling
1. Complete all `P0` and `P1` remediation items (`VULN-001`..`VULN-005`, `VULN-008`) and take a full pre-change backup.
2. Confirm any DNS changes (`SPF`, `DMARC`, `CAA`) have propagated across authoritative OrderBox nameservers and public resolvers (`1.1.1.1`, `8.8.8.8`).
3. Clear all WordPress, Elementor CSS, and server/proxy caches after updating plugins and `.htaccess`.
4. Confirm in writing whether `ar.srgit.com`, `su.srgit.com`, and `srgit.in` should be decommissioned or added to retest scope.

## 2. Per-Finding Verification Test Matrix

| Finding ID | Retest Check Method (Non-Destructive) | Pass Criteria (`FIXED`) | Partial / Fail Indicators |
|---|---|---|---|
| `VULN-001` | Query `srgit.com` (`TXT`) and `_dmarc.srgit.com` (`TXT`) via `1.1.1.1` and `8.8.8.8`; check lookup count <= 10. | Exactly **one** valid `v=spf1` record; valid `_dmarc.srgit.com` policy (`p=quarantine` or `p=reject`, `pct=100`). | >1 `v=spf1` records (`PermError`), `p=none`, or absent DMARC -> `NOT FIXED` / `PARTIALLY FIXED`. |
| `VULN-002` | Inspect `/wp-content/plugins/elementor-pro/` asset `?ver=`, check `45/45` sitemap pages for upload forms, probe `/wp-content/uploads/` `.php` denial. | `Elementor Pro` version `>= 4.2.2` (target latest `4.3.x+`); `.htaccess` blocks PHP execution in `/uploads/`. | Asset `?ver=4.2.1` or cached version header persists -> `NOT FIXED`. |
| `VULN-003` | Inspect `readme.txt` / DOM `?ver=` assets for `megamenu`, `elementor`, `premium-addons-for-elementor`, `wordpress-seo-premium`, `ultimate-elementor`, `contact-form-7`. | All 6 plugins match >= patched thresholds (`megamenu >= 3.10.11`, `elementor >= 4.3.6`, `premium-addons >= 4.11.120`, `yoast >= 28.9`, `uae >= 1.45.2.1`, `cf7 >= 6.2.5`). | Any plugin left below patched version -> `PARTIALLY FIXED` or `NOT FIXED`. |
| `VULN-004` | Send read-only GET to `/wp-json/wp/v2/users`, `/wp-json/wp/v2/users/1`, `/?author=1`, `/author-sitemap.xml`. | REST `users` returns `401`/`403`; `/?author=1` returns `404` or non-identifying redirect; `/author-sitemap.xml` returns `404`; `admin` slug retired. | Any vector still discloses `admin` or valid login slugs -> `PARTIALLY FIXED`. |
| `VULN-005` | Fetch `/robots.txt` and scan all public pages for `unpkg.com`, `studioux.in`, `srgit.in`, and `target="_blank"` `rel` attributes. | `robots.txt` points to `www.srgit.com/sitemap_index.xml`; zero `unpkg.com`/`studioux.in`/`srgit.in` DOM references; external links include `noopener`. | Any live template/post still loads external/flagged domain -> `PARTIALLY FIXED`. |
| `VULN-006` | Send `GET` to `/wp-json/` and `/wp-json/wp/v2/posts?per_page=1` with `Origin: https://untrusted-audit-check.example`. | Response omits `Access-Control-Allow-Origin: https://untrusted-audit-check.example` and `Access-Control-Allow-Credentials: true` for untrusted origins. | Untrusted `Origin` still echoed with `ACAC: true` -> `NOT FIXED`. |
| `VULN-007` | Inspect headers on `https://www.srgit.com/`, subpages, and `http://` redirects (`curl -sI`). | `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and `CSP` emitted consistently without layout breakage. | HSTS missing or public HTML lacks XFO/CSP/XCTO -> `PARTIALLY FIXED`. |
| `VULN-008` | Inspect HTML DOM on `/`, `/contact-us/`, `/about-us/`, `/services/`, `/portfolio/` (no automated form spam!). | Contact Form 7 renders verified Cloudflare Turnstile or reCAPTCHA v3 integration (`cf-turnstile` / `g-recaptcha`). | Form markup still lacks bot challenge -> `NOT FIXED`. |
| `VULN-009` | Check `/home-changes/`, `/home-2-2/`, `/home-page-changes/`, `/readme.html`, `/license.txt`, plugin `readme.txt`, `/angie/v1`. | Draft homepages return `404`/`301` to `/`; `readme.html`/`license.txt`/plugin `readme.txt` return `403`/`404`; unused AI routes disabled. | Draft pages or version files remain publicly served -> `PARTIALLY FIXED`. |
| `VULN-010` | Query `srgit.com` `CAA` and `DS`/`DNSKEY` via DoH (`1.1.1.1`). | Valid `CAA` record (`0 issue "letsencrypt.org"`) present; `DNSSEC` documented or enabled. | No `CAA` record returned -> `NOT FIXED`. |
