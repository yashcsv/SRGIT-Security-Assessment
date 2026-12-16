# Confirmed Vulnerabilities & Security Weaknesses (`07-FINDINGS/`)

> **Classification Standard:** Every entry below passed the 10-question Independent Security Review (`main_prompt.md` §17), strictly separates verified external facts from upstream advisory exposure or inferred server-side behavior, avoids duplicate inflation, and cites hashed evidence in `06-RED-TEAM-EXECUTION/evidence/`.

## Summary Matrix

| Vuln ID | Finding Title | Asset | Verification Status | CVSS 4.0 Score | Technical Severity | Primary Remediation Priority |
|---|---|---|---|---:|---|---|
| `VULN-001` | Email Authentication Breakdown (Duplicate SPF `PermError` & Missing DMARC) | `srgit.com` (`AST-003`) | Confirmed Vulnerability | `7.8` | High | `P0` |
| `VULN-002` | Outdated `Elementor Pro 4.2.1` (`CVE-2026-32475` Critical Upload Advisory — Precondition Unmet Externally) | `www.srgit.com` (`AST-002`) | Confirmed Outdated Component (Precondition Absent 45/45 URLs) | `7.5` *(Adv `9.3`)* | High *(Eff.)* | `P0` |
| `VULN-003` | Multiple Outdated WordPress Plugins with Known 2026 CVEs (`Max Mega Menu`, `Elementor`, `Premium Addons`, `Yoast SEO Premium`, `UAE`, `CF7`) | `www.srgit.com` (`AST-002`) | Confirmed Outdated Components (`CVE-2026-134992`, `109884`, `131766`, `120413`, `10821`, `66688`, `120406`) | `6.4` *(Pre-Auth)* | Medium *(P1 Fix)* | `P1` |
| `VULN-004` | Unauthenticated WordPress Administrator Username Enumeration (`admin` Across 3 Vectors) | `www.srgit.com` (`AST-002`) | Confirmed Weakness | `6.9` | Medium | `P1` |
| `VULN-008` | Unprotected Lead-Generation Forms (`Contact Form 7 wpcf7-f2548`) Missing CAPTCHA / Anti-Bot Controls | `www.srgit.com` (`AST-002`) | Confirmed Control Gap (22 Pages) | `6.9` | Medium | `P1` |
| `VULN-005` | Client-Side Supply-Chain Dependencies (`unpkg.com` Bare Tag, `studioux.in` CSS `@import`, VT-Flagged `srgit.in` Refs, `target="_blank"`) | `www.srgit.com` (`AST-002`) | Confirmed Weakness | `5.1` | Medium | `P1` |
| `VULN-006` | Permissive WordPress REST API CORS `Origin` Reflection with Credentials (`/wp-json/`) | `www.srgit.com` (`AST-002`) | Confirmed Header Policy Weakness | `2.1` | Low | `P2` |
| `VULN-007` | Complete Absence of Front-End HTTP Security Headers & HSTS Across All 45 Public Pages & Redirects | `srgit.com` / `www.srgit.com` | Confirmed Hardening Gap *(Login protected by XFO/CSP)* | `2.1` | Low *(P2 Fix)* | `P2` |
| `VULN-009` | Excessive Public Route/Schema (`/wp-json/`, `/angie/v1`), Version Files (`readme.html`, `license.txt`, `readme.txt`), & Draft Homepages | `www.srgit.com` (`AST-002`) | Confirmed Hardening / Hygiene Exposure | `0.0` | Informational | `P3` |
| `VULN-010` | DNS Zone Hardening Gaps (Absent `CAA` Record & Unsigned `DNSSEC`) | `srgit.com` (`AST-003`) | Confirmed Hardening Gap | `0.0` | Informational | `P3` |

---

## Independent 10-Question Security Review Summary (`main_prompt.md` §17)

