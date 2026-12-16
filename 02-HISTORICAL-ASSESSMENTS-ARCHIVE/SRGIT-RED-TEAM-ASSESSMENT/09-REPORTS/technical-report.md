# Technical Red Team Report — SRGIT (`https://srgit.com/`)

**Target:** `https://srgit.com/` -> `https://www.srgit.com/` (`69.167.168.8`) and `srgit.com` DNS Zone  
**Audience:** Developers, WordPress Administrators, DevOps & Infrastructure Engineers  
**Assessment Standard:** OWASP Top 10:2025 | OWASP ASVS v5.0.0 | OWASP WSTG v4.2 | OWASP API Security 2023 | FIRST CVSS v4.0  
**Integrity Legend (`main_prompt.md` §23):** Every finding strictly delineates **Observed**, **Tested**, **Confirmed**, **Inferred**, **Unverified**, and **Not Testable** aspects.

---

## Finding Index

| ID | Finding | Severity (CVSS 4.0) | Status | Priority |
|---|---|---|---|---|
| `VULN-001` | Email Authentication & Anti-Spoofing Breakdown (Duplicate SPF `PermError` & Missing DMARC) | High (`7.8`) | Confirmed | `P0` |
| `VULN-002` | Outdated `Elementor Pro 4.2.1` (`CVE-2026-32475` Arbitrary File Upload — Precondition Unmet Externally) | High (`7.5` Eff. / `9.3` Adv.) | Confirmed Outdated | `P0` |
| `VULN-003` | Multiple Outdated WordPress Plugins with Known 2026 CVEs (`6` Plugins) | Medium (`6.4` Pre-Auth / `7.7` Post-Auth) | Confirmed Outdated | `P1` |
| `VULN-004` | Unauthenticated Administrator Username Enumeration (`admin` via 3 Vectors) | Medium (`6.9`) | Confirmed | `P1` |
| `VULN-005` | Client-Side Supply-Chain Dependencies & Flagged Sibling Domain (`unpkg.com`, `studioux.in`, `srgit.in`, `target="_blank"`) | Medium (`5.1`) | Confirmed | `P1` |
| `VULN-006` | Permissive WordPress REST API CORS `Origin` Reflection with Credentials (`/wp-json/`) | Low (`2.1`) | Confirmed | `P2` |
| `VULN-007` | Missing Front-End HTTP Security Headers & HSTS Across Public Pages & Redirects | Low (`2.1`) | Confirmed | `P2` |
| `VULN-008` | Unprotected Contact Form 7 Lead Forms (`wpcf7-f2548`) Missing CAPTCHA / Anti-Bot Controls | Medium (`6.9`) | Confirmed | `P1` |
| `VULN-009` | Excessive Route Schema (`/wp-json/`, `/angie/v1`), Version Files (`readme.html`), & Draft Homepages | Informational (`0.0`) | Confirmed | `P3` |
| `VULN-010` | DNS Zone Hardening Gaps (Absent `CAA` & Unsigned `DNSSEC`) | Informational (`0.0`) | Confirmed | `P3` |

---

## `VULN-001`

