# SRGIT V8 Full Technical Security Assessment (`21-FINAL-REPORTS/V8_FULL_TECHNICAL_ASSESSMENT.md`)

> **Engagement:** `ENG-SRGIT-V8` (`SRGIT V8 — Execution-Driven Adversarial Security Assessment`)  
> **Primary Authorized Target:** `https://srgit.com/`, `https://www.srgit.com/`, apex DNS `srgit.com` (`R1` external read-only scope)  
> **Assessment Date:** `2026-12-03` (verified against preserved `2026-12-02` `EVD-001`–`029` baseline + live `2026-12-03` VirusTotal/GitHub/Tavily/Chrome DevTools/DNS/`curl.exe`/TLS evidence `EVD-V8-001`–`EVD-V8-006`)

---

## 1. Detailed Scope, Environments & Methodology

- **Authorization & Separation (`SRGIT V8 §4`):** Strict separation enforced across `R1` (low-impact read-only production validation on `srgit.com`/`www.srgit.com`), `R2` (credentialed role testing — **`BLOCKED`**, no test accounts/mailbox), `R3` (staging/destructive PoCs & backup recovery — **`BLOCKED`**, no staging clone), Internal/Cloud IAM (`OUT OF SCOPE` — no hosts/VPN/cloud creds), and Related Domains (`srgit.in`, `ar.srgit.com`, `su.srgit.com` — `AUTHORIZATION REQUIRED`, passive OSINT only).
- **Rules of Engagement & Stop Condition Trigger (`EVD-V8-006`):** All active `R1` HTTP requests were single-threaded, read-only (`GET`/`HEAD`/`OPTIONS`), and paced (`>= 1.85s` delay). After probing sensitive filenames (`/.git/HEAD`, `/wp-config.php~`, `/wp-config.php.bak`, `404`), the origin hosting layer served a **`~12.1 KB` JS nonce/reload anti-bot challenge (`window.location.reload()`)** on all subsequent scripted requests (`/wp-content/uploads/` onward). Per RoE Stop Conditions and platform anti-bot policy, automated HTTP scripts halted immediately without solving, waiting out, or bypassing the gate, leaving `131` remaining static `GET` endpoints untested cleanly via CLI.
- **Validation Tooling Used:** `chrome-devtools` MCP (live Chrome `158` navigation, DOM/SRI/console, `54`-route same-origin `GET` sweep — `EVD-V8-003`), PowerShell `Resolve-DnsName` (`EVD-V8-004`), Python UDP raw DNS `Type 257` + `curl.exe 8.22.0` (`EVD-V8-005`), Python `ssl` handshake/protocol downgrade matrix (`EVD-V8-006`), `virustotal` & `github` MCPs (`EVD-V8-001`), and `tavily` CVE correlation + byte-offset auditing of `EVD-016`/`EVD-018` (`EVD-V8-002`).

---

## 2. Asset & REST API Attack-Surface Inventory

### A. Core Authorized Assets & Observed Infrastructure