1. **Confirmed end-to-end vs. partial observation:** `VULN-001`, `VULN-004`, `VULN-005`, `VULN-006`, `VULN-007`, `VULN-008`, `VULN-009`, and `VULN-010` are directly verified against live DNS/HTTP/DOM responses. `VULN-002` and `VULN-003` are verified as outdated vulnerable software versions across independent `readme.txt` and `?ver=` artifacts, with explicit distinction between unmet/unverified preconditions and live behavior.
2. **Evidence sufficiency:** Multi-resolver DoH (`1.1.1.1`, `8.8.8.8`), SHA-256 hashed HTTP captures across 100% of all 45 sitemap URLs (`EVD-022`, `EVD-024`), and multi-file plugin checks (`EVD-023`, `EVD-024`).
3. **False positives ruled out:** `/wp-config.php.bak` (JS anti-bot challenge), `/?s=` reflected XSS (HTML escaped), `/xmlrpc.php` (`403`), directory listings (`0B`), open registration (`302`), and privileged AI/MCP REST routes (`401`/`403`) were all eliminated cleanly (see `false-positives.md`).
4. **Scope discipline:** Zero active probing was conducted on `DISCOVERED_UNVERIFIED` subdomains (`ar.srgit.com`, `su.srgit.com`, `cpanel.*`, `srgit.in`), `THIRD_PARTY_EXCLUDED` domains (`studioux.in`, `unpkg.com`, Google Workspace, M365, Titan), or `OUT_OF_SCOPE_CONFIRMED` co-hosted tenants on `69.167.168.8`.
5. **Dual-factor version verification:** Plugin versions were corroborated via independent artifacts (`readme.txt` + `?ver=` query strings + HTML comments + `Last-Modified` timestamps), uncovering the minor `Max Mega Menu` `3.10.5` (`readme.txt`) vs `3.10.6` (`maxmegamenu.js`) discrepancy (both inside `<= 3.10.10`).
6. **Non-inflation check:** Related weaknesses share consolidated finding IDs (`VULN-003`, `VULN-005`, `VULN-007`, `VULN-009`) rather than fragmenting per header or per file.
7. **Distinguishing vulnerability status vs. attack path:** Full attack chains (e.g., email spoofing -> admin reflected XSS click -> plugin RCE) are modeled separately in `attack-path-analysis.md` and marked *Hypothesized Chain* unless each link is independently verified.

---

## Consolidated Confirmed Finding Records

