# SRGIT V11 — Master Adversarial Security Assessment & Forensic Investigation Report

> **Document ID:** `SRGIT-V11-MASTER-01` | **Assessment Date:** `2026-12-03` (`Asia/Kolkata` +05:30)  
> **Primary Authorized Scope:** `https://srgit.com/`, `https://www.srgit.com/`, apex DNS `srgit.com` (`R1` External Read-Only Validation)  
> **Consolidated Workspace:** Integrates all V1/V2 historical evidence (`114` files in `SRGIT-RED-TEAM-ASSESSMENT/`), V8 empirical validations (`38` files in `SRGIT-V8-ADVERSARIAL-ASSESSMENT/`), and V11 forensic/attack-path/resilience modules (`SRGIT-V11-ADVERSARIAL-ASSESSMENT/`). Zero fabricated logs, zero unexecuted `R2`/`R3` claims, zero anti-bot bypass attempts.

---

## Executive Table of Contents
1. [Executive Verdict & Core Mandate Answer](#1-executive-verdict--core-mandate-answer)
2. [Scope, Classification Framework & Evidence Chain of Custody](#2-scope-classification-framework--evidence-chain-of-custody)
3. [First Priority: Previous Breach Forensic Reconstruction](#3-first-priority-previous-breach-forensic-reconstruction)
4. [External Attack Surface & Infrastructure Architecture](#4-external-attack-surface--infrastructure-architecture)
5. [Initial Access & Application Security Analysis](#5-initial-access--application-security-analysis)
6. [WordPress CMS, `22+` Plugins & `421`-Route REST API Review](#6-wordpress-cms-22-plugins--421-route-rest-api-review)
7. [Identity, Privilege & Multi-Provider Cloud Overlap](#7-identity-privilege--multi-provider-cloud-overlap)
8. [Internal Trust Boundaries, Shared Hosting & Data Protection](#8-internal-trust-boundaries-shared-hosting--data-protection)
9. [Anti-Bot Control & Defensive Resilience Investigation](#9-anti-bot-control--defensive-resilience-investigation)
10. [Prioritized Attack-Path Correlation & Blast Radius](#10-prioritized-attack-path-correlation--blast-radius)
11. [Controlled Adversary Emulation (`SCN-01`–`SCN-14`)](#11-controlled-adversary-emulation-scn-01scn-14)
12. [Detection, Logging & Incident Response Readiness](#12-detection-logging--incident-response-readiness)
13. [Prioritized Root-Cause Remediation & Verification Retest Plan](#13-prioritized-root-cause-remediation--verification-retest-plan)
14. [Unresolved Dependencies & Engagement Execution Status](#14-unresolved-dependencies--execution-status)

---

## 1. Executive Verdict & Core Mandate Answer

**Overall Residual Security Risk: `HIGH` (`Immediate P0/P1 Remediation Required`)**

SRGIT experienced a serious prior security incident involving unauthorized access and data theft. Following recovery, `www.srgit.com` runs current WordPress core **`7.1.5`** (`2026-11-18` release), scores **`0/92` clean** across VirusTotal vendors, rejects legacy `TLSv1.0`/`TLSv1.1`, blocks `/xmlrpc.php` (`403 Forbidden`), enforces `401`/`403`/`404` on **`46`** unauthenticated administrative/AI/MCP/PII REST routes, and triggers a hosting-tier JavaScript anti-bot gate on naive backup-file probing.

**However, recovery did NOT eliminate the systemic exposures that enable initial access, session compromise, server-side code execution, and data theft:**

1. **Direct External Brand & Staff Phishing Exposure (`P0`):** `srgit.com` publishes **two conflicting `v=spf1` records (`PermError`)** with **zero DMARC policy** (`_dmarc` absent), enabling anyone to spoof `@srgit.com` today without policy rejection or aggregate spoof telemetry (`EVD-V8-004`).
2. **Latent Critical (`9.0`) & Active-Exploit (`CVE-2026-120413`) Plugin Debt (`P0`/`P1`):** **`Elementor Pro 4.2.1`** (`CVE-2026-32475` unauth upload -> RCE, `5` PoCs / `2` weaponized) sits on production (blocked right now only because `0/54` crawled pages render a File Upload field), alongside **`Max Mega Menu 3.10.6`** (`CVE-2026-134992` CVSS `7.1`/`7.2` **Unauthenticated Stored XSS**), **`Yoast SEO Premium 26.8`** (`CVE-2026-120413` active wild exploits + `.htaccess` RCE `10821` + XSS `1293`/`3427`), outdated **`Elementor 4.2.3`**, **`Premium Addons 4.11.117`**, **`Image Optimizer 1.7.7`**, **`Ultimate Addons 1.36.41`**, **`CF7 6.1.7`**, and unverified dual **`the-plus-addons-for-elementor-page-builder` (Free) + `theplus_elementor_addon` (Pro)** loaded on `/services/` with cache-masking timestamp `?ver=1796066535`.
3. **Weak Identity Perimeter + One-Step AI PHP RCE Plane (`P1`):** A single disclosed **`admin`** login (`5` unauthenticated leak vectors), `/wp-login.php` with zero pre-auth MFA/CAPTCHA (`has_mfa_or_captcha_hint: false`), persistent **`Application Passwords` enabled** (`302`), overlapping **Microsoft 365 Managed Entra ID** + **Google Workspace** + **Titan** footprints, and **`Angie 1.1.19`** exposing REST arbitrary PHP execution (`/angie/v1/super-admin/execute` arg `code`) and arbitrary filesystem reads (`wp-config.php`) allow total takeover immediately upon credential compromise or admin XSS execution.
4. **Malicious Detections on Sibling Assets & Third-Party Links (`P1`):** Live VirusTotal intelligence flags **`srgit.in` (`3 malicious / 2 suspicious`, `2026-11-26`)**—which is actively embedded in `www.srgit.com` `robots.txt` and `admin` profile JSON—and **`ar.srgit.com` (`1 malicious`, `2026-05-07`)**, alongside external homepage `@import` CSS from `studioux.in` and bare `<script src="https://unpkg.com">` (`41` scripts, `0` SRI, `0` public HTML security headers).
5. **Previous Breach Reconstruction Verdict (`With Forensic Gaps`):** Because zero internal incident memos, server/WAF/WP/DB logs, IOCs, or credential-rotation records exist in the workspace (`FORENSIC GAP`), the exact historical initial-access vector cannot be proven beyond `UNVERIFIED HYPOTHESIS` across web-plugin, email/identity/M365/cPanel, and sibling-domain overlap paths—but live telemetry **confirms** core exposures remain open.

---

## 2. Scope, Classification Framework & Evidence Chain of Custody

### A. Epistemic Classification Standard (`§2` & `§10`)
- **Finding Validations:** `CONFIRMED` (empirically verified via live response/DNS/TLS/DOM), `CORROBORATED` (exact deployed version/header/schema paired with verified advisory), `INFERRED` (evidence-supported multi-step path not executed end-to-end), `UNVERIFIED` (missing version/code proof), `NOT TESTED` (requires missing `R2`/`R3`/SIEM/internal access).
- **Forensic Conclusions:** `CONFIRMED FACT`, `CORROBORATED FACT`, `PROBABLE EXPLANATION`, `UNVERIFIED HYPOTHESIS`, `FORENSIC GAP`.

### B. Cryptographic Chain of Custody (V8 Empirical Evidence + V1/V2 Baseline)

| Artifact ID | Location / Summary | SHA-256 Digest | Capture Mechanism |
|---|---|---|---|
| `EVD-V8-001` | [EVD-V8-001-virustotal-passive.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-001-virustotal-passive.json) | `fa1e24a471eed306a65e2095d4dcba5eabea1c974dbd2a20ee9a229b3467e287` | VirusTotal MCP (`8` indicators, `2026-12-02T18:43Z`) |
| `EVD-V8-002` | [EVD-V8-002-tavily-and-schema-audit.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-002-tavily-and-schema-audit.json) | `b618d20d0efd57dc638d9393c2852a6feae7465ae6d8e31adfd8061dc45f97df` | Tavily CVE Intel + full `EVD-016` schema audit |
| `EVD-V8-003` | [EVD-V8-003-chrome-devtools-live.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-003-chrome-devtools-live.json) | `1cbb3d8468119f369f0a9148ef79a83f0596f3d1a022277c2bfdf944d7020b9a` | Live Chrome `158` DOM + `54`-route REST sweep (`2026-12-03T14:08–13`) |
| `EVD-V8-004` | [EVD-V8-004-live-dns.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-004-live-dns.json) | `6308e9b2c7b509afaf58947d0763b2bd55e8a155809f163469860647b5087e99` | Live PowerShell `Resolve-DnsName` to OrderBox NS (`15:00`) |
| `EVD-V8-005` | [EVD-V8-005-live-curl-and-caa.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-005-live-curl-and-caa.json) | `aac028330340efff649eaa7b563c3878b954809d5e60f15e61357cd9a3062470` | Raw UDP DNS `Type 257` `CAA` + `curl.exe 8.22.0` CORS/HTTP (`15:01`) |
| `EVD-V8-006` | [EVD-V8-006-tls-hygiene-plugins.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-006-tls-hygiene-plugins.json) | `84a561973126487c8162fc251053cbeff9c526c40d2720e22063b6858406de98` | Live TLS matrix, `/xmlrpc.php 403`, `readme.html`, & JS anti-bot trigger |
| `EVD-001..029` | Under [SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/) | Tracked in `EVD-025` & `EVD-029` | Preserved RDAP, `crt.sh` (`132` certs), HTML (`6` pages), `/wp-json/` (`356,946` B), `EVD-019`–`028` |

---

## 3. First Priority: Previous Breach Forensic Reconstruction

### A. Incident Telemetry Availability (`15` Sources Audited)
Across all `152` V1/V2/V8 workspace files, **zero internal incident records** exist: incident memos, hosting-provider (Liquid Web) tickets, Apache access/error logs, WAF/cPanel/BotGuard logs, WP/M365/Google login logs, PHP `debug.log` (externally `404`), MySQL audit logs, WP Activity Logs, EDR/network flows, backup/restore snapshots, internal IOCs, and credential/salt-rotation records are **all `FORENSIC GAP`**.

### B. Hard Forensic Timeline (`2007` – `2026-12-03`)

| Timestamp (UTC) | Observed Artifact / Change Event | Status | Forensic Relevance |
|---|---|---|---|
| `2007-12-19T13:31:56Z` | `srgit.com` registered (`EVD-002`) | `CONFIRMED FACT` | Primary domain (expires `2026-12-19`). |
| `2014-02-18T07:14:00Z` | `srgit.in` registered (`EVD-027b`) | `CONFIRMED FACT` | Legacy domain embedded in `www.srgit.com` `robots.txt` & `admin` JSON. |
| `2018-02-07` | Earliest CT log entry for `srgit.com` (`EVD-003`, `132` entries) | `CONFIRMED FACT` | Exposes historical subdomains `ar.srgit.com`, `su.srgit.com`, `cpanel`, `webmail`, `mail`. |
| `2025-03-26T12:15:50Z` | `studioux.in` registered (`EVD-027c`); `contact-us` embeds `srgit.in/.../2025/03/icon-1.png` (`EVD-018`) | `CONFIRMED FACT` | `srgit.in` & `studioux.in` share NS `ns1/ns2.studioux.in` & IP `91.232.125.62`. |
| `2025-04-14T14:15:46Z` | `megamenu-pro` `readme.txt` (`2.4.2`) `Last-Modified` (`EVD-026`) | `CONFIRMED FACT` | Pro addon untouched for >19 months. |
| `2025-12-19` – `2026-01-14` | `srgit.com` RDAP `last changed`; OrderBox SOA serial `2026011403` (`EVD-002`, `V8-004`) | `CONFIRMED FACT` | SPF `PermError` & absent DMARC persisted after DNS updates. |
| `2026-05-04` – `2026-05-07` | VirusTotal flags `45.81.23.22` (`1 mal/1 susp`) & `ar.srgit.com` (`1/92` mal, `2026-05-07T11:47:42Z`) | `CONFIRMED FACT` | Vendor-flagged historical reputation on SRGIT subdomain. |
| `2026-10-06T11:59Z` | `image-optimization 1.7.7` & `pojo-accessibility 4.1.4` `Last-Modified` (`EVD-026`, `V8-005`) | `CONFIRMED FACT` | Vulnerable `1.7.7` build remained unpatched after recovery. |
| `2026-11-01T08:05:16Z` | Let's Encrypt `9`-SAN cert issued (`CN=webmail.srgit.com`, `EVD-V8-006`) | `CONFIRMED FACT` | Public web host & `cpanel.`/`webmail.` share one certificate/key lifecycle. |
| `2026-11-14` – `2026-11-18` | `marquee-addons 3.9.93` updated (`Nov 14`), latest media upload (`Nov 17`), **WordPress Core `7.1.5`** released (`Nov 18`) | `CONFIRMED FACT` | **Partial recovery signature:** WP core patched mid-Nov 2026, yet critical plugins (`Elementor Pro 4.2.1`, `Yoast 26.8`, `Elementor 4.2.3`, `MegaMenu 3.10.6`) remained outdated. |
| `2026-11-26` | VirusTotal records **`3 mal / 2 susp`** on `srgit.in` (`15:50Z`) & **`1 mal / 1 susp`** on `45.81.23.33` (`23:01Z`) | `CONFIRMED FACT` | Active external flags days before Dec 2026 audit. |
| `2026-11-30` (`?ver=1796066535`) | `/services/` loads `the-plus-addons` Free & Pro assets with cache-epoch `?ver=1796066535` (`EVD-015-services.html`) | `CONFIRMED FACT` | Asset-minifier/cache refresh just prior to assessment masking builds. |

### C. Candidate Breach Explanations (`UNVERIFIED HYPOTHESIS` vs `CONFIRMED FACT`)
- **Hypothesis 1 — Website Plugin Exploit -> PHP RCE & Lead/DB Theft (`UNVERIFIED HYPOTHESIS`):** Exploiting `Elementor Pro <= 4.2.1` (`CVE-2026-32475`, if upload widgets previously existed before recovery), `Yoast <= 26.8` (`CVE-2026-10821` / `120413`), `MegaMenu <= 3.10.10` (`CVE-2026-134992` XSS), or `The Plus Addons` (`CVE-2023-47178` LFI) -> followed by `Angie`/`elementor_snippet` persistence or `wp-config.php` + `form-submissions/export` theft (`CORROBORATED` target data surfaces exist today).
- **Hypothesis 2 — Non-Website Identity / Control-Plane Entry (`UNVERIFIED HYPOTHESIS`):** Compromise via spoofable `@srgit.com` phishing (`PermError` SPF + zero DMARC), password reuse/stuffing against disclosed `admin` (`/wp-login.php` no MFA/CAPTCHA), **M365 `Managed` Entra (`contact@srgit.com`, `EVD-019`)**, Google Workspace, or **`cpanel.srgit.com`** credentials—requiring zero WP exploit.
- **Hypothesis 3 — Sibling Infrastructure / Shared Hosting Overlap (`UNVERIFIED HYPOTHESIS`):** Lateral bleed or shared admin credentials across `srgit.in` (`3 mal/2 susp`), `studioux.in`, `ar.srgit.com` (`1 mal`), or shared Liquid Web server `69.167.168.8`.
- **Conclusive Finding:** **`CONFIRMED FACT`** that original exploitable weaknesses (`PermError` SPF, zero DMARC, `admin` enumeration, zero login CAPTCHA/MFA hint, enabled `Application Passwords`, `Angie 1.1.19` PHP `execute`, and unpatched CVE-matched plugins) **remain open today**.

---

## 4. External Attack Surface & Infrastructure Architecture

```mermaid
flowchart TB
    Ext["External Internet / Adversary (R1)"] --> DNS["OrderBox DNS (sunrise.*.orderbox-dns.com)<br/>Dual SPF PermError | No DMARC | No CAA | No DNSSEC"]
    Ext -->|"301 http/https"| Web["www.srgit.com (69.167.168.8 Apache / WP 7.1.5)<br/>TLSv1.3/1.2 (No TLS1.0/1.1) | No HSTS/CSP/SRI | xmlrpc 403"]
    Web -->|"9-SAN LE Cert CN=webmail.srgit.com"| cPanel["cpanel / webmail / webdisk / autoconfig.srgit.com"]
    Web -->|"robots.txt & admin profile link"| Sib["srgit.in (91.232.125.62)<br/>VT: 3 mal / 2 susp"]
    Web -->|"@import CSS"| Vend["studioux.in (91.232.125.62)<br/>& bare unpkg.com (CORB)"]
    Ext -.->|"Managed Entra Tenant"| M365["M365 (contact@srgit.com) + Google MX + Titan SPF"]
```

- **TLS & Certificate Proof (`EVD-V8-006`):** `srgit.com:443` & `www.srgit.com:443` default to `TLSv1.3` (`TLS_AES_256_GCM_SHA384`), support `TLSv1.2` (`ECDHE-RSA-AES256-GCM-SHA384`), reject `TLSv1.0`/`1.1` (`NO_CIPHERS_AVAILABLE`), and present a `9`-SAN Let's Encrypt certificate (`CN=webmail.srgit.com`, valid `Nov 1 2026–Jan 30 2027`, SHA-256 `7dc7d8b96d70ba3193120c6a8d1dce891f5dc3a381f35e5e1e7682d4241f45a9`).
- **DNS Verbatim Proof (`EVD-V8-004`, `005`):** TXT apex holds `"v=spf1 include:spf.titan.email ~all"` AND `"v=spf1 include:_spf.google.com -all"` (`PermError`), `"MS=B8A0B9F60C510CC730CD9CD921767C01999E6692"`, SOA RNAME `payment.srgit.com`, `_dmarc` SOA-null, raw UDP Type `257` `CAA` `ancount=0`, and `.com` NSEC3 unsigned DNSSEC proof.
- **Sitemap & Exposed Files (`EVD-014`, `018`, `019`, `023`, `026`, `V8-006`):** `54` URLs (`28` pages incl. leftover `/home-page-changes/`, `/home-changes/`, `/home-2-2/`; `17` posts; `8` categories; `1` author archive). `/readme.html` (`7,407` B), `/license.txt` (`19,903` B), `9` plugin `readme.txt` files, `/wp-cron.php` (`HEAD 200`), and `/wp-links-opml.php` (`200`) are public; `/.well-known/security.txt`, `/debug.log`, `/.git/HEAD`, `/.env`, `wp-config.php{~,.bak}` return `404`; `/xmlrpc.php` returns `403`.

---

## 5. Initial Access & Application Security Analysis

| Candidate Vector | Mechanism & Prerequisite | Mitigations Observed | Classification & Impact |
|---|---|---|---|
| **Email Spoofing (`V8-FND-01`)** | Dual `v=spf1` `PermError` + zero `_dmarc` (`EVD-V8-004`) | Receiver spam heuristics only | **`CONFIRMED`** (`DNS`) / **`NOT TESTED`** (`Mail`) — Client BEC / credential lure |
| **Unauth Stored XSS (`V8-FND-03`)** | `MegaMenu 3.10.6` (`CVE-2026-134992`, CVSS `7.1`/`7.2`) + zero `CSP` (`EVD-010`, `V8-002`) | Staging PoC not run (`R3`) | **`CORROBORATED`** (`E2`) — Admin browser compromise -> API RCE |
| **Conditional Upload RCE (`V8-FND-02`)** | `Elementor Pro 4.2.1` (`CVE-2026-32475`, CVSS `9.0`, `5` PoCs) | **`0/54` crawled URLs contain upload widgets** (`EVD-026`) | **`CORROBORATED`** (`Latent P0`) — Instant RCE if upload field is published |
| **Active Wild Metadata Leak (`V8-FND-04`)** | `Yoast 26.8` `/yoast/v1/get_head` (`200 OK` live `EVD-V8-003`, `CVE-2026-120413`) | Draft URL testing requires private test post (`R2`) | **`CORROBORATED`** — Private post metadata/SEO leak |
| **Login Stuffing / Phishing (`V8-FND-05`, `06`)** | Leaked `admin` (`5` vectors) + `/wp-login.php` (`has_mfa_or_captcha_hint: false`) | `/xmlrpc.php 403`; login sets `XFO: SAMEORIGIN` & `no-store` | **`CONFIRMED`** (`Surface`) / **`NOT TESTED`** (`Lockout/MFA`) |
| **Public CF7 Abuse (`V8-FND-10`)** | Form `#wpcf7-f2548-p4203-o1` has `"captcha_or_turnstile": false` (`EVD-V8-003`) | Server throttling unverified (`R2` rule against spam) | **`CONFIRMED`** (`DOM`) + `CF7 6.1.7` (`CVE-2026-120406`) |
| **Third-Party / Client Hygiene (`V8-FND-11`, `14`)** | `@import studioux.in/mockupdesign/style.css` (`200`), bare `<script src="https://unpkg.com">` (CORB), `0/41` SRI, `17/17` `_blank` missing `noopener`, `8` font CORS errors | Chrome CORB blocks bare `unpkg.com` | **`CONFIRMED`** — Missing headers & supply-chain drift |

*(Verified Positive Web Controls: `/?s=SRGITAUDIT7391%22test%27` safely HTML-escaped in `EVD-023`; `TRACE /` returns `405` in `EVD-026` & `EVD-V8-005`.)*

---

## 6. WordPress CMS, `22+` Plugins & `421`-Route REST API Review

### A. Plugin Stack Risk Matrix (`22+` Slugs Observed in `EVD-010`, `015-services`, `016`, `018`, `023`, `026`)
- **Confirmed Patched:** `WordPress Core 7.1.5` (current `2026-11-18` branch), `marquee-addons-for-elementor 3.9.93`, `pojo-accessibility 4.1.4`, `hello-elementor 3.4.6`. Also confirmed `Elementor 4.2.3` is **unaffected** by `CVE-2026-62062` (`4.3.0–4.3.1` only).
- **Vulnerable Version-Matched (`CORROBORATED`):** `elementor-pro 4.2.1` (`CVE-2026-32475`), `megamenu 3.10.6` (`CVE-2026-134992`) + `Pro 2.4.2`, `yoast-seo-premium 26.8` (`CVE-2026-120413`, `10821` `.htaccess` RCE, `1293`/`3427`), `elementor 4.2.3` (`CVE-2026-11905` `/elementor/v1/post` private `post_password` leak, `109883`, `104718`, `120850`), `premium-addons-for-elementor 4.11.117` (`CVE-2026-131766`, `131743`, `129012`), `image-optimization 1.7.7` (`CVE-2026-109889` Admin+ file deletion), `ultimate-elementor 1.36.41` (`CVE-2026-66688`), `contact-form-7 6.1.7` (`CVE-2026-120406`).
- **Architectural Multiplier (`CONFIRMED`):** `angie 1.1.19` (`window.angiePlugin` live + `/angie/v1/super-admin/{execute,read,list}`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/*`, `/elementor-mcp-composer/v1.0.19/*`).
- **Unverified Builds / Source (`UNVERIFIED`):** **`the-plus-addons-for-elementor-page-builder` (Free) & `theplus_elementor_addon` (Pro)** (`?ver=1796066535` on `/services/`; CVEs include `CVE-2026-116848 <= 6.5.3`, `CVE-2025-46434`, `CVE-2024-5341`, `CVE-2023-47178` LFI), **`cookiez`** (`cookie-law-info/readme.txt 404`; `CVE-2026-104719` `< 3.5.8` if outdated), and **`7` bespoke `1.0.0` add-ons** (`elementor-image-accordion`, `elementor-services-list`, `elementor-skin-steps`, `elementor-stacking-cards`, `mivon-hover-list`, `scalinghawk-smooth-scroll` w/ `lenis 1.1.18`, `work-process-elementor`).

### B. REST API Audit (`421` Routes, `21` Prefixes, `83` Sensitive-Arg Routes — `EVD-016` & `EVD-V8-003/005`)
- **Schema Totals (`421` Routes):** `wp` (`124`), `elementor` (`80`), `yoast` (`70`), `angie` (`31`), `cookiez` (`22`), `elementor-one` (`18`), `image-optimizer` (`16`), `ea11y` (`9`), `elementor-pro` (`8`), `wp-site-health` (`8`), `contact-form-7` (`6`), `wp-abilities` (`6`), `elementor-hello-elementor` (`5`), `wp-block-editor` (`4`), `oembed` (`3`), `elementor-mcp-composer` (`3`), `elementor-ai` (`2`), `bsf-core` (`2`), `mcp` (`2`), `/` (`1`), `/batch/v1` (`1`).
- **Critical Sensitive Parameters (`EVD-016`):** `angie/v1/super-admin/execute` (`code`), `angie/v1/super-admin/{read,list}` (`path`), `elementor/v1/{post,term,user}` (`keys_conversion_map`, `meta_query`, `is_public`), `elementor-pro/v1/collection-loop/loop-preview` (`query`), `yoast/v1/redirects/settings` (`disable_php_redirect`), `wp/v2/settings` (`ea11y_unfiltered_files_upload`), SSRF URI routes (`oembed/1.0/proxy`, `wp-block-editor/v1/url-details`, `yoast/v1/file_size`, `wp/v2/media POST url`).
- **Live Browser Verification (`54` `GET` Probes in `EVD-V8-003`):** **`46`** admin/AI/MCP/PII/SSRF endpoints properly returned `401`/`403`/`404` unauthenticated; **`8`** public routes returned `200 OK`, exposing `/wp/v2/elementor_snippet` (ID `16688`), `/wp/v2/search?search=test` (`?elementor_library=testimonials` ID `12915`), `/wp/v2/users` (`admin`), `/yoast/v1/get_head`, `/bsf-core/v1`, `/robots.txt` (`srgit.in`). Remaining **`131`** static `GET` endpoints halted cleanly when `EVD-V8-006` tripped the anti-bot gate.
- **Permissive CORS (`EVD-V8-005`):** Live `curl.exe` proved `OPTIONS /wp/v2/posts`, `GET /wp-json/` (`Origin: null`), and `401 /wp/v2/users/me` echo untrusted `Origin` + `Access-Control-Allow-Credentials: true` (partially mitigated for cookie auth by `X-WP-Nonce` unless same-origin XSS occurs).

---

## 7. Identity, Privilege & Multi-Provider Cloud Overlap

- **`admin` Exposure (`CONFIRMED`):** Exposed across `/wp/v2/users`, `/author/admin/`, `/author-sitemap.xml`, `oEmbed`, and RSS `<dc:creator>` (`?author=2` returns `404`), leaking `"url": "https://srgit.in"` and Gravatar SHA-256 `83283854...`.
- **Login & Token Controls (`CONFIRMED`):** `/wp-login.php` & `?action=lostpassword` expose `has_mfa_or_captcha_hint: false`; `/wp-admin/authorize-application.php` redirects (`302`), proving persistent `Basic Auth` REST **Application Passwords** remain enabled (allowing bypass of browser cookies, `X-WP-Nonce`, and future login-form MFA if approved/phished).
- **Overlapping Identity Footprint (`CONFIRMED`):** DNS (`EVD-V8-004`) + `EVD-019` (`login.microsoftonline.com/getuserrealm.srf?login=contact@srgit.com`) establish an active **`Managed` Microsoft 365 Entra ID tenant (`State: 4`)** for `srgit.com` alongside Google Workspace (`aspmx.l.google.com`, `mail.srgit.com` -> `ghs.google.com`), Titan Email (`spf.titan.email`), and cPanel (`cpanel.srgit.com`).
- **Role-Boundary Coverage:** Anonymous (`R1`) boundaries enforced on `46` checked sensitive endpoints; `Subscriber`, `Contributor`, `Author`, `Editor`, `Administrator`, M365, Google, and cPanel role checks are **`NOT TESTED`** (`no test identities supplied`).

---

## 8. Internal Trust Boundaries, Shared Hosting & Data Protection

- **Trust-Boundary Risks (`CONFIRMED`):** Public HTTPS (`www.srgit.com`) shares an IP (`69.167.168.8`, Liquid Web `host.creativethemes.co.in.`) and a single `9`-SAN Let's Encrypt certificate (`CN=webmail.srgit.com`) with `cpanel.` and `webmail.`; production HTML imports styles from third-party `studioux.in` (no SRI/CSP) and links flagged `srgit.in` (`3 mal / 2 susp`); OAuth/webhook routes exist for `angie`, `mcp`, `elementor-one`, `cookiez/v1/scan/webhook`, `ea11y`, and `yoast`.
- **Sensitive Data Exposure:** Lead exports (`elementor/v1/form-submissions/export`) and consent logs (`cookiez`) are `401` unauthenticated (`CONFIRMED`). Server config files (`wp-config.php~`, `.env`, `.git/HEAD`, `debug.log`) are external `404` (`CONFIRMED`), **but authenticated `angie/v1/super-admin/read` exposes arbitrary file reads over REST (`EVD-016`), and `wp/v2/settings` includes `ea11y_unfiltered_files_upload`**. Internal DB encryption, hosting CageFS/PHP isolation, backup integrity, synthetic data exposure counts, and controlled egress remain **`NOT TESTED`** (`OUT OF SCOPE` / missing prerequisites).

---

## 9. Anti-Bot Control & Defensive Resilience Investigation

Two separate empirical captures (`EVD-019` on `2026-12-02T09:39Z` and `EVD-V8-006` on `2026-12-03T09:40Z`) establish how the hosting anti-bot control works:

- **Exact Trigger Sequence (`CONFIRMED`):** Ordinary requests passed cleanly until `/wp-config.php.bak` (`EVD-019`) or `/wp-content/debug.log` -> `/.git/HEAD` -> `/wp-config.php~` -> `/wp-config.php.bak` (`EVD-V8-006`) were requested sequentially. Immediately at `/wp-config.php.bak` (`2026-12-02`) and `/wp-content/uploads/` (`2026-12-03`), the hosting layer intercepted requests for HTML, XML, TXT, JS, **and REST `/wp-json/*`** with:
  - Status **`HTTP/1.1 200 OK`**, `Content-Type: text/html; charset=utf-8`, `cf-edge-cache: no-cache`, per-response nonce CSP (`script-src 'nonce-...'`), `Cache-Control: private, no-cache, no-store, must-revalidate, max-age=0`, `~12.1 KB` body (`<title>One moment, please...</title>` + 5-second `window.location.reload()` loop).
- **Security & Operational Flaws Confirmed (`§5`):**
  1. **Misleading `HTTP 200 OK` + HTML on JSON/XML APIs:** Breaks legitimate API clients, webhooks, and uptime monitors (`HEAD` returns `200`, `0` B) and creates endless reload loops for JS-disabled callers.
  2. **Evasion by Stealth Browser Requests:** Chrome `158` running `54` sensitive/AI/MCP REST routes (`EVD-V8-003`) and `56` Mode B checks (`EVD-026`) triggered **`0` challenges**, proving the gate relies heavily on backup/VCS filename heuristics rather than exploit/API anomaly inspection.
  3. **Operator Visibility (`FORENSIC GAP`):** No WAF/SIEM logs exist to verify alerting or IP correlation. *(Note: Staging WAF tuning required; zero production bypass attempted.)*

---

## 10. Prioritized Attack-Path Correlation & Blast Radius

| Path ID | Entry -> Chain -> Impact | Related Findings | Validation & Confidence |
|---|---|---|---|
| **`AP-01`** | Unauth `MegaMenu 3.10.6` Stored XSS (`CVE-2026-134992`) + Zero `CSP` -> Hijack `admin` session / App Password -> `POST /angie/v1/super-admin/execute` PHP RCE & `wp-config.php` read | `V8-FND-03`, `05`, `06`, `13`, `14` | `INFERRED` \| **High** |
| **`AP-02`** | `@srgit.com` Spoofing (`PermError` SPF + No DMARC) OR `admin` password stuffing across `/wp-login.php`, M365, or `cpanel.srgit.com` -> BEC Fraud or Full Server Takeover | `V8-FND-01`, `05`, `06`, `15` | `CORROBORATED` (`Surface`) \| **High** |
| **`AP-03`** | `Elementor Pro 4.2.1` (`CVE-2026-32475` `9.0` RCE) -> Triggered immediately if any File Upload form widget is published (`0/54` pages today) | `V8-FND-02`, `15` | `CORROBORATED` (`Latent P0`) \| **High** |
| **`AP-04`** | `Yoast 26.8` Unauth Private Metadata Leak (`CVE-2026-120413`, wild exploits) + `Author+` `.htaccess` RCE (`CVE-2026-10821`) | `V8-FND-04` | `CORROBORATED` \| **High** |
| **`AP-05`** | `Contributor+` Account -> `Elementor 4.2.3` `post_password` leak (`CVE-2026-11905`) + XSS (`104718`, `129012`, `66688`, `The Plus Addons`) -> Admin Takeover | `V8-FND-07`, `08`, `12`, `V8-UNK-09` | `INFERRED` \| **High** |
| **`AP-06`** | Flagged `srgit.in` (`3 mal/2 susp`) + `studioux.in` `@import` CSS + `unpkg.com` + `0` SRI/CSP -> Client-side CSS/brand/SEO poisoning | `V8-FND-11`, `14` | `CORROBORATED` \| **Medium** |

---

## 11. Controlled Adversary Emulation (`SCN-01`–`SCN-14`)

- **Executed `R1` Production Scenarios (`CONFIRMED` Outcomes):**
  - `SCN-01`: `admin` identity enumeration across `5` vectors -> **`CONFIRMED FAILURE`** (`EVD-026`, `V8-003`).
  - `SCN-02`/`SCN-03`: Unauth probes on `angie/v1/super-admin/*`, `mcp`, `wp-abilities`, `form-submissions/export`, `cookiez` -> **`CONFIRMED ENFORCED`** (`46` routes `401`/`403`/`404`, `EVD-V8-003`).
  - `SCN-04`: Search `/?s=` escaping safe (`EVD-023`); `/wp/v2/elementor_snippet` (ID `16688`) & `/wp/v2/search` (`testimonials` ID `12915`) -> **`CONFIRMED LEAK`** (`EVD-V8-003`).
  - `SCN-05`: Untrusted `Origin` & `Origin: null` CORS with `ACAC: true` -> **`CONFIRMED FAILURE`** (`EVD-V8-005`).
  - `SCN-06`: OrderBox DNS `PermError` SPF + missing DMARC -> **`CONFIRMED FAILURE`** (`EVD-V8-004`).
  - `SCN-07`: `TLSv1.0`/`1.1` rejected (`EVD-V8-006`), `/xmlrpc.php 403`, `/readme.html`/`license.txt` `200`, JS anti-bot gate triggered on `.bak`/`.git`.
- **Queued `R2`/`R3` Staging Scenarios (`NOT TESTED` Pending Creds/Synthetic Corpus/Staging):** `SCN-08` (`Contributor` `CVE-2026-11905` draft/`post_password`), `SCN-09` (`Subscriber` matrix across all `421` routes), `SCN-10` (`Author` `.htaccess` `CVE-2026-10821`), `SCN-11` (`MegaMenu` XSS -> `Angie` RCE in staging), `SCN-12` (SSRF URI tests `wp/v2/media`, `oembed/proxy`, `url-details`, `file_size`), `SCN-13` (CF7 anti-bot/spoofed test mail receipt), `SCN-14` (SIEM alert SLA & revocation timing).

---

## 12. Detection, Logging & Incident Response Readiness

- **Verified Gaps:** Zero DMARC `rua=` spoof telemetry (`CONFIRMED`), zero pre-auth CAPTCHA/MFA signals on `/wp-login.php` (`CONFIRMED`), zero WAF triggers across `54` live Chrome REST probes (`CONFIRMED`), and complete absence of Apache/WAF/WP Activity Log/MySQL/SIEM/SOC runbooks (`FORENSIC GAP` / `NOT TESTED`).
- **Required Detections:** Off-host log shipping + real-time alerts on `/angie/v1/super-admin/*`, `/snippets/*/publish`, `/mcp/*`, `/wp-abilities/v1/*`, `application-passwords`, `/yoast/v1/redirects*`, `ea11y_unfiltered_files_upload`, `admin-ajax.php` multipart `.php` uploads, and `_dmarc` `rua=` failures.

---

## 13. Prioritized Root-Cause Remediation & Verification Retest Plan

| Rem ID | Priority | Root-Cause Action | Measurable Retest Criterion (`RT-01`–`RT-10`) |
|---|---|---|---|
| **`REM-01`** | **`P0` (Day 1–3)** | Merge SPF into **1** valid `v=spf1` record, align M365/Google/Titan DKIM, publish `_dmarc` (`p=quarantine` -> `p=reject` + `rua=`) | **`RT-01`:** Live DNS shows 1 valid SPF + `_dmarc`; test spoof mail rejected. |
| **`REM-02`** | **`P0` (Day 1–7)** | Upgrade `elementor-pro >= 4.2.2+` & `megamenu >= 3.10.11+` (`Pro` check); scan `uploads/` for webshells | **`RT-02`:** `?ver=` & `wp-cli` patched; `0` rogue `.php` files. |
| **`REM-03`** | **`P0`/`P1` (Day 1–7)** | **Breach Hygiene:** Rotate all WP/DB/salt/cPanel/M365/Google creds; enforce Admin MFA; disable `Application Passwords`; disable `Angie` Super Admin, `MCP`, & `wp-abilities` in prod | **`RT-03`:** Login requires 2FA; `authorize-application.php` & `angie`/`mcp` disabled (`404`/blocked). |
| **`REM-04`** | **`P1` (Day 7–14)** | Patch `yoast >= 28.9`, `elementor >= 4.3.6`, `premium-addons >= 4.11.120`, `image-optimization >= 1.7.8`, `uael >= 1.45.2.1`, `cf7 >= 6.2.5`; verify/update **The Plus Addons (`Free` + `Pro > 6.5.3`)** & `CookieYes >= 3.5.8`; audit `7` `1.0.0` addons | **`RT-02`/`RT-10`:** Versions verified & `Subscriber`/`Contributor`/`Author` staging matrix clean. |
| **`REM-05`** | **`P1` (Day 7–14)** | Retire `admin` username, block unauth `/wp/v2/users`, `/?author=`, `author-sitemap.xml`, sanitize `oEmbed`/RSS, clean `srgit.in` user URL | **`RT-04`:** All `5` identity vectors return `0` admin usernames (`401`/`403`/`404`). |
| **`REM-06`** | **`P1` (Day 7–21)** | Enable Cloudflare Turnstile/hCaptcha + rate-limiting on CF7 `#2548` & `/wp-login.php` | **`RT-05`:** Automated empty-token POST rejected cleanly. |
| **`REM-07`** | **`P1` (Day 7–21)** | Triage/clean `srgit.in` (`3 mal/2 susp`) & `ar.srgit.com` (`1 mal`); fix `/robots.txt`; remove `unpkg.com`; self-host `studioux.in` CSS; enforce `rel="noopener noreferrer"` | **`RT-06`:** `0` third-party refs/errors & clean VT re-checks. |
| **`REM-08`** | **`P2` (Day 21–45)** | Restrict REST CORS allowlist (remove `null`); deploy `HSTS`, `XCTO`, `XFO`, `Referrer-Policy`, `Permissions-Policy`, phased `CSP`, font CORS fix, & `SRI` | **`RT-07`:** Untrusted/null CORS denied; all headers + SRI verified (`0` console errors). |
| **`REM-09`** | **`P2`/`P3` (Day 30–60)** | Block `/readme.html`, `/license.txt`, `readme.txt`, `wp-links-opml.php`, direct `wp-cron.php`, leftover `home-*` pages, internal CPT `search`/`snippet`; separate cPanel cert SANs; add `security.txt`, `CAA`, `DNSSEC` | **`RT-08`:** Metadata `403`/`404`; valid `security.txt`, `CAA`, `DNSSEC`, isolated SAN cert. |
| **`REM-10`** | **`P2` (Day 30–60)** | Return `429`/`403` (not `200` HTML) on bot gates, inspect exploit patterns (`get_head`, upload POSTs), centralize SIEM alerting | **`RT-09`:** Staging WAF emits proper codes & `SCN-08`–`13` fire SIEM alerts (`SCN-14`). |

---

## 14. Unresolved Dependencies & Execution Status

- **Completed Independently (`First Cycle`):** Full workspace reconciliation (`114` V1/V2 + `38` V8 + `15` V11 module reports -> `V11` module index in [V11_EXECUTION_STATUS.md](V11_EXECUTION_STATUS.md)), external forensic timeline, two-day anti-bot control resilience review, `421`-route REST & `22+`-plugin reconciliation, and all external `R1` live browser/DNS/TLS/CORS/exposure checks.
- **Exact Missing Owner Inputs Blocking Deeper Proof:**
  1. Historical incident report, Apache/WAF logs, WP/DB audit logs, IOCs, backup & credential-rotation records (`§2`).
  2. Isolated **`R3` staging clone**, **`Subscriber`–`Administrator` test accounts**, synthetic sensitive dataset, test mailbox, egress receiver, & runner IP allowlist (`§4`, `§6`, remaining `131` static `GET` endpoints).
  3. SIEM/log access & written scope approvals for `srgit.in`, `ar.srgit.com`, `su.srgit.com`, internal networks, and cloud/M365/Google/cPanel accounts.