| Asset ID | Target | Verified Technical Profile (`2026-12-03`) | Evidence |
|---|---|---|---|
| `AST-001` | `https://srgit.com/` | `http://` & `https://` -> `301` -> `https://www.srgit.com/`; `TLSv1.3` default (`TLS_AES_256_GCM_SHA384`), `TLSv1.2` supported, **`TLSv1.0`/`TLSv1.1` rejected**; `9`-SAN Let's Encrypt cert (`CN=webmail.srgit.com`, valid `Nov 1 2026–Jan 30 2027`, SHA-256 `7dc7d8b9...`, SANs include `cpanel.`, `webmail.`, `webdisk.`, `autoconfig.`, `autodiscover.`, `cpcalendars.`, `cpcontacts.`, `srgit.com`, `www.srgit.com`); `HSTS` absent | `EVD-V8-003`, `006` |
| `AST-002` | `https://www.srgit.com/` | WordPress `7.1.5` + `hello-elementor` `3.4.6` on shared Apache (`69.167.168.8`, `host.creativethemes.co.in.`); `54` indexed sitemap URLs (`28` pages incl. `home-page-changes`, `home-changes`, `home-2-2`; `17` posts; `8` categories; `1` author); `22+` plugin slugs/namespaces; `421` REST routes (`21` prefixes); VT `0/92` clean | `EVD-016`, `018`, `EVD-V8-001..006` |
| `AST-003` | `srgit.com` DNS | Authoritative OrderBox NS (`sunrise.{mars,earth,venus,mercury}.orderbox-dns.com`, `SOA 2026011403`, RNAME `payment.srgit.com`); Google MX (`aspmx.l.google.com`); **duplicate `v=spf1` records (`PermError`)** (`spf.titan.email` + `_spf.google.com`); absent `_dmarc`, `MTA-STS`, `TLSRPT`, `CAA` (`ancount=0`), unsigned `DNSSEC` | `EVD-027`, `EVD-V8-004`, `005` |

### B. Complete `421`-Route WordPress REST Surface (`EVD-016`, `21` Prefixes)

| Prefix | Total Routes | Highlighted Sensitive / Risk Routes Observed | Live `R1` Unauth Verification Status (`EVD-V8-003` + `026`) |
|---|---|---|---|
| `/wp` | `124` | `/users` (`200` `admin`), `/elementor_snippet` (`200` ID `16688`), `/search` (`200` `testimonials` ID `12915`), `/media` (`POST url` sideload), `/settings` (`ea11y_unfiltered_files_upload`), `/plugins`, `/themes`, `/templates*`, `/users/{id}/application-passwords*` | `/plugins`, `/themes`, `/templates`, `/template-parts`, `/settings`, `/users/me`, `/users/1/application-passwords` verified **`401`** |
| `/elementor` | `80` | `/post`, `/term`, `/user` (`is_public`, `keys_conversion_map`, `meta_query`), `/form-submissions/export`, `/notes*`, `/documents/{id}/media/import`, `/library/connect` (`token`) | `/post?is_public=false`, `/user`, `/forms`, `/globals`, `/site-editor/templates`, `/form-submissions*`, `/notes/users` verified **`401`** |
| `/yoast` | `70` | `/get_head` (`CVE-2026-120413`), `/file_size` (`url`), `/redirects*` (`CVE-2026-10821`, `disable_php_redirect`), `/ai_generator/*`, `/semrush/*`, `/wincher/*` | `/get_head?url=https://www.srgit.com/` **`200`**; `/redirects/list` & `/file_size` verified **`401`** |
| `/angie` | `31` | `/super-admin/execute` (`code`), `/super-admin/{read,list}` (`path`), `/snippets/{id}/files*`, `/wp-options*`, `/token`, `/dev-mode*` | `9` sampled endpoints (`/super-admin/{status,list,read}`, `/snippets`, `/wp-options*`, `/token`, `/dev-mode/status`, `/page-templates`) verified **`401`** |
| `/cookiez` | `22` | `/banner/geo` (`200`), `/scan/webhook`, `/settings/{get-settings,export-consent-logs,maxmind-license-key}`, `/cookie*`, `/script*` | `/banner/geo` **`200`**; `/get-settings`, `/export-consent-logs`, `/cookie`, `/script`, `/scan` **`401`**; `/get-consent-logs` **`404`** |
| `/elementor-one` | `18` | `/plugins/{slug}/{activate,deactivate,upgrade,migration/run}`, `/logs`, `/settings`, `/connect/*` | `/logs`, `/settings`, `/plugins` **`401`**; `/themes` **`404`** |
| `/image-optimizer` | `16` | `/backups/restore*` (`CVE-2026-109889`), `/optimize/*`, `/stats` | `/stats` **`401`**; `/backups` **`404`** |
| `/ea11y`, `/elementor-pro`, `/wp-site-health`, `/contact-form-7`, `/wp-abilities`, `/elementor-hello-elementor`, `/wp-block-editor`, `/oembed`, `/elementor-mcp-composer`, `/elementor-ai`, `/bsf-core`, `/mcp`, `/`, `/batch` | `60` | `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/abilities/*/run`, `/elementor-mcp-composer/v1.0.19/mcp-credentials`, `/elementor-pro/v1/collection-loop/loop-preview` (`query`), `/contact-form-7/v1/contact-forms`, `/oembed/1.0/proxy` (`url`), `/wp-block-editor/v1/url-details` (`url`), `/batch/v1` | Tested subset (`mcp`, `wp-abilities`, `elementor-mcp-composer`, `elementor-ai`, `elementor-hello-elementor`, `wp-site-health`, `oembed/proxy`, `url-details`, `contact-form-7`) returned **`401`/`403`/`404`**; `/bsf-core/v1` & `/oembed/embed` returned **`200`**; remaining `131` static `GET` endpoints halted cleanly per RoE (`EVD-V8-006`) |