### `VULN-001` — Complete Email Authentication & Anti-Spoofing Breakdown
- **Asset:** `srgit.com` (`AST-003`) | **Status:** Confirmed Vulnerability (`STRONG`, `TEST-001`)
- **Evidence:** `EVD-001b`, `EVD-008`, `EVD-021`
- **Technical Observation:** Public DNS `TXT` records at `srgit.com` across both `1.1.1.1` and `8.8.8.8` publish **two** separate `v=spf1` strings (`"v=spf1 include:spf.titan.email ~all"` and `"v=spf1 include:_spf.google.com -all"`), alongside `"MS=B8A0B9F60C510CC730CD9CD921767C01999E6692"`. Additionally, `_dmarc.srgit.com` returns no `DMARC` TXT record (`Status: 0`, Authority SOA only).
- **Security Impact:** Per RFC 7208 §3.2, multiple `v=spf1` records yield `PermError`. Combined with missing DMARC enforcement (`RFC 7489`), external attackers can forge visible `From: ...@srgit.com` headers in phishing or Business Email Compromise (BEC) messages targeting clients, vendors, and staff (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:N/SC:L/SI:H/SA:N` = **7.8 High**). Merging Google (`1` lookup) and Titan (`4` lookups) yields `5` total DNS lookups—well within RFC 7208's `10`-lookup ceiling.

### `VULN-002` — Outdated `Elementor Pro 4.2.1` (`CVE-2026-32475` Arbitrary File Upload — Precondition Unmet Externally)
- **Asset:** `https://www.srgit.com/` (`AST-002`) | **Status:** Confirmed Outdated Vulnerable Component (`STRONG`, `TEST-002`, `TEST-010`)
- **Evidence:** `EVD-018`, `EVD-022`, `EVD-024`
- **Technical Observation:** `elementor-pro` scripts load with `?ver=4.2.1` and `wp-content/plugins/elementor-pro/readme.txt` carries `Last-Modified: Mon, 03 Aug 2026`. `Elementor Pro <= 4.2.1` is affected by `CVE-2026-32475` (fixed in `4.2.2`, CVSS 3.x 9.0–9.8, actively exploited in the wild). Importantly, exhausting 100% of all **45 published sitemap URLs** (`30` in `EVD-022` + `15` blog posts in `EVD-024`) plus checking `/wp-content/uploads/elementor/forms/` (`404 Not Found`) proved **zero Elementor Pro Form upload widgets are currently published**.
- **Security Impact:** While immediate unauthenticated external exploitation is **not currently possible** due to the missing form-widget precondition, free `Elementor` updated to `4.2.3` while `Elementor Pro` remained frozen at `4.2.1` (classic expired/unlinked Pro license symptom). Publishing any Elementor file-upload form prior to upgrading would immediately expose the site to unauthenticated RCE (`Effective: 7.5 High`, `Upstream Advisory Base: 9.3 Critical`).

### `VULN-003` — Multiple Outdated WordPress Plugins with Known 2026 CVEs
- **Asset:** `https://www.srgit.com/` (`AST-002`) | **Status:** Confirmed Outdated Components (`STRONG`, `TEST-010`, `TEST-007`, `TEST-008`, `TEST-012`)
- **Evidence:** `EVD-018`, `EVD-023`, `EVD-024`
- **Technical Observation:** Six additional installed plugins carry verified version numbers inside disclosed 2026 vulnerability windows:
  - **Max Mega Menu `3.10.5` (`readme.txt`) / `3.10.6` (`maxmegamenu.js`):** Affected (`<= 3.10.10`) by `CVE-2026-134992` (Unauthenticated Stored XSS, fixed `3.10.11`).
  - **Elementor `4.2.3` (`readme.txt` & `?ver=4.2.3`):** Affected (`<= 4.3.5`) by `CVE-2026-109884` (Reflected XSS reported exploited), `CVE-2026-109883`, `CVE-2026-120850` (fixed `4.3.6`), and `CVE-2026-11905` (arbitrary attachment read Contributor+, fixed `4.2.4+`).
  - **Premium Addons for Elementor `4.11.117` (`readme.txt` & `?ver=4.11.117`):** Affected (`<= 4.11.119`) by `CVE-2026-131766` (Missing Authorization) and `CVE-2026-131743` / `129012` (Contributor+ Stored XSS, fixed `4.11.120`).
  - **Yoast SEO Premium `26.8` (`readme.txt` & HTML comment):** Affected (`< 28.9` / `< 27.6.1` / `<= 26.8`) by `CVE-2026-120413` (`/yoast/v1/get_head` private post metadata disclosure), `CVE-2026-10821` (Author+ `.htaccess` newline injection if file redirects enabled), and `CVE-2026-1293`.
  - **Ultimate Addons for Elementor `1.36.41` (`?ver=1.36.41`):** Affected (`<= 1.45.2`) by `CVE-2026-66688` (Contributor+ Stored XSS, fixed `1.45.2.1`).
  - **Contact Form 7 `6.1.7` (`readme.txt` & `?ver=6.1.7`):** Affected (`< 6.2.5`) by `CVE-2026-120406` / `120407` (non-public post mail-tag disclosure if special tags echoed).
- **Security Impact:** Combined pre-auth XSS/authorization exposure (`6.4 Medium`, `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:L/VA:N/SC:H/SI:H/SA:N`) and post-auth privilege-escalation risk (`CVE-2026-10821` `7.7 High`) warrant bundled `P1` remediation. Specific gadget endpoints were not fuzzed on production per RoE.

### `VULN-004` — Unauthenticated WordPress Administrator Username Enumeration
- **Asset:** `https://www.srgit.com/` (`AST-002`) | **Status:** Confirmed Weakness (`STRONG`, `TEST-003`)
- **Evidence:** `EVD-014-author-sitemap.xml`, `EVD-019`, `EVD-023`
- **Technical Observation:** Three independent unauthenticated channels disclose administrator account `id: 1`, `slug: admin`, `name: admin`, plus Gravatar hash and `url: https://srgit.in`: `/wp-json/wp/v2/users` (`200 OK`), `/?author=1` (`301` -> `/author/admin/`), and `/author-sitemap.xml` (`200 OK`). `/wp-login.php` is publicly reachable (`200 OK`).
- **Security Impact:** Eliminates username discovery overhead for targeted password guessing, credential stuffing, and spear-phishing against the `admin` superuser (`6.9 Medium`).

### `VULN-005` — Client-Side Supply-Chain Dependencies & Flagged Sibling Domain References
- **Asset:** `https://www.srgit.com/` (`AST-002`) | **Status:** Confirmed Weakness (`STRONG`, `TEST-005`)
- **Evidence:** `EVD-010`, `EVD-011`, `EVD-015`, `EVD-017`, `EVD-018`, `EVD-020`, `EVD-022`, `EVD-024`, VirusTotal passive lookup
- **Technical Observation:** (1) All **45 / 45** audited URLs embed `<script src="https://unpkg.com"></script>` with no pinned package/version, no SRI (`integrity`), and no CSP `script-src`; (2) `/`, `/home-changes/`, and `/home-2-2/` execute `@import url("https://studioux.in/mockupdesign/style.css");` from external domain `studioux.in` (`91.232.125.62`); (3) `robots.txt` (`Sitemap:` directives), `contact-us` (`og:image`), Yoast schema (`sameAs`), and 15+ posts/pages reference `srgit.in`, which is hosted on the same IP (`91.232.125.62`, NS `ns1/ns2.studioux.in`) and flagged **`3 malicious / 2 suspicious`** in VirusTotal (`2026-11-26`); (4) 13 `target="_blank"` homepage links omit `rel="noopener"`.
- **Security Impact:** Compromise or takeover of `studioux.in`, `srgit.in`, or an unpinned CDN target directly exposes visitor browsers to CSS/UI manipulation, redirection, or client-side script abuse while associating the corporate domain with VirusTotal-flagged infrastructure (`5.1 Medium`).

### `VULN-006` — Permissive REST API CORS `Origin` Reflection with Credentials
- **Asset:** `https://www.srgit.com/wp-json/` (`AST-002`) | **Status:** Confirmed Header Policy Weakness (`STRONG`, `TEST-006`)
- **Evidence:** `EVD-016`, `EVD-023`
- **Technical Observation:** Sending `Origin: https://untrusted-audit-check.example` to `/wp-json/` and `/wp-json/wp/v2/posts?per_page=1` returns `Access-Control-Allow-Origin: https://untrusted-audit-check.example`, `Access-Control-Allow-Credentials: true`, and `Access-Control-Allow-Methods: OPTIONS, GET, POST, PUT, PATCH, DELETE`.
- **Security Impact:** Excessive CORS trust originating from default WordPress `rest_send_cors_headers()`. Mitigated partially in core REST calls by `X-WP-Nonce` checks and browser `SameSite` cookie attributes, and no authenticated session was tested black-box (`2.1 Low`).

### `VULN-007` — Missing Front-End HTTP Security Headers & HSTS Across Public Pages
- **Asset:** `https://srgit.com/` & `https://www.srgit.com/` (`AST-001`, `AST-002`) | **Status:** Confirmed Hardening Gap (`STRONG`, `TEST-004`)
- **Evidence:** `EVD-005`, `EVD-010`, `EVD-015`, `EVD-022`, `EVD-023`, `EVD-024`
- **Technical Observation:** Across **45 / 45** public HTML pages and all HTTP/HTTPS `301` redirect hops, Apache emits **none** of `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `COOP`, `COEP`, or `CORP`. By contrast, `/wp-login.php` explicitly enforces `X-Frame-Options: SAMEORIGIN`, `CSP: frame-ancestors 'self'`, and `Referrer-Policy`.
- **Security Impact:** Public marketing/form pages remain frameable cross-origin (clickjacking), lack browser-cached HSTS downgrade prevention, and miss CSP mitigation against XSS/third-party script risks (`2.1 Low` technical CVSS; `P2` practical priority).

### `VULN-008` — Unprotected Lead-Generation Forms Missing Anti-Bot Controls
- **Asset:** `https://www.srgit.com/` (`AST-002`) | **Status:** Confirmed Control Gap (`STRONG` DOM evidence, `TEST-009`)
- **Evidence:** `EVD-015`, `EVD-018`, `EVD-022`
- **Technical Observation:** Contact Form 7 (`wpcf7-f2548`) renders on **22 public pages** (homepage, `/contact-us/`, `/about-us/`, `/services/*`, `/portfolio/`, `/home-2-2/`) with zero visible CAPTCHA, Cloudflare Turnstile, quiz, or honeypot protection in HTML/DOM. (Per RoE, no automated `POST` floods were sent to test backend rate limiting.)
- **Security Impact:** Enables automated lead-inbox flooding, outbound SMTP/mail-quota exhaustion, and CRM pollution (`6.9 Medium`).

### `VULN-009` — Excessive Public Route Schema, Version Files, & Leftover Draft Homepages
- **Asset:** `https://www.srgit.com/` (`AST-002`) | **Status:** Confirmed Hygiene / Reconnaissance Exposure (`STRONG`, `TEST-008`, `TEST-009`, `TEST-011`)
- **Evidence:** `EVD-014-page-sitemap.xml`, `EVD-016`, `EVD-019`, `EVD-022`, `EVD-023`, `EVD-024`
- **Technical Observation:** `/wp-json/` (`356 KB`) publicly exposes 421 routes across 21 namespaces (including `/angie/v1/super-admin/execute` route metadata); `/angie/v1` schema (`8,359B`) and `window.angiePlugin` (`1.1.19`) expose AI/MCP tooling (present even on `404` error pages); `/readme.html` (`200 OK`), `/license.txt` (`200 OK`), and 7 plugin `readme.txt` files expose exact component versions; three draft/revision homepages (`/home-page-changes/`, `/home-changes/`, `/home-2-2/`) remain live and indexed in `page-sitemap.xml`.
- **Security Impact:** Accelerates targeted reconnaissance and increases unintended frontend surface (`0.0 Informational / Low`).

### `VULN-010` — DNS Infrastructure Hardening Gaps (Absent `CAA` & Unsigned `DNSSEC`)
- **Asset:** `srgit.com` (`AST-003`) | **Status:** Confirmed Hardening Gap (`STRONG`, `TEST-001`)
- **Evidence:** `EVD-001b`, `EVD-002`, `EVD-008`
- **Technical Observation:** OrderBox DNS zone publishes zero `CAA` (Certification Authority Authorization) records restricting TLS CAs, and `delegationSigned` is `false` (DNSSEC unsigned).
- **Security Impact:** Increases exposure to unauthorized TLS certificate issuance by non-designated CAs and DNS cache-poisoning risks (`0.0 Informational / Low`).