**Finding ID:** `VULN-001`  
**Title:** Complete Email Authentication & Anti-Spoofing Breakdown (Duplicate SPF `PermError` and Missing DMARC Policy)  
**Severity:** High  
**CVSS 4.0:** `7.8` (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:N/SC:L/SI:H/SA:N`)  
**Affected asset:** `srgit.com` (`AST-003`)  
**Component:** DNS Zone `TXT` Records (`srgit.com` & `_dmarc.srgit.com`)  
**Status:** Confirmed  
**Evidence:** `EVD-001b`, `EVD-008`, `EVD-021`  

### 1. Description
`srgit.com` publishes two separate `v=spf1` SPF records simultaneously and lacks a DMARC record (`_dmarc.srgit.com`). Under RFC 7208 §3.2, two SPF records trigger a permanent error (`PermError`), leaving both SMTP envelope and visible `From:` email headers unprotected against exact-domain spoofing.

### 2. Root Cause
When migrating or adding a secondary email service alongside Google Workspace (`include:_spf.google.com`) and Titan Email (`include:spf.titan.email`), a second `TXT` record beginning with `v=spf1` was added in OrderBox DNS instead of merging into one `TXT` record, and no `_dmarc` `TXT` policy was published.

### 3. Attacker Perspective
- **Observed / Confirmed:** External attackers query public DNS, immediately detect `PermError` + absent DMARC, and can send forged mail claiming to come from `contact@srgit.com`, `payment.srgit.com` (exposed as SOA `rname`), or executive addresses directly to SRGIT clients/vendors.
- **Not Tested:** Live delivery of spoofed emails was strictly omitted under Rules of Engagement.

### 4. Preconditions
Standard RFC 7208/7489 receiving mail gateways verifying inbound messages for `@srgit.com` recipients.

### 5. Validation Evidence
Across both Cloudflare (`1.1.1.1`) and Google (`8.8.8.8`) DoH (`EVD-021`):
- `srgit.com` `TXT`:
  - `"MS=B8A0B9F60C510CC730CD9CD921767C01999E6692"`
  - `"v=spf1 include:_spf.google.com -all"`
  - `"v=spf1 include:spf.titan.email ~all"`
- `_dmarc.srgit.com` `TXT`: `Status: 0`, empty Answer section, Authority SOA `sunrise.mars.orderbox-dns.com. payment.srgit.com.`.
- Recursive lookup evaluation (`EVD-021`): `_spf.google.com` = `1` lookup + `spf.titan.email` = `4` lookups (`5` total < `10` RFC 7208 cap, `0` void lookups).

### 6. Security Impact
Complete breakdown of SPF enforcement (`PermError`) and absent DMARC (`RFC 7489`) allows arbitrary senders to spoof `@srgit.com` with high impact on downstream recipient communication integrity (`SI:H`).

### 7. Business Impact
High risk of client invoice fraud, partner credential phishing, brand impersonation, and legitimate email deliverability degradation.

### 8. Remediation
Delete the duplicate `v=spf1` records, replace them with a single consolidated SPF record covering only active mail senders, and publish `_dmarc.srgit.com`.

### 9. Implementation Guidance
In OrderBox / PDR authoritative DNS zone (`sunrise.*.orderbox-dns.com`):
```dns
; Option A: If BOTH Google Workspace and Titan Email actively send @srgit.com mail
srgit.com.        300 IN TXT "v=spf1 include:_spf.google.com include:spf.titan.email -all"

; Option B: If ONLY Google Workspace sends @srgit.com mail (retire Titan)
srgit.com.        300 IN TXT "v=spf1 include:_spf.google.com -all"

; Phase-in DMARC (monitor 14 days, then change p=quarantine -> p=reject)
_dmarc.srgit.com. 300 IN TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@srgit.com; adkim=r; aspf=r; pct=100; fo=1"
```
Also verify that WordPress (`Contact Form 7`) sends outbound notifications through authenticated Google Workspace SMTP (or authorized host) so legitimate inquiry mail passes SPF/DKIM before setting `p=reject`.

### 10. Fix Verification
```powershell
Resolve-DnsName -Name srgit.com -Type TXT -Server 1.1.1.1
Resolve-DnsName -Name _dmarc.srgit.com -Type TXT -Server 1.1.1.1
```
Verify **exactly one** `v=spf1` record and a valid `v=DMARC1` record on both `1.1.1.1` and `8.8.8.8`.

### 11. References
- RFC 7208 (SPF §3.2 Multiple DNS Records / `PermError`): https://www.rfc-editor.org/rfc/rfc7208
- RFC 7489 (DMARC): https://www.rfc-editor.org/rfc/rfc7489

---

## `VULN-002`

**Finding ID:** `VULN-002`  
**Title:** Outdated `Elementor Pro 4.2.1` (`CVE-2026-32475` Arbitrary File Upload — Upload Form Precondition Unmet Externally)  
**Severity:** High *(Effective Deployment-Adjusted)* / Critical *(Upstream Advisory Base)*  
**CVSS 4.0:** `7.5` (`CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`) | Upstream Advisory `9.3` (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`)  
**Affected asset:** `https://www.srgit.com/` (`AST-002`)  
**Component:** Plugin `elementor-pro` `4.2.1` (`/wp-content/plugins/elementor-pro/`)  
**Status:** Confirmed *(Outdated Vulnerable Component; Unauthenticated Upload Form Precondition Verified Absent Across 45/45 Sitemap URLs)*  
**Evidence:** `EVD-018`, `EVD-022`, `EVD-024`  

### 1. Description
Production serves `Elementor Pro 4.2.1`, which falls inside the affected range (`<= 4.2.1`) for `CVE-2026-32475`—an actively exploited unauthenticated arbitrary file upload flaw fixed in `4.2.2`. Exhaustive inspection of all 45 published URLs confirmed zero Elementor upload forms exist today, preventing active unauthenticated exploitation currently, but leaving critical latent exposure.

### 2. Root Cause
Commercial license key expiration/unlinking or manual ZIP inertia prevented `elementor-pro` (`4.2.1`, `Last-Modified: Mon, 03 Aug 2026`) from updating alongside free `Elementor` (`4.2.3`, `25 Aug 2026`).

### 3. Attacker Perspective
Automated scanners fingerprint `?ver=4.2.1` on public pages and probe for Elementor Form file-upload widgets to store executable PHP under `/wp-content/uploads/elementor/forms/`.

### 4. Preconditions
1. **Confirmed:** `Elementor Pro <= 4.2.1` installed (`4.2.1` verified).  
2. **Verified Absent Today:** Requires at least one published page with an Elementor Pro Form widget containing a File Upload field (`0/45` sitemap pages + `/uploads/elementor/forms/` `404`). Becomes immediately exploitable if any editor adds an upload form prior to patching.

### 5. Validation Evidence
- Observed `wp-content/plugins/elementor-pro/assets/js/frontend.min.js?ver=4.2.1` (`EVD-018`, `EVD-024`) and `elementor-pro/readme.txt` (`Last-Modified: Mon, 03 Aug 2026`, `EVD-024`).
- Tested **45 / 45** sitemap URLs (`30` pages/blog in `EVD-022` + `15` remaining blog posts in `EVD-024`): `has_elementor_form: false`, `has_file_upload_field: false` on every page; `/wp-content/uploads/elementor/forms/` returned `404 Not Found` (`EVD-022`).

### 6. Security Impact
If activated via an Elementor Upload Form, `CVE-2026-32475` yields unauthenticated Remote Code Execution (`VC:H/VI:H/VA:H`). Currently constrained (`AT:P/PR:H`) because a privileged site editor would need to create a form widget first.

### 7. Business Impact
Total web server and shared cPanel account compromise if any future page change uses an Elementor Pro upload form before patching.

### 8. Remediation
Renew/verify Elementor Pro license immediately and upgrade `Elementor Pro` past `4.2.2` (to current `4.3.x+` release), alongside hardening `/wp-content/uploads/`.

### 9. Implementation Guidance
1. Take a full cPanel/WordPress backup.
2. In WordPress Admin -> **Elementor -> License** -> reconnect active subscription and update `Elementor Pro` (or upload the signed release zip from `my.elementor.com`).
3. Create `/wp-content/uploads/.htaccess` to deny script execution inside media directories:
```apache
# Block PHP and script execution inside wp-content/uploads
<FilesMatch "\.(?i:php|phtml|phar|php[3-8]|cgi|pl|py|jsp|asp|sh)$">
    <IfModule mod_authz_core.c>
        Require all denied
    </IfModule>
    <IfModule !mod_authz_core.c>
        Order allow,deny
        Deny from all
    </IfModule>
</FilesMatch>
```