---

## 3. Trust-Boundary & Attack-Path Diagram

```mermaid
flowchart LR
    Ext["External Actor (R1)"] -->|"No DMARC / Dual SPF PermError (P0)"| Spoof["Brand Spoofing & Phishing (@srgit.com)"]
    Ext -->|"Unauth CVE-2026-134992 XSS (MegaMenu 3.10.6)"| Browser["Admin Browser (Zero CSP / HSTS)"]
    Spoof -->|"No pre-auth MFA/CAPTCHA + leaked 'admin' (5 vectors)"| Login["/wp-login.php & App Passwords (302)"]
    Browser -->|"CORS ACAO+ACAC:true / Same-origin JS"| REST["/wp-json/* (421-route blueprint)"]
    Login -->|"Hijacked session or Basic Auth App Password"| REST
    REST -->|"Angie 1.1.19 Super Admin / MCP"| Exec["POST /angie/v1/super-admin/execute -> PHP RCE & wp-config Read"]
    Ext -->|"IF File Upload field published -> CVE-2026-32475"| RCE["Elementor Pro 4.2.1 (0/54 forms today)"]
```

---

## 4. Detailed Findings, Root-Cause Analysis, Severity & Technical Remediation

### A. Confirmed Findings (`V8-FND-01` through `V8-FND-15`)