### 10. Fix Verification
Verify rendered HTML scripts load `elementor-pro/...?ver=<4.2.2+>` (`4.3.x+`) and verify PHP execution is blocked in `/wp-content/uploads/`.

### 11. References
- `CVE-2026-32475` / Patchstack Advisory (Published `2026-08-19`): https://patchstack.com/database/wordpress/plugin/elementor-pro/vulnerability/wordpress-elementor-pro-plugin-4-2-1-arbitrary-file-upload-vulnerability
- CWE-434 (Unrestricted Upload of File with Dangerous Type): https://cwe.mitre.org/data/definitions/434.html

---

## `VULN-003`

**Finding ID:** `VULN-003`  
**Title:** Multiple Outdated WordPress Plugins with Known 2026 Pre-Auth and Post-Auth CVEs  
**Severity:** Medium *(CVSS 4.0 Base)* / High `P1` Remediation Priority  
**CVSS 4.0:** `6.4` (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:L/VA:N/SC:H/SI:H/SA:N`) *(Note: Yoast `26.8` post-auth `.htaccess` `CVE-2026-10821` reaches `7.7 High`: `AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`)*  
**Affected asset:** `https://www.srgit.com/` (`AST-002`)  
**Component:** `megamenu` (`3.10.5`/`3.10.6`), `elementor` (`4.2.3`), `premium-addons-for-elementor` (`4.11.117`), `wordpress-seo-premium` (`26.8`), `ultimate-elementor` (`1.36.41`), `contact-form-7` (`6.1.7`)  
**Status:** Confirmed Outdated Versions *(Functional Gadget Routes Unverified / Post-Auth Untestable Externally)*  
**Evidence:** `EVD-018`, `EVD-023`, `EVD-024`  

### 1. Description
Six active WordPress plugins run versions affected by verified 2026 CVEs, spanning unauthenticated Stored/Reflected XSS, missing authorization, private post metadata disclosure, and post-authentication `.htaccess` injection.

### 2. Root Cause
Delayed plugin maintenance across August–November 2026 patch cycles. Notice `megamenu/readme.txt` reads `3.10.5` while `maxmegamenu.js` serves `?ver=3.10.6` (both inside vulnerable `<= 3.10.10`).

### 3. Attacker Perspective
- **Observed/Confirmed:** Plugin slugs and exact version numbers leak trivially via asset `?ver=` strings, HTML comments (`Yoast SEO Premium plugin v26.8`), and `readme.txt` files.
- **Unverified / Not Testable:** Production WAF rate limits and RoE rules barred intrusive fuzzing for exact Elementor/Megamenu XSS gadget triggers (`HYP-001`) or testing post-auth Contributor/Author CVEs (`HYP-002`, `HYP-003`).

### 4. Preconditions
- **Pre-Auth XSS (`CVE-2026-134992`, `CVE-2026-109884`, `CVE-2026-109883`):** Vulnerable widget/route active + admin/visitor interaction (`UI:P`) — amplified by absent CSP (`VULN-007`).
- **Yoast Private Head (`CVE-2026-120413`):** Requires knowing or guessing an unpublished draft URL slug.
- **Post-Auth RCE/XSS (`CVE-2026-10821`, `CVE-2026-66688`, `131743`, `120850`):** Requires compromised Author/Contributor role (registration confirmed disabled).

### 5. Validation Evidence
Corroborated cleanly across `readme.txt` (`EVD-023`, `EVD-024`) and DOM assets (`EVD-018`):
- `megamenu`: `readme.txt` `Stable tag: 3.10.5` / JS `?ver=3.10.6` -> `<= 3.10.10` (`CVE-2026-134992`, fixed `3.10.11`).
- `elementor`: `readme.txt` `4.2.3` & `?ver=4.2.3` -> `<= 4.3.5` (`CVE-2026-109884` actively exploited Reflected XSS, `CVE-2026-109883`, `CVE-2026-120850`, fixed `4.3.6`; `CVE-2026-11905` fixed `4.2.4+`).
- `premium-addons-for-elementor`: `readme.txt` `4.11.117` -> `<= 4.11.119` (`CVE-2026-131766`, `CVE-2026-131743`, `CVE-2026-129012`, fixed `4.11.120`).
- `wordpress-seo-premium`: `readme.txt` `26.8` & HTML comment -> `< 27.6.1` (`CVE-2026-10821`) & `< 28.9` (`CVE-2026-120413`) & `<= 26.8` (`CVE-2026-1293`). `/wp-json/yoast/v1/get_head` confirmed active (`200 OK`, `EVD-023`).
- `ultimate-elementor`: `?ver=1.36.41` -> `<= 1.45.2` (`CVE-2026-66688`, fixed `1.45.2.1`).
- `contact-form-7`: `readme.txt` `6.1.7` -> `< 6.2.5` (`CVE-2026-120406`/`120407`).

### 6. Security Impact
Reflected/Stored XSS against an authenticated administrator executes privileged DOM/XHR actions inside the WordPress session; missing authorization and Yoast redirect injection (`CVE-2026-10821`) risk post-auth server compromise.

### 7. Business Impact
High risk of administrative takeover, SEO-spam injection, or lead-capture disruption on an agency storefront.

### 8. Remediation
Upgrade all six plugins to patched releases, switch Yoast Redirects off Apache `.htaccess` mode, and harden `wp-config.php`.

### 9. Implementation Guidance
Target minimum versions (`>=`): `megamenu 3.10.11`, `elementor 4.3.6`, `premium-addons-for-elementor 4.11.120`, `wordpress-seo-premium 28.9`, `ultimate-elementor 1.45.2.1`, `contact-form-7 6.2.5`.  
In `wp-config.php` (above `/* That's all, stop editing! */`):
```php
// Disable built-in theme and plugin file editing from wp-admin
if ( ! defined( 'DISALLOW_FILE_EDIT' ) ) {
    define( 'DISALLOW_FILE_EDIT', true );
}
```
In Yoast SEO Premium -> **Redirects -> Settings**, select **PHP** redirect method instead of **Web server** (`.htaccess`) redirect generation.

### 10. Fix Verification
Inspect `/wp-content/plugins/*/readme.txt` (before hiding readme files) and DOM `?ver=` asset query strings post-cache purge to verify updated versions.

### 11. References
- `CVE-2026-134992` (Max Mega Menu): https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/megamenu/max-mega-menu-33-missing-authorization
- `CVE-2026-109884` (Elementor): https://rescuephp.com/news/elementor-4-3-6-exploited-reflected-xss-cve-2026-109884
- `CVE-2026-10821` (Yoast SEO Premium): https://www.sentinelone.com/vulnerability-database/cve-2026-10821
- `CVE-2026-120413` (Yoast SEO): https://securityonline.info/cve-watchtower/cve-2026-120413
- `CVE-2026-131766` (Premium Addons): https://radar.offseq.com/threat/cve-2026-131766-missing-authorization-in-leapworx-premium-addons-for-elementor-c598aa0c6e056115
- `CVE-2026-66688` (Ultimate Addons): https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/ultimate-elementor/ultimate-addons-for-elementor-1452-authenticated-contributor-stored-cross-site-scripting

---

## `VULN-004`

**Finding ID:** `VULN-004`  
**Title:** Unauthenticated WordPress Administrator Username Enumeration (`admin`) Across Three Vectors  
**Severity:** Medium  
**CVSS 4.0:** `6.9` (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N`)  
**Affected asset:** `https://www.srgit.com/` (`AST-002`)  
**Component:** `/wp-json/wp/v2/users`, `/?author=1`, `/author-sitemap.xml`, `/wp-login.php`  
**Status:** Confirmed  
**Evidence:** `EVD-014-author-sitemap.xml`, `EVD-019`, `EVD-023`  

### 1. Description
WordPress exposes administrator user account details (`id: 1`, `name: "admin"`, `slug: "admin"`, Gravatar hash) without authentication through three separate public channels while `/wp-login.php` remains publicly accessible.

### 2. Root Cause
Default WordPress REST user routes, author-query redirects, Yoast author sitemap generation, and using the legacy `admin` login username were left enabled without access filtering.

### 3. Attacker Perspective
Automated credential attackers immediately confirm `admin` is active and valid, bypassing username guessing and concentrating password/phishing effort directly on `admin`. *(Password spraying and MFA status were not tested per RoE.)*

### 4. Preconditions
None; all three enumeration vectors are accessible unauthenticated.

### 5. Validation Evidence
- `GET /wp-json/wp/v2/users` (`200 OK`, `8,222B`): reveals `id: 1`, `name: "admin"`, `slug: "admin"`, `url: "https://srgit.in"`.
- `GET /?author=1` (`301 Moved Permanently`): redirects to `https://www.srgit.com/author/admin/`.
- `GET /author-sitemap.xml` (`200 OK`): exposes `<loc>https://www.srgit.com/author/admin/</loc>`.

### 6. Security Impact
Lowers authentication attack complexity against privileged accounts (`VC:L`) and reveals legacy Gravatar email hashes.

### 7. Business Impact
Increases likelihood of administrative CMS takeover and brand defacement if credentials are reused or MFA is absent.

### 8. Remediation
Create a non-privileged display-only author or unique named administrator account, retire/delete `admin`, enable TOTP MFA on `/wp-login.php`, block unauthenticated `wp/v2/users`, disable `/?author=` redirects, and disable Yoast `author-sitemap.xml`.

### 9. Implementation Guidance
Deploy `/wp-content/mu-plugins/srgit-security-hardening.php` (combining `VULN-004` and `VULN-006` fixes):
```php
<?php
/**
 * Plugin Name: SRGIT Security Hardening
 * Description: Restricts unauthenticated user enumeration and third-party REST CORS reflection.
 */
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

// 1. Block unauthenticated REST user endpoints while preserving authenticated & CF7 REST routes
add_filter( 'rest_endpoints', function( $endpoints ) {
    if ( ! is_user_logged_in() ) {
        unset( $endpoints['/wp/v2/users'] );
        unset( $endpoints['/wp/v2/users/(?P<id>[\\d]+)'] );
    }
    return $endpoints;
} );

// 2. Prevent /?author=N and /author/* enumeration on public front-end
add_action( 'template_redirect', function() {
    if ( ! is_admin() && ( isset( $_GET['author'] ) || is_author() ) ) {
        wp_safe_redirect( home_url( '/' ), 301 );
        exit;
    }
} );

// 3. Exclude author archives from Yoast XML sitemaps (also disable Author Archives in Yoast Settings)
add_filter( 'wpseo_sitemap_exclude_author', '__return_empty_array' );
```

### 10. Fix Verification
Run unauthenticated `curl -i https://www.srgit.com/wp-json/wp/v2/users` (expect `404`/`401`/`403`), `curl -i "https://www.srgit.com/?author=1"` (expect redirect to `/` rather than `/author/admin/`), and verify `/author-sitemap.xml` returns `404`.

### 11. References
- OWASP WSTG-IDNT-04 (Testing for Account Enumeration): https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/03-Identity_Management_Testing/04-Testing_for_Account_Enumeration_and_Guessable_User_Account
- CWE-200: https://cwe.mitre.org/data/definitions/200.html

---

## `VULN-005`

**Finding ID:** `VULN-005`  
**Title:** Client-Side Supply-Chain Dependencies (`unpkg.com` Bare Tag, `studioux.in` CSS `@import`, VirusTotal-Flagged `srgit.in` Refs, `target="_blank"`)  
**Severity:** Medium  
**CVSS 4.0:** `5.1` (`CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:N/VI:L/VA:N/SC:L/SI:H/SA:N`)  
**Affected asset:** `https://www.srgit.com/` (`AST-002`)  
**Component:** HTML `<head>`/Templates, `/robots.txt`, Yoast Schema & OpenGraph, Homepage Widget CSS  
**Status:** Confirmed  
**Evidence:** `EVD-010`, `EVD-011`, `EVD-015`, `EVD-017`, `EVD-018`, `EVD-020`, `EVD-022`, `EVD-024`, VirusTotal `srgit.in`  

### 1. Description
Production pages incorporate unpinned, unverified third-party client-side assets and actively direct search crawlers and visitor browsers to external domain `studioux.in` and sibling domain `srgit.in`—the latter flagged as malicious by multiple security engines on VirusTotal.

### 2. Root Cause
Residual staging configuration (`robots.txt` pointing to `srgit.in`), copied Elementor HTML widgets importing remote mockup CSS (`studioux.in`), uncleaned `<script src="https://unpkg.com">`, and omitted `rel="noopener"` attributes.

### 3. Attacker Perspective
If an external domain expires, changes ownership, or is compromised (note `srgit.in` and `studioux.in` resolve to `91.232.125.62` and `srgit.in` carries `3 malicious / 2 suspicious` detections in VirusTotal on `2026-11-26`), malicious CSS overlays or script responses render inside `www.srgit.com` visitor browsers without SRI (`integrity`) or CSP controls. *(Active servers on `srgit.in` and `studioux.in` were NOT probed per RoE.)*

### 4. Preconditions
Visitor browser loads `www.srgit.com`; external asset source serves altered content (`AT:P`, `UI:P`).

### 5. Validation Evidence
- **45 / 45** URLs (`EVD-022`, `EVD-024`) contain `<script src="https://unpkg.com"></script>` (bare unpinned domain, zero SRI).
- `/`, `/home-changes/`, `/home-2-2/` include `@import url("https://studioux.in/mockupdesign/style.css");` (`EVD-018`, `EVD-022`).
- `robots.txt` declares `Sitemap: https://srgit.in/sitemap.xml` & `sitemap_1.xml` (`EVD-011`); `/contact-us/` `og:image`, Yoast `sameAs`, and 15+ posts/pages reference `srgit.in` (`EVD-015`, `EVD-022`, `EVD-024`).
- Homepage embeds `13` `target="_blank"` anchors omitting `rel="noopener"` (`EVD-024`).

### 6. Security Impact
External CSS/asset injection enables client-side UI manipulation (`SI:H`), phishing overlays, or cross-domain tracking, while `srgit.in` links trigger security-gateway blocks.

### 7. Business Impact
SEO indexation damage, enterprise visitor blocking by secure web gateways, and brand credibility damage.

### 8. Remediation
Replace `robots.txt`, remove the `unpkg.com` script tag, self-host needed CSS styles locally instead of importing `studioux.in`, scrub all `srgit.in` links/media, audit `srgit.in` separately for compromise cleanup, and add `rel="noopener noreferrer"` + SRI on external links/assets.

### 9. Implementation Guidance
1. Replace web root `/robots.txt`:
```text
User-agent: *
Disallow: /wp-admin/
Allow: /wp-admin/admin-ajax.php

Sitemap: https://www.srgit.com/sitemap_index.xml
```
2. Search Elementor Custom Code / Header-Footer templates and remove `<script src="https://unpkg.com"></script>`.
3. Inspect `@import url("https://studioux.in/mockupdesign/style.css");` inside the homepage Elementor HTML/CSS widget; copy only legitimate verified styles into child theme `style.css` and remove the external `@import`.
4. Upload `/contact-us/` icon locally, update Yoast `sameAs` + user `admin` Website URL (`https://www.srgit.com/`), and clean post references to `srgit.in`.

### 10. Fix Verification
Run a script/grep check across `/robots.txt` and all 45 sitemap URLs verifying `0` matches for `unpkg.com`, `studioux.in`, and `srgit.in`.

### 11. References
- CWE-829 (Inclusion of Functionality from Untrusted Control Sphere): https://cwe.mitre.org/data/definitions/829.html
- CWE-353 (Missing Support for Integrity Check): https://cwe.mitre.org/data/definitions/353.html
- MDN Subresource Integrity: https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity

---

## `VULN-006`

**Finding ID:** `VULN-006`  
**Title:** Permissive WordPress REST API CORS `Origin` Reflection with Credentials (`/wp-json/`)  
**Severity:** Low  
**CVSS 4.0:** `2.1` (`CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:L/VI:N/VA:N/SC:L/SI:N/SA:N`)  
**Affected asset:** `https://www.srgit.com/wp-json/` (`AST-002`)  
**Component:** WordPress REST API `rest_send_cors_headers()`  
**Status:** Confirmed  
**Evidence:** `EVD-016`, `EVD-023`  

### 1. Description
WordPress REST API endpoints reflect arbitrary untrusted `Origin` request headers verbatim into `Access-Control-Allow-Origin` accompanied by `Access-Control-Allow-Credentials: true`.

### 2. Root Cause
Core WordPress `rest_send_cors_headers()` echoes `get_http_origin()` with `ACAC: true` when no origin allowlist restriction is configured.

### 3. Attacker Perspective
If an authenticated administrator visits an untrusted site (`UI:A`), cross-origin `fetch(..., {credentials: "include"})` calls pass CORS prechecks (`ACAO` + `ACAC: true`). **Limitation:** WordPress REST cookie auth normally additionally enforces `X-WP-Nonce` on authenticated cookie requests, limiting standalone impact unless a custom endpoint or cookie route lacks nonce validation (`AT:P`).

### 4. Preconditions
Victim holds an active authenticated WordPress session without nonce/SameSite barrier blocking the specific endpoint and interacts with an untrusted origin (`UI:A`).

### 5. Validation Evidence
`EVD-023` (`test006_cors_posts` and `test006_cors_root`) with `Origin: https://untrusted-audit-check.example`:
- `Access-Control-Allow-Origin: https://untrusted-audit-check.example`
- `Access-Control-Allow-Methods: OPTIONS, GET, POST, PUT, PATCH, DELETE`
- `Access-Control-Allow-Credentials: true`
- `Vary: Origin,Accept-Encoding`

### 6. Security Impact
Breaks least-privilege cross-origin trust (`CWE-942`), weakening protection if any custom REST endpoint reads cookies without nonces.

### 7. Business Impact
Low standalone risk today; potential authenticated data/admin API leakage if combined with future REST customizations.

### 8. Remediation
Restrict WordPress REST CORS headers strictly to approved first-party origins via MU-plugin filter.

### 9. Implementation Guidance
Append inside `/wp-content/mu-plugins/srgit-security-hardening.php`:
```php
// Remove default permissive CORS reflection and enforce strict origin allowlist
remove_filter( 'rest_pre_serve_request', 'rest_send_cors_headers' );
add_filter( 'rest_pre_serve_request', function( $served, $result, $request, $server ) {
    $origin  = get_http_origin();
    $allowed = array( 'https://www.srgit.com', 'https://srgit.com' );

    header( 'Vary: Origin' );
    if ( $origin && in_array( $origin, $allowed, true ) ) {
        header( 'Access-Control-Allow-Origin: ' . esc_url_raw( $origin ) );
        header( 'Access-Control-Allow-Credentials: true' );
        header( 'Access-Control-Allow-Methods: OPTIONS, GET, POST' );
    }
    return $served;
}, 10, 4 );
```

### 10. Fix Verification
`curl -sD - -o NUL -H "Origin: https://untrusted-audit-check.example" https://www.srgit.com/wp-json/` — confirm `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials` are NOT returned.

### 11. References
- WordPress Developer Reference (`rest_send_cors_headers`): https://developer.wordpress.org/reference/functions/rest_send_cors_headers/
- CWE-942 (Permissive Cross-domain Policy with Untrusted Domains): https://cwe.mitre.org/data/definitions/942.html

---

## `VULN-007`

**Finding ID:** `VULN-007`  
**Title:** Complete Absence of Front-End HTTP Security Headers & HSTS Across Public Pages & Redirects  
**Severity:** Low *(CVSS 4.0 Base)* / `P2` Hardening Priority  
**CVSS 4.0:** `2.1` (`CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:N/VI:L/VA:N/SC:N/SI:L/SA:N`)  
**Affected asset:** `https://srgit.com/` (`AST-001`) & `https://www.srgit.com/` (`AST-002`)  
**Component:** Apache HTTP Server / `.htaccess` Response Headers  
**Status:** Confirmed  
**Evidence:** `EVD-005`, `EVD-010`, `EVD-015`, `EVD-022`, `EVD-023`, `EVD-024`  

### 1. Description
Every audited public HTML response (`45/45` URLs) and `301` redirect omits `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy`. Notably, `/wp-login.php` independently sends `X-Frame-Options: SAMEORIGIN` and `CSP: frame-ancestors 'self'`.

### 2. Root Cause
Default Apache / shared cPanel configuration lacks `mod_headers` security header rules for public WordPress pages.

### 3. Attacker Perspective
Public marketing and quote-form pages can be embedded inside external `<iframe>` UI-redressing overlays (clickjacking), initial `http://srgit.com/` connections remain susceptible to first-hop SSL stripping on untrusted Wi-Fi without HSTS caching, and scripts run without CSP bounds.

### 4. Preconditions
Attacker on local network path (SSL-strip before HTTPS cache) or victim lured to malicious framing site (`UI:A`).

### 5. Validation Evidence
`EVD-022` (30 pages) + `EVD-024` (15 posts + `http://srgit.com/`, `http://www.srgit.com/`, `https://srgit.com/` redirects): `present_sec_headers: {}` across all `45/45` public responses; `EVD-023` verified `wp-login.php` DOES set `XFO`, `CSP frame-ancestors 'self'`, and `Referrer-Policy`.

### 6. Security Impact
Eliminates browser-enforced defense-in-depth (`CWE-1021`, `CWE-693`) against clickjacking, MIME confusion, referrer leakage, and third-party XSS amplification.

### 7. Business Impact
Repeatedly flagged in enterprise customer vendor-security assessments and posture scans (`OWASP Top 10:2025 A02 Security Misconfiguration`).

### 8. Remediation
Configure standardized response headers in root Apache `.htaccess`, deploying CSP in `Report-Only` initially and ramping HSTS safely.

### 9. Implementation Guidance
Add inside root `.htaccess` (outside `# BEGIN WordPress` / `# END WordPress` markers):
```apache
<IfModule mod_headers.c>
    # Enable HSTS only over HTTPS; increase max-age to 31536000 after verification (omit includeSubDomains until ar/su/cpanel audited)
    Header always set Strict-Transport-Security "max-age=86400" "expr=%{HTTPS} == 'on'"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set X-Content-Type-Options "nosniff"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
    Header always set Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=()"

    # Stage 1: Monitor CSP in Report-Only before switching header name to Content-Security-Policy
    Header always set Content-Security-Policy-Report-Only "default-src 'self'; script-src 'self' 'unsafe-inline' cdn.jsdelivr.net challenges.cloudflare.com; style-src 'self' 'unsafe-inline' fonts.googleapis.com cdn.jsdelivr.net; font-src 'self' fonts.gstatic.com data:; img-src 'self' data: https:; connect-src 'self'; frame-ancestors 'self'; base-uri 'self'; form-action 'self';"
</IfModule>
```

### 10. Fix Verification
Run `curl.exe -sI https://www.srgit.com/` across homepage, subpages, and blog posts verifying presence of all configured headers and verify site functionality in browser DevTools Console without CSP blocks before converting `Content-Security-Policy-Report-Only` to enforcing `Content-Security-Policy`.

### 11. References
- OWASP Secure Headers Project: https://owasp.org/www-project-secure-headers/
- OWASP ASVS v5.0: https://owasp.org/www-project-application-security-verification-standard/
- CWE-1021 (Improper Restriction of Rendered UI Layers or Frames): https://cwe.mitre.org/data/definitions/1021.html

---

## `VULN-008`

**Finding ID:** `VULN-008`  
**Title:** Unprotected Lead-Generation Forms (`Contact Form 7 wpcf7-f2548`) Missing CAPTCHA / Anti-Bot Controls Across 22 Pages  
**Severity:** Medium  
**CVSS 4.0:** `6.9` (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:L/SC:N/SI:N/SA:N`)  
**Affected asset:** `https://www.srgit.com/` (`AST-002`)  
**Component:** Contact Form 7 `wpcf7-f2548` & `/wp-json/contact-form-7/v1/contact-forms/2548/feedback`  
**Status:** Confirmed *(DOM Lack of Anti-Bot Widget Verified; Server-Side Burst Rate Limit Untested per RoE)*  
**Evidence:** `EVD-015`, `EVD-018`, `EVD-022`  

### 1. Description
Contact Form 7 (`wpcf7-f2548`) is embedded across 22 public pages without any visible Cloudflare Turnstile, Google reCAPTCHA, quiz, or honeypot anti-bot verification control in rendered HTML.

### 2. Root Cause
No CAPTCHA/Turnstile integration keys were configured in Contact Form 7 -> Integration.

### 3. Attacker Perspective
Automated scripts can repeatedly invoke the CF7 feedback submission endpoint without solving human verification challenges, flooding `contact@srgit.com` and consuming outbound mail-relay quotas. *(No automated form POSTs were submitted per RoE.)*

### 4. Preconditions
None; forms are unauthenticated across homepage, services, about, portfolio, and contact pages.

### 5. Validation Evidence
Across `30` audited pages in `EVD-022`, **22** pages returned `has_wpcf7_form: true` with `has_captcha_or_honeypot: false`. `/wp-json/contact-form-7/v1/contact-forms/2548` definition endpoint properly returned `403` (`wpcf7_forbidden`, `EVD-023`), confirming schema read control while submission pages expose the public form directly.

### 6. Security Impact
Mail-queue/inbox flooding (`VA:L`), outbound SMTP reputation degradation, and automated noise obscuring real customer inquiries.

### 7. Business Impact
Missed sales leads, manual triage overhead, and risk of outbound corporate mail blacklisting if auto-responders fire on spoofed addresses.

### 8. Remediation
Enable Cloudflare Turnstile (recommended privacy-preserving default) or reCAPTCHA v3 on Contact Form 7 (`wpcf7-f2548`) plus server-side request throttling.

### 9. Implementation Guidance
1. Install official Cloudflare Turnstile Contact Form 7 integration (or built-in Turnstile plugin) and configure Turnstile Site/Secret Keys in WordPress Admin -> **Contact -> Integration**.
2. Add the verification tag inside Form ID `2548` above `[submit]`.
3. Add ModSecurity / hosting rate limit (e.g., max 5 `POST` requests/min per IP to `/wp-json/contact-form-7/v1/contact-forms/*/feedback`).

### 10. Fix Verification
Inspect `/contact-us/` and `/` HTML confirming `[turnstile]` markup (`cf-turnstile`) renders cleanly, and verify a single browser submission completes with valid challenge token while curl POST without token is rejected.

### 11. References
- Contact Form 7 Turnstile / reCAPTCHA Integration Docs: https://contactform7.com/integration-with-external-apis/
- OWASP API4:2023 (Unrestricted Resource Consumption): https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/

---

## `VULN-009`

**Finding ID:** `VULN-009`  
**Title:** Excessive Public Route Schema (`/wp-json/`, `/angie/v1`), Version Files (`readme.html`, `license.txt`, `readme.txt`), & Published Draft Homepages  
**Severity:** Informational (`0.0`) / Low Attack-Surface Hygiene (`P3`)  
**CVSS 4.0:** `0.0` (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:N/SI:N/SA:N`)  
**Affected asset:** `https://www.srgit.com/` (`AST-002`)  
**Component:** WordPress Root Static Files, `/wp-json/`, `angie`, Page Sitemap  
**Status:** Confirmed  
**Evidence:** `EVD-014-page-sitemap.xml`, `EVD-016`, `EVD-019`, `EVD-022`, `EVD-023`, `EVD-024`  

### 1. Description
Production exposes `/readme.html`, `/license.txt`, 7 plugin `readme.txt` files, inline `window.angiePlugin` metadata (even on `404` error responses), full `/wp-json/` (`421` routes) and `/angie/v1` schema (`8,359B`), and 3 leftover staging/revision homepages (`/home-page-changes/`, `/home-changes/`, `/home-2-2/`).

### 2. Root Cause
Default WordPress core/plugin static files remain world-readable, AI assistant plugins (`angie`, `elementor-mcp-composer`) are active in production, and superseded revision homepages stayed `Published`.

### 3. Attacker Perspective
Passive enumeration instantly inventories WordPress core dates (`18 Nov 2026`), every installed plugin version, and available admin/MCP route paths without triggering invasive scanners.

### 4. Preconditions
None (`GET` access).

### 5. Validation Evidence
- `/readme.html` (`200 OK`, `7,407B`), `/license.txt` (`200 OK`, `19,903B`), `wordpress-seo-premium/readme.txt` (`200 OK`, `Stable tag: 26.8`), `elementor/readme.txt` (`4.2.3`), `angie/readme.txt` (`1.1.19`), etc. (`EVD-019`, `EVD-023`, `EVD-024`).
- `/home-page-changes/`, `/home-changes/`, `/home-2-2/` return `200 OK` and appear in `page-sitemap.xml` (`EVD-022`).
- Note positive control: Tested privileged routes (`/angie/v1/token`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/abilities`, `/mcp-settings`) properly enforced `401`/`403` (`EVD-023`).

### 6. Security Impact
No direct confidential data exposure (`VC:N`); aids reconnaissance targeting outdated components and exposes unpolished draft templates.

### 7. Business Impact
Minor reputational/SEO dilution from draft pages and faster attacker targeting.

### 8. Remediation
Block static `readme`/`license` files in Apache, switch draft homepages to `Draft` + `301` redirect to `/`, and deactivate unused AI/MCP plugins (`angie`, `elementor-mcp-composer`, `mcp`).

### 9. Implementation Guidance
Add to root `.htaccess`:
```apache
# Deny external access to WordPress core and plugin documentation/version files
<FilesMatch "(?i)^(readme\.html|readme\.txt|license\.txt|changelog\.txt)$">
    <IfModule mod_authz_core.c>
        Require all denied
    </IfModule>
    <IfModule !mod_authz_core.c>
        Order allow,deny
        Deny from all
    </IfModule>
</FilesMatch>
```
In WordPress Admin -> **Pages**, unpublish `/home-page-changes/`, `/home-changes/`, `/home-2-2/` and set `301` redirects to `/` if externally linked; review **Plugins** to deactivate `angie` / `elementor-mcp-composer` if not required on live production.

### 10. Fix Verification
Verify `GET /readme.html`, `/license.txt`, and `/wp-content/plugins/elementor/readme.txt` return `403`/`404`, and `/home-changes/` returns `301`/`404`.

### 11. References
- WordPress Security Hardening Guide: https://developer.wordpress.org/advanced-administration/security/hardening/
- CWE-497 (Exposure of Sensitive System Information to an Unauthorized Control Sphere): https://cwe.mitre.org/data/definitions/497.html

---

## `VULN-010`

**Finding ID:** `VULN-010`  
**Title:** DNS Infrastructure Hardening Gaps (Absent DNS `CAA` Record and Unsigned `DNSSEC`)  
**Severity:** Informational (`0.0`) / `P3` Hardening  
**CVSS 4.0:** `0.0` (`CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:N/SC:N/SI:N/SA:N`)  
**Affected asset:** `srgit.com` (`AST-003`)  
**Component:** OrderBox Authoritative DNS (`CAA` and `DS`/`DNSKEY`)  
**Status:** Confirmed  
**Evidence:** `EVD-001b`, `EVD-002`, `EVD-008`  

### 1. Description
`srgit.com` lacks a DNS Certification Authority Authorization (`CAA`) record specifying permitted certificate issuers (`letsencrypt.org`) and operates an unsigned DNS zone (`delegationSigned: false`).

### 2. Root Cause
Standard domain registrar DNS setup without CAA authorization constraints or DNSSEC key signing enabled.

### 3. Attacker Perspective
Without `CAA`, any publicly trusted CA globally is technically unconstrained by DNS policy from issuing certificates for `srgit.com` if domain validation is tricked via BGP/DNS manipulation; without `DNSSEC`, DNS responses lack cryptographic authenticity.

### 4. Preconditions
Requires external CA issuance abuse or on-path DNS manipulation (`AC:H/AT:P`).

### 5. Validation Evidence
- `EVD-008` Cloudflare DoH: `srgit.com` `CAA`, `DS`, and `DNSKEY` queries returned empty Answer sections (`Status: 0`).
- `EVD-002` Verisign RDAP: `"secureDNS": {"delegationSigned": false}`.

### 6. Security Impact
No immediate exploit path on its own; weakens preventative certificate issuance governance and DNS authenticity controls.

### 7. Business Impact
Low operational impact today; strengthens compliance with enterprise vendor security questionnaires.

### 8. Remediation
Add a DNS `CAA` record authorizing Let's Encrypt (`letsencrypt.org`) and any cPanel/AutoSSL CA in use, and evaluate enabling `DNSSEC` in PDR Ltd. / OrderBox.

### 9. Implementation Guidance
In OrderBox DNS Zone Manager:
```dns
srgit.com.  3600 IN CAA 0 issue "letsencrypt.org"
srgit.com.  3600 IN CAA 0 issuewild "letsencrypt.org"
srgit.com.  3600 IN CAA 0 iodef "mailto:security@srgit.com"
```
*(Note: If Liquid Web cPanel AutoSSL occasionally switches between Let's Encrypt and Sectigo/cPanel PKI, confirm active AutoSSL provider in WHM/cPanel before restricting `CAA` strictly to `letsencrypt.org`.)*

### 10. Fix Verification
Run `Resolve-DnsName -Name srgit.com -Type CAA -Server 1.1.1.1` confirming `letsencrypt.org` appears cleanly.

### 11. References
- RFC 8659 (DNS Certification Authority Authorization — CAA): https://www.rfc-editor.org/rfc/rfc8659
- RFC 4033 (DNS Security Introduction — DNSSEC): https://www.rfc-editor.org/rfc/rfc4033