| Finding ID | Vulnerability & Asset | Severity (`CVSS 4.0` / Native `3.1`) | Root Cause & Verification Evidence | Concrete Technical Remediation |
|---|---|---|---|---|
| **`V8-FND-01`** | Duplicate `v=spf1` (`PermError`) + Absent DMARC / MTA-STS / TLSRPT (`srgit.com`) | `6.3 Med` / **`P0`** | OrderBox DNS publishes two independent `v=spf1` records (`spf.titan.email` + `_spf.google.com`) and zero `_dmarc` TXT record (`EVD-027`, `EVD-V8-004`). Mail receivers fail SPF `PermError` and have no policy enforcing quarantine/reject. | Merge into a single `v=spf1` TXT record (`< 10` DNS lookups), deploy DKIM selectors across active mailers, and publish `_dmarc.srgit.com` (`p=quarantine; rua=...` -> `p=reject`). |
| **`V8-FND-02`** | `Elementor Pro 4.2.1` Unauth File Upload -> RCE (`CVE-2026-32475`) | `7.5 High` Eff. (`9.0 Crit`) / **`P0`** | Public assets expose `4.2.1` (`EVD-018`); `CVE-2026-32475` (`<= 4.2.1`, `5` PoCs / `2` weaponized) lacks file-type/path hardening in upload widgets. Mitigated currently because `0/54` crawled pages contain upload forms (`EVD-026`). | Upgrade immediately to **`>= 4.2.2+`** and inspect `/wp-content/uploads/` for rogue `.php` files. |
| **`V8-FND-03`** | `Max Mega Menu 3.10.6` Unauth Stored XSS (`CVE-2026-134992`) + Legacy `Pro 2.4.2` | `5.3 Med` (`7.1`/`7.2 High`) / **`P0`/`P1`** | `maxmegamenu.js?ver=3.10.6` (`EVD-018`) falls inside `<= 3.10.10` (`PR:N/UI:R/S:C`, insufficient sanitization allowing stored script execution in admin/user views). | Upgrade `megamenu` to **`>= 3.10.11+`**, renew/update `megamenu-pro` beyond `2.4.2`. |
| **`V8-FND-04`** | `Yoast SEO Premium 26.8` Multi-CVE (`CVE-2026-120413`, `10821`, `1293`, `3427`) | `7.7 High` post-auth (`120413`: `3.7`, active exploits) / **`P1`** | `26.8` (`EVD-018`) exposes `/yoast/v1/get_head` (`200 OK` live `EVD-V8-003`) without post-visibility validation (`120413`, tracked by CrowdSec Nov 25) and `/yoast/v1/redirects` (`CVE-2026-10821` `.htaccess` RCE) plus `1293`/`3427` XSS. | Upgrade immediately to **`>= 28.9+`** and ensure Apache `disable_php_redirect` / file redirect writes remain disabled. |
| **`V8-FND-05`** | Systemic Identity & `Angie 1.1.19` Super Admin / MCP RCE Plane (`NEW-V8-001`) | `2.3 Low` baseline *(Crit Post-Auth Multiplier)* / **`P1`** | `/wp-login.php` (`EVD-V8-003`) lacks visible pre-auth MFA/CAPTCHA (`has_mfa_or_captcha_hint: false`), `authorize-application.php` (`302`) leaves persistent `Basic Auth` REST tokens enabled, and `angie 1.1.19` registers `/angie/v1/super-admin/execute` (`code`), `read`/`list` (`path`), `wp-abilities/v1`, & `mcp` (`401` unauth verified `EVD-V8-003`). | Enforce hardware/TOTP MFA on Admins, disable Application Passwords via `wp_is_application_passwords_available`, and disable `Angie` Super Admin / MCP servers in production. |
| **`V8-FND-06`** | `admin` Username & Gravatar Disclosure (`5` Vectors) | `6.9 Med` / **`P1`** | `wp/v2/users?per_page=100` (`200 OK` live `EVD-V8-003`), `?author=1`, `/author/admin/`, `/author-sitemap.xml`, `oEmbed`, and `/feed/` expose sole `id:1` user `admin` + `srgit.in` URL + Gravatar SHA-256. | Disable unauthenticated `wp/v2/users`, retire `admin` username, disable author enumeration/archives, and sanitize `oEmbed`/RSS `<dc:creator>`. |
| **`V8-FND-07`** | `Elementor 4.2.3` (`CVE-2026-11905` Info Leak + `109883`/`104718`/`120850` XSS) | `5.1 Med` (`6.4–7.1`) / **`P1`** | `/elementor/v1/post` exposes vulnerable `is_public` & `keys_conversion_map` (`EVD-016`; `401` unauth `EVD-V8-003`), enabling `Contributor+` private post/password leaks (`<= 4.2.3`). Verified **`CVE-2026-62062` (`4.3.0–4.3.1`) does NOT affect `4.2.3`**. | Upgrade **`elementor >= 4.3.6+`**. |
| **`V8-FND-08`** | `Premium Addons 4.11.117` (`CVE-2026-131766`, `131743`, `129012`) | `6.3 Med` (`6.5`) / **`P1`** | Unpatched `4.11.117` (`EVD-018`) before `4.11.119/120` broken access control and Contributor+ Stored XSS fixes. | Upgrade **`>= 4.11.120+`**. |
| **`V8-FND-09`** | `Image Optimizer 1.7.7` File Deletion (`CVE-2026-109889`) | `5.9 Med` (`6.8`) / **`P1`** | Exposed `readme.txt` `1.7.7` (`EVD-026`, re-fetched `16,305` B `EVD-V8-005`) matches Admin+ path-traversal file deletion (`<= 1.7.7`). | Upgrade **`>= 1.7.8+`** and block `readme.txt` via Apache rules. |
| **`V8-FND-10`** | Contact Form 7 `wpcf7-f2548` Lacks Anti-Bot Challenge + `CF7 6.1.7` (`CVE-2026-120406`) | `6.3 Med` (`3.7`) / **`P1`** | Public CF7 lead forms lack Turnstile/honeypot (`EVD-018`, `EVD-V8-003`), and `6.1.7 < 6.2.5` misses mail-tag disclosure fix. | Add CF7 Turnstile/hCaptcha + throttling and upgrade **`>= 6.2.5+`**. |
| **`V8-FND-11`** | Sibling Malware Signals (`srgit.in`, `ar.srgit.com`) & Unpinned Client Assets | `2.3 Low` / **`P1`** | `robots.txt` & `admin` profile link `srgit.in` (`3 mal / 2 susp` VT `EVD-V8-001`), `ar.srgit.com` (`1 mal`), homepage loads `studioux.in/mockupdesign/style.css` (`200`, URL VT Unknown) and bare `<script src="https://unpkg.com/">` (CORB error), `17/17` `_blank` links lack `noopener` (`EVD-V8-003`). | Audit/clean `srgit.in` & `ar.srgit.com` separately, fix `robots.txt`, remove `unpkg.com`, self-host external CSS, add `rel="noopener noreferrer"`. |
| **`V8-FND-12`** | `UAE 1.36.41` Stored XSS (`CVE-2026-66688`) | `2.1 Low` / **`P1`** | `1.36.41 <= 1.45.2` (fixed `1.45.2.1`); older `CVE-2024-37455` already patched (`EVD-018`, `EVD-V8-002`). | Upgrade `ultimate-elementor` **`>= 1.45.2.1`**. |
| **`V8-FND-13`** | Permissive REST CORS Reflection (`Origin` & `null` + `ACAC: true`) | `2.1 Low` / **`P2`** | Live `curl.exe` (`EVD-V8-005`) confirmed `OPTIONS /wp/v2/posts`, `GET /wp-json/` (`Origin: null`), and `401 /users/me` echo arbitrary `Origin` with `ACAC: true`. | Replace wildcard `rest_send_cors_headers` with strict origin allowlist excluding `null`. |
| **`V8-FND-14`** | Absent Public HTTP Security Headers (`HSTS`, `CSP`, `XFO`, `XCTO`, `Referrer`, `Permissions`) & `0/41` SRI | `2.1 Low` / **`P2`** | Live Chrome (`EVD-V8-003`) & HTTP redirects (`EVD-V8-006`) confirmed `0` security headers on public HTML (`wp-login.php` enforces XFO/CSP/`no-store` only). | Deploy `HSTS`, `XCTO: nosniff`, `XFO: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, phased `CSP`, and `SRI`. |
| **`V8-FND-15`** | Reconnaissance & Hygiene Gaps (`readme.html`, `license.txt`, `421`-route schema, `opml`, `wp-cron`, missing `security.txt`/`CAA`/`DNSSEC`, `9`-SAN cert, `elementor_snippet`/`search` leaks) | `0.0 Info` / **`P3`** | Live verified `readme.html` (`7,407` B), `license.txt` (`19,903` B), `wp-links-opml.php`, `wp-cron.php`, `elementor_snippet` ID `16688`, `search` `?elementor_library=testimonials` (`EVD-V8-003/005/006`), missing `CAA`/`DNSSEC`/`security.txt`, and `9`-SAN cPanel TLS cert. | Block metadata files & direct `wp-cron.php`, restrict `/wp-json/` index/internal CPT search if unused, publish `security.txt` + DNS `CAA`/`DNSSEC`, and isolate cPanel cert SANs. |

### B. Verified Positive Controls & Unverified Risks

- **Positive Controls Confirmed Live:** WP `7.1.5` core currency; `46` admin/AI/MCP/SSRF REST routes return `401`/`403`/`404` (`EVD-V8-003`); `/xmlrpc.php` returns `403 Forbidden` (`EVD-V8-006`); `TLSv1.3` enforced & `TLSv1.0`/`TLSv1.1` rejected (`EVD-V8-006`); `/wp-login.php` sets `XFO`/`frame-ancestors`/`no-store`/`Secure; HttpOnly`; `0/54` crawled URLs host File Upload widgets; `TRACE /` `405`; `www.srgit.com` `0/92` clean on VT; and hosting WAF actively triggered a `~12.1 KB` JS anti-bot gate on sensitive-file probing (`EVD-V8-006`).
- **Key Unverified Risks (`V8-UNK-01`–`09`):** Dual **`the-plus-addons-for-elementor-page-builder` (Free) & `theplus_elementor_addon` (Pro)** (`V8-UNK-09`, loaded on `/services/` with `?ver=1796066535`, recent CVEs up to `CVE-2026-116848` & `CVE-2025-46434`, older LFI `CVE-2023-47178`), `CookieYes` (`cookiez`) build (`404`), `7` custom `1.0.0` add-ons, remaining `131` static `GET` routes halted by the anti-bot gate, all `R2` multi-role authorization checks (`CVE-2026-11905`, `10821`, SSRF), `R3` staging PoCs/backup recovery, and SIEM/audit logs. See [POTENTIAL_AND_UNVERIFIED_RISKS.md](../15-FINDINGS/POTENTIAL_AND_UNVERIFIED_RISKS.md) and [SCOPE_LIMITATIONS_AND_UNTESTED_AREAS.md](SCOPE_LIMITATIONS_AND_UNTESTED_AREAS.md).

---

## 5. Complete V8 Deliverable Index (`22` Directories, All Populated & Verified)

| Section | Report Link(s) | Phase Gate Status (`§18`) |
|---|---|---|
| `00` | [AUTHORIZATION_REGISTER.md](../00-ENGAGEMENT/AUTHORIZATION_REGISTER.md) \| [TOOL_AND_PREREQUISITE_BLOCKERS.md](../00-ENGAGEMENT/TOOL_AND_PREREQUISITE_BLOCKERS.md) \| [V8_TEST_REGISTER.md](../00-ENGAGEMENT/V8_TEST_REGISTER.md) | `Completed — evidence reviewed` |
| `01` | [INDEPENDENT_PRIOR_FINDINGS_REVIEW.md](../01-BASELINE/INDEPENDENT_PRIOR_FINDINGS_REVIEW.md) | `Completed — evidence reviewed` |
| `02` | [AUTHORIZED_ASSET_INVENTORY.md](../02-EXTERNAL-ATTACK-SURFACE/AUTHORIZED_ASSET_INVENTORY.md) \| [EXTERNAL_ATTACK_SURFACE_REPORT.md](../02-EXTERNAL-ATTACK-SURFACE/EXTERNAL_ATTACK_SURFACE_REPORT.md) | `Completed — evidence reviewed` |
| `03`–`05` | [UNAUTHENTICATED_ACCESS_ASSESSMENT.md](../03-UNAUTHENTICATED-ACCESS/UNAUTHENTICATED_ACCESS_ASSESSMENT.md) \| [AUTHENTICATION_AND_SESSION_REVIEW.md](../04-AUTHENTICATION/AUTHENTICATION_AND_SESSION_REVIEW.md) \| [AUTHORIZATION_AND_PRIVILEGE_BOUNDARY_REPORT.md](../05-AUTHORIZATION/AUTHORIZATION_AND_PRIVILEGE_BOUNDARY_REPORT.md) | `Completed with limitations` (`R2` blocked) |
| `06` | [API_SECURITY_AND_PERMISSION_MATRIX.md](../06-API/API_SECURITY_AND_PERMISSION_MATRIX.md) \| [API_SECURITY_ASSESSMENT.md](../06-API/API_SECURITY_ASSESSMENT.md) | `Completed with limitations` (`R2`/gate) |
| `07`–`10` | [WEB_APPLICATION_SECURITY_REVIEW.md](../07-WEB-APPLICATION/WEB_APPLICATION_SECURITY_REVIEW.md) \| [WORDPRESS_AND_PLUGIN_SECURITY_REVIEW.md](../08-WORDPRESS-CMS/WORDPRESS_AND_PLUGIN_SECURITY_REVIEW.md) \| [BUSINESS_LOGIC_SECURITY_REVIEW.md](../09-BUSINESS-LOGIC/BUSINESS_LOGIC_SECURITY_REVIEW.md) \| [FILE_HANDLING_SECURITY_REVIEW.md](../10-FILE-HANDLING/FILE_HANDLING_SECURITY_REVIEW.md) | `Completed with limitations` (`R2`/`R3`) |
| `11`–`12` | [INTERNAL_INFRASTRUCTURE_ASSESSMENT.md](../11-INTERNAL-INFRASTRUCTURE/INTERNAL_INFRASTRUCTURE_ASSESSMENT.md) \| [CLOUD_AND_INTEGRATION_SECURITY_REPORT.md](../12-CLOUD-AND-INTEGRATIONS/CLOUD_AND_INTEGRATION_SECURITY_REPORT.md) | `Not applicable — outside scope` / `Blocked — authorization required` |
| `13`–`15` | [ATTACK_PATH_AND_MAXIMUM_IMPACT_ANALYSIS.md](../13-ATTACK-PATHS/ATTACK_PATH_AND_MAXIMUM_IMPACT_ANALYSIS.md) \| [EVIDENCE_REGISTER.md](../14-EVIDENCE/EVIDENCE_REGISTER.md) \| [CONFIRMED_VULNERABILITIES.md](../15-FINDINGS/CONFIRMED_VULNERABILITIES.md) \| [POTENTIAL_AND_UNVERIFIED_RISKS.md](../15-FINDINGS/POTENTIAL_AND_UNVERIFIED_RISKS.md) \| [POSITIVE_SECURITY_CONTROLS.md](../15-FINDINGS/POSITIVE_SECURITY_CONTROLS.md) | `Completed — evidence reviewed` |
| `16`–`19` | [MAXIMUM_DATA_EXPOSURE_ASSESSMENT.md](../16-DATA-EXPOSURE/MAXIMUM_DATA_EXPOSURE_ASSESSMENT.md) \| [INTEGRITY_AVAILABILITY_RECOVERY_REPORT.md](../17-IMPACT/INTEGRITY_AVAILABILITY_RECOVERY_REPORT.md) \| [REMEDIATION_ROADMAP.md](../18-REMEDIATION/REMEDIATION_ROADMAP.md) \| [DETECTION_AND_RESPONSE_REPORT.md](../19-DETECTION/DETECTION_AND_RESPONSE_REPORT.md) | `Completed with limitations` / `Blocked — authorization required` |
| `20`–`21` | [INDEPENDENT_RETEST_PLAN.md](../20-RETEST/INDEPENDENT_RETEST_PLAN.md) \| [SCOPE_LIMITATIONS_AND_UNTESTED_AREAS.md](SCOPE_LIMITATIONS_AND_UNTESTED_AREAS.md) \| [LIVE_PRODUCTION_TEST_RESULTS.md](LIVE_PRODUCTION_TEST_RESULTS.md) \| [V8_FULL_TECHNICAL_ASSESSMENT.md](V8_FULL_TECHNICAL_ASSESSMENT.md) \| [V8_EXECUTIVE_SECURITY_REPORT.md](V8_EXECUTIVE_SECURITY_REPORT.md) | `Completed with limitations` (`RT-01`–`RT-07` ready for post-fix retest) |
