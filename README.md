<div align="center">

# SRGIT Website & External Infrastructure Security Assessment

**Evidence-Led Adversarial Assessment · Incident Reconstruction · Attack-Path Proof Pack · Hardening Blueprint**

[![Scope](https://img.shields.io/badge/RoE-ENG--SRGIT--2026--01_(R1_Read--Only)-0F172A?style=for-the-badge)](01-FINAL-ASSESSMENT-AND-PROOF-PACK/00-CONTROL/reference-roe/02-SRGIT-Rules-of-Engagement-V12.md)
[![Live Mutation](https://img.shields.io/badge/Live_Site_Changes-ZERO_MODIFIED-16A34A?style=for-the-badge)](SECURITY.md)
[![QA Verdict](https://img.shields.io/badge/Automated_QA-9%2F9_ALL__PASS-0284C7?style=for-the-badge)](01-FINAL-ASSESSMENT-AND-PROOF-PACK/15-QA/REPORT-QA-RESULTS.md)
[![Evidence Chain](https://img.shields.io/badge/Evidence_Custody-75_SHA--256_Verified-4F46E5?style=for-the-badge)](01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv)
[![Attack Paths](https://img.shields.io/badge/Attack_Paths-12_Paths_%2F_36_Transition_Cards-D97706?style=for-the-badge)](01-FINAL-ASSESSMENT-AND-PROOF-PACK/10-ATTACK-PATH-VALIDATION/AP-01-AP-12-REGISTER.csv)
[![CVEs Reconciled](https://img.shields.io/badge/CVE_Intelligence-25_Verified_(0_Placeholders)-DC2626?style=for-the-badge)](01-FINAL-ASSESSMENT-AND-PROOF-PACK/04-VULNERABILITY-INTELLIGENCE/ADVISORY-APPLICABILITY-MATRIX.csv)

*Prepared for **SRGIT** (`https://srgit.com/`, `https://www.srgit.com/`, and authoritative DNS `srgit.com`) and shared as an authorized portfolio showcase with client consent. Every claim below traces directly to SHA-256 hashed captures, live DNS/TLS/HTTP responses, static bundle audits, and Chromium browser proofs — with **zero hypothetical findings** and **zero unauthorized production exploitation**.*

[Executive Slide Deck (PDF)](SRGIT%20Security%20Assessment_PPT.pdf) · [Master Report (PDF)](SRGIT_Security_Assessment_Report.pdf) · [Master Report (English MD)](SRGIT_Security_Assessment_markdown_file.md) · [Master Report (Hinglish MD)](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/SRGIT-MASTER-HINGLISH-SECURITY-REPORT.md) · [Hardening Implementation Pack](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md) · [Attack-Path Register](01-FINAL-ASSESSMENT-AND-PROOF-PACK/10-ATTACK-PATH-VALIDATION/AP-01-AP-12-REGISTER.csv)

</div>

---

> [!CAUTION]
> **URGENT OPERATIONAL DEADLINE — DOMAIN EXPIRES ON `2026-12-19` (`3` DAYS FROM `2026-12-16`):**
> Direct Verisign RDAP telemetry ([EVD-V19-001](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-001-rdap-live.json)) proves **`srgit.com`** is set to expire **`2026-12-19T13:31:56Z`**. Without verified renewal and payment before expiration, the public website, TLS certificates, and all `@srgit.com` Google Workspace mail face total outage and third-party drop-catching risk. Treat **`REM-08`** alongside **`REM-01`** (DNS `SPF PermError` + absent `DMARC`) as immediate `P0` actions.

---

## Executive Snapshot — The Two Realities of `www.srgit.com`

Instead of running a single noisy scanner and dumping a generic PDF, this engagement evolved across **five audited assessment phases (`V1/V2 -> V8 -> V11 -> V12 -> V19`)** into a single cryptographically reconciled proof package. Live checks (`2026-12-02` – `2026-12-05 IST`) uncovered **two sharply contrasting security postures** operating side-by-side:

<table>
<tr>
<td width="50%" valign="top">

### What Is Working Well Today (Verified Controls)
- **Clean Public Reputation:** Production host `www.srgit.com` (`91.232.125.62` — Hosting-Heroes, UK) and `studioux.in` root score **`0 / 92` Clean** on VirusTotal ([EVD-V19-003](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-003-virustotal-live.json)).
- **WordPress Core Patched:** Running **`WordPress 7.1.5`** (`2026-11-18` build, `20` security fixes).
- **Strong TLS Transport:** Strictly negotiates **`TLSv1.3` (`TLS_AES_256_GCM_SHA384`, ALPN `h2`)** and **`TLSv1.2` AEAD** while rejecting `RC4`, `3DES`, `CBC`, and static-RSA ([EVD-V19-014](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-014-tls-ciphers-and-dns-mx.json)).
- **Unauth API Guard Holds on Probed Sensitive Routes:** **`46 / 73`** directly probed REST endpoints (including `/angie/v1/super-admin/*`, `/mcp/*`, `/wp-abilities/v1/*`, `/elementor/v1/post`, `/yoast/v1/redirects`) strictly return **`401` / `403` / `404`**; `/xmlrpc.php` returns **`403`**; `/wp-content/uploads/` returns **`404`**.
- **Critical `9.0` Precondition Absent Publicly:** Across all **`54 / 54`** crawled sitemap pages, **`0` `<input type="file">`** widgets exist (`AP-03-T02` disproved on current public pages).
- **Custom Plugins Front-End Clean:** Static review of **`7`** bespoke `1.0.0` add-on JS/CSS bundles found **`0`** secrets, `eval()`, or malicious URLs ([EVD-V19-013](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-013-custom-js-and-rest-audit.json), [EVD-V19-015](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-015-remaining-custom-assets-audit.json)).

</td>
<td width="50%" valign="top">

### Active Risks & Attack Enablers (Verified `P0`–`P2`)
- **Imminent Domain Expiry (`P0`):** `srgit.com` expires **`2026-12-19T13:31:56Z`**, with `DNSSEC` unsigned and `CAA = 0` ([EVD-V19-002B](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-002B-caa-dnssec-live.json)).
- **Broken Email Authentication (`P0`):** Authoritative OrderBox NS serves **two conflicting `v=spf1` records** (`PermError` per RFC 7208) and **no `_dmarc` policy**, leaving `@srgit.com` exposed to BEC/spoofing while all `7` MX route to Google Workspace ([EVD-V19-002](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-002-dns-live.json)).
- **Core Updated, Plugins Left Vulnerable (`P0`/`P1`):** `Elementor Pro 4.2.1` (`CVE-2026-32475` `9.0`), `Max Mega Menu 3.10.6` (`CVE-2026-134992` `7.1` XSS) + stale **`Pro 2.4.2`** (`jquery_html=2` sinks), `Yoast SEO Premium 26.8` (`CVE-2026-120413` `get_head` `200 OK` + `.htaccess` RCE `10821`), `Elementor Core 4.2.3` (`CVE-2026-109883` **`7.1` Unauth `PR:N` XSS**), `Image Optimizer 1.7.7`, `Premium Addons 4.11.117`, `UAE 1.36.41`, and `CF7 6.1.7`.
- **Obscured Plugin Blind-Spot (`V8-UNK-09`):** `The Plus Addons` masks its version with a rotating epoch (`?ver=1796301866`) behind an edge bot gate — prior versions carry **`8.6 / 8.8 HIGH` LFI CVEs**.
- **Soft Login & Super-Admin Control Plane (`P1`):** `admin` leaks on **`5`** public endpoints, `/wp-login.php` shows `0` visible MFA/CAPTCHA, `Application Passwords` active (`302`), and **`Angie 1.1.19`** registers `/angie/v1/super-admin/execute` (`code`).
- **Browser Supply Chain & Headers (`P1`/`P2`):** **`0 / 6`** HTTP security headers on HTML and all `4` `301` redirect hops, arbitrary + `Origin: null` CORS reflection with `ACAC: true`, `robots.txt` pointing to VT-flagged **`srgit.in` (`3/92`)**, `@import studioux.in`, `0 / 41` SRI, and **`16`** live console font CORS errors.

</td>
</tr>
</table>

<p align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_01_risk_and_proof_matrix.png" alt="SRGIT Finding Risk and Proof Level Matrix" width="96%"/>
</p>

---

## Engagement Telemetry & Reconciliation Ledger

Every metric in this delivery package was cross-checked by an automated QA suite ([REPORT-QA-RESULTS.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/15-QA/REPORT-QA-RESULTS.md) — `9 / 9 ALL_PASS`) to eliminate conflicting numbers across earlier drafts ([COUNT-RECONCILIATION.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/COUNT-RECONCILIATION.md)):

| Metric Dimension | Verified Count | Scope / Integrity Detail | Source Artifact |
|---|---:|---|---|
| **Immutable Source Corpus** | **`175`** | Reconciled across `V1/V2` (`110`), `V8` (`38`), `V11` (`16`), `V12` (`6`), & prompt/RoE baselines (`5`) | [SOURCE-MANIFEST.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/00-CONTROL/SOURCE-MANIFEST.csv) |
| **SHA-256 Hashed Evidence** | **`75`** | `49` V1/V2 + `6` V8 + `2` V12 + `18` fresh V19 live JSON captures (`0` mismatches) | [EVIDENCE-LEDGER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv) |
| **Findings Reconciled** | **`15` (+`2` Unk)** | `V8-FND-01`–`V8-FND-15` mapped across legacy `VULN-*` IDs (`4 P0`, `7 P1`, `4 P2/P3`) | [FINDINGS-REGISTER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/FINDINGS-REGISTER.csv) |
| **CVE Intelligence Ledger** | **`25`** | Every CVE cross-checked against CNA (`Patchstack`, `Wordfence`, `WPScan`) & live `Tavily` queries (`0` placeholders) | [ADVISORY-APPLICABILITY-MATRIX.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/04-VULNERABILITY-INTELLIGENCE/ADVISORY-APPLICABILITY-MATRIX.csv) |
| **WP REST API Schema** | **`421` routes** | `22` namespaces: **`73`** directly probed (`46` held at `401`/`403`/`404`) + **`348`** queued for `R2` test roles | [API-SCHEMA-SECURITY-AUDIT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/06-API-AUTHORIZATION/API-SCHEMA-SECURITY-AUDIT.md) |
| **Canonical Attack Paths** | **`12` (`36` cards)** | `AP-01`–`AP-12` decomposed into atomic `T01` -> `T02` -> `T03` YAML cards (**`0 / 12` over-claimed `P4`**) | [AP-01-AP-12-REGISTER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/10-ATTACK-PATH-VALIDATION/AP-01-AP-12-REGISTER.csv) |
| **Visual Proof Gallery** | **`13` PNGs** | `5` high-DPI analytical charts (`1920x1140`) + `8` live `2026-12-05` Chromium screenshots | [visuals/](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/) |
| **Remediation Controls** | **`22` packs** | Actionable DNS, `.htaccess`, & WordPress code blueprints + pre-change baselines (`PROOF-FIX-0001..0022`) | [REMEDIATION-TRACKER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/REMEDIATION-TRACKER.csv) |

---

## Architecture, Trust Boundaries & Assessment Workflow

### 1. Target Trust-Boundary Topology (`srgit.com` -> `www.srgit.com` -> Dependencies)

```mermaid
flowchart TD
    EXT["External Visitor / Attacker Browser"] -->|"HTTP/HTTPS 301 Redirects (HSTS: null at 4 hops)"| EDGE["www.srgit.com (91.232.125.62 - Hosting-Heroes GB, JS Anti-Bot Gate)"]
    EDGE -->|"Shared 9-SAN LE Cert (CN=webmail.srgit.com)"| CTRL["cpanel / webmail / autodiscover / webdisk (.srgit.com - Out of Scope)"]
    EDGE -->|"WordPress 7.1.5 + 421 REST Routes (Permissive Origin:null CORS)"| STACK["Vulnerable Plugin Surface (Elementor Pro 4.2.1, Core 4.2.3, MegaMenu 3.10.6, Yoast 26.8, ImgOpt 1.7.7, Angie 1.1.19)"]
    EDGE -->|"Auto-Loaded Front-End Assets (0/41 SRI, 0/6 Sec Headers)"| THIRD["3rd-Party & Sibling Links: studioux.in CSS + unpkg.com CORB + srgit.in (VT 3/92 Malicious)"]
    DNS["OrderBox DNS (SOA 2026011403) - EXPIRES 2026-12-19!"] -->|"Dual SPF PermError + 0 DMARC + 0 CAA + Unsigned DNSSEC"| MAIL["7/7 MX -> Google Workspace + Orphan mta-sts A (69.167.168.8 LiquidWeb)"]
```

### 2. Multi-Generation Evidence & Validation Pipeline (`V1 -> V19`)

```mermaid
flowchart LR
    G1["V1 & V2 Foundation (110 Files): Baseline Recon, DNS, 54-URL Sitemap & wp-json Schema"] --> G2["V8 Deep Dive (38 Files): Chrome 158 Live DOM/CORS & 54 REST Probes"]
    G2 --> G3["V11 Forensics (16 Files): Breach Hypotheses BH-01..04 & Anti-Bot Behavior"]
    G3 --> G4["V12 Baseline (6 Files): Signed RoE ENG-SRGIT-2026-01, AP-01..12 & 25-CVE JSON"]
    G4 --> G5["V19 Proof Refresh (151 Files): Live RDAP/OrderBox/TLS/Chromium + SAST + CNA Checks"]
    G5 --> QA["Automated Verification Gate (9/9 PASS): SHA-256 Custody + Zero False P4 Claims"]
```

<p align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_04_pipeline_and_coverage.png" alt="Assessment Pipeline, REST Coverage and Blockers" width="96%"/>
</p>

---

## Vulnerability Landscape & Attack-Path Proof Summary

### Plugin Version Gap & `25`-CVE Highlights ([Full CNA Matrix](01-FINAL-ASSESSMENT-AND-PROOF-PACK/04-VULNERABILITY-INTELLIGENCE/ADVISORY-APPLICABILITY-MATRIX.csv))

During V19, every CVE from prior reports was independently verified against live CNA advisories and vendor changelogs (`EVD-V19-004`, `EVD-V19-017`). Notably, our verification caught **three critical severity/range updates** that earlier summaries missed:
- **`CVE-2026-109883` (`Elementor Core <= 4.3.5`):** Reclassified upward from `6.4 Contributor+` to authoritative Patchstack CNA **`CVSS 7.1 HIGH (PR:N)` Unauthenticated XSS**.
- **`CVE-2026-131766` (`Premium Addons <= 4.11.119`):** Confirmed **`CVSS 5.3 MEDIUM (PR:N)` Unauthenticated Broken Access Control**.
- **`The Plus Addons` (`V8-UNK-09`):** Rotating timestamp (`?ver=1796301866`) and blocked `readme.txt` obscure whether builds are affected by **`7` historical advisories**, including **`CVE-2023-47178` (`8.6 HIGH PR:N` Unauth LFI)** and **`CVE-2024-5455` (`8.8 HIGH` LFI)**.

<p align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_02_plugin_cve_landscape.png" alt="Plugin Version Gap and 25-CVE Landscape" width="96%"/>
</p>

<details>
<summary><strong>Expand: Complete 15-Finding Summary Matrix (`V8-FND-01` – `V8-FND-15` + Blind-Spots & Priority Tier)</strong></summary>

| ID | Priority | Asset / Component | Verified Condition (`P1` / `P2` Proof — Zero Fabrication) | Target Fix (`REM`) |
|---|---|---|---|---|
| **`V8-FND-15` (Expiry)** | **`P0`** | `srgit.com` Registrar (`AST-002`) | RDAP expires **`2026-12-19T13:31:56Z`**, `DNSSEC: false`, `CAA = 0` | `REM-08` (`Renew + Lock`) |
| **`V8-FND-01`** | **`P0`** | `srgit.com` DNS (`AST-002`) | Dual conflicting `v=spf1` TXT (`PermError`) + absent `_dmarc` + legacy `mta-sts A` (`69.167.168.8`) | `REM-01` (`Single SPF + DMARC`) |
| **`V8-FND-02`** | **`P0`** | `Elementor Pro 4.2.1` | `CVE-2026-32475` (`9.0 CRITICAL` EPSS `40.82%`); `0 / 54` crawled public pages have upload inputs (`Latent Critical`) | `REM-02` (`>= 4.2.2` + Upload Lock) |
| **`V8-FND-03`** | **`P0`** | `Max Mega Menu 3.10.6` + `Pro 2.4.2` | `CVE-2026-134992` (`7.1 PR:N` XSS) + stale Pro (`2025-04-14`, `jquery_html=2`) + `0` public CSP | `REM-03` (`>= 3.10.11` + Retire/Update Pro) |
| **`V8-FND-04`** | **`P0`** | `Yoast SEO Premium 26.8` | Anonymous `/yoast/v1/get_head` **`200 OK`** (`120413`) + Author+ `.htaccess` RCE schema (`10821`) | `REM-04` (`>= 28.9` / `27.6.1`) |
| **`V8-FND-05`** | **`P1`** | Login UX + `Angie 1.1.19` + `MCP` | Zero visible login MFA/CAPTCHA; App Passwords `302`; `/angie/v1/super-admin/execute` (`code`) blocked at `401` unauth | `REM-07`, `09`, `10`, `12` |
| **`V8-FND-06`** | **`P1`** | Administrator Identity (`id=1`) | `admin` handle + `contact@srgit.com` + `https://srgit.in` + Gravatar hash disclosed on **`5`** public endpoints | `REM-11` (`Retire admin + Restrict 5 vectors`) |
| **`V8-FND-07`** | **`P1`** | `Elementor Core 4.2.3` | **`CVE-2026-109883` (`7.1 PR:N` XSS)**, `11905` draft/password leak (`is_public`/`keys_conversion_map`), `104718`, `120850` | `REM-06` (`>= 4.3.6`) |
| **`V8-FND-08`** | **`P1`** | `Premium Addons 4.11.117` | `CVE-2026-131766` (`5.3 PR:N` Unauth BAC) + `2` Contributor+ XSS CVEs (`131743`, `129012`) | `REM-06` (`>= 4.11.120`) |
| **`V8-FND-09`** | **`P1`** | `Image Optimizer 1.7.7` | Live `readme.txt 200 OK` (`1.7.7`) — `CVE-2026-109889` Admin+ path-traversal file delete (`wp-config.php` reset risk) | `REM-05` (`>= 1.7.8` + Block readme) |
| **`V8-FND-10`** | **`P1`** | `Contact Form 7 6.1.7` (`wpcf7-f2548`) | Zero CAPTCHA/Turnstile in live DOM + `CVE-2026-120406` Mail-Tag disclosure range | `REM-06`, `REM-12` (`>= 6.2.5` + Turnstile) |
| **`V8-FND-11`** | **`P1`** | Supply Chain & Sibling Links | `robots.txt` & JSON link VT-flagged `srgit.in` (`3/92`); `@import studioux.in`; `unpkg` CORB; `0/41` SRI; `17x` `noopener`; `16` font errors | `REM-13`, `REM-14` |
| **`V8-FND-12` / `UNK`** | **`P1`** | `UAE 1.36.41` + `Plus Addons` + `CookieYes` | `UAE <= 1.45.2` (`66688`); obscured `The Plus Addons` (`7` CVEs incl. `8.6`/`8.8` LFI); `CookieYes` `404` readme; `7` custom `1.0.0` PHP `BLK-07` | `REM-06`, `REM-21` |
| **`V8-FND-13`** | **`P2`** | REST API CORS Policy | Arbitrary unknown `Origin` & sandboxed **`Origin: null`** reflected with **`Access-Control-Allow-Credentials: true`** | `REM-17` (`Strict Allowlist`) |
| **`V8-FND-14`** | **`P2`** | Public HTTP Headers | **`0 / 6`** headers (`HSTS`, `CSP`, `XFO`, `XCTO`, `Referrer`, `Permissions`) on HTML & all `4` `301` redirects | `REM-18` (`.htaccess` / Edge Headers) |
| **`V8-FND-15` (Hygiene)** | **`P2`/`P3`** | Recon, Cron & `9`-SAN Cert | Exposed `/readme.html`, `/license.txt`, OPML, `?s=library` drafts, `/wp-cron.php` `200`, `security.txt` `404`, `9`-SAN cert coupling `cpanel` | `REM-18`, `19`, `20` |

</details>

---

### Attack-Path Validation Board (`AP-01` through `AP-12`)

Every inherited attack chain was decomposed into **`36` falsifiable YAML transition cards** (`T01` Entry -> `T02` Control Check -> `T03` Proof Boundary). **Strict evidence discipline was enforced:** no path was marked `CONFIRMED_END_TO_END (P4)` where active exploitation, brute-force, or authenticated `R2`/`R3` roles were outside current scope (`6` paths reached **`P2`**, `1` was **`DISPROVED` publicly**, `1` was **`BLOCKED_BY_CONTROL`**, `2` await **`R2`**, and `1` is **`OUT_OF_SCOPE`**).

<p align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_03_attack_path_scoreboard.png" alt="Canonical Attack-Path Scoreboard AP-01 to AP-12" width="96%"/>
</p>

<p align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_05_dns_tls_auth_posture.png" alt="DNS, TLS, Auth and Browser Hardening Scorecard" width="96%"/>
</p>

---

## Live Chromium & Technical Proof Gallery (`2026-12-05` Verified Captures)

All screenshots below were captured read-only against live `https://www.srgit.com/` using Playwright Chromium (`EVD` corroborated):

<details>
<summary><strong>Click to View All 8 Live Browser Proof Screenshots (`proof_01` – `proof_08`)</strong></summary>

<br/>

<table>
<tr>
<td width="50%" align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_01_live_homepage.png" alt="Live Homepage"/><br/>
  <sub><strong><code>proof_01</code> — Live Homepage (<code>https://www.srgit.com/</code>)</strong><br/>Clean UI visually, yet DevTools Console fires <code>16</code> live CORS font errors &amp; <code>0/41</code> script SRI.</sub>
</td>
<td width="50%" align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_02_wp_login_surface.png" alt="WP Login Without CAPTCHA/MFA"/><br/>
  <sub><strong><code>proof_02</code> — Login Perimeter (<code>/wp-login.php</code>)</strong><br/>Zero visible CAPTCHA, Turnstile, or pre-auth MFA field; password reset open; session cookie lacks <code>SameSite</code>.</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_03_wp_users_admin_leak.png" alt="Admin JSON Exposure"/><br/>
  <sub><strong><code>proof_03</code> — Public REST User Leak (<code>/wp-json/wp/v2/users</code>)</strong><br/>Discloses <code>id: 1</code>, slug <code>admin</code>, <code>https://srgit.in</code>, <code>contact@srgit.com</code>, Gravatar hash &amp; Yoast <code>v26.8</code>.</sub>
</td>
<td width="50%" align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_04_robots_txt_srgit_in.png" alt="robots.txt linking srgit.in"/><br/>
  <sub><strong><code>proof_04</code> — Live <code>robots.txt</code> Sibling Pointer</strong><br/>Hardcodes <code>Sitemap: https://srgit.in/sitemap.xml</code> &amp; <code>sitemap_1.xml</code> (VT-flagged <code>3/92</code>).</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_05_contact_form_no_captcha.png" alt="Contact Form 7 DOM Check"/><br/>
  <sub><strong><code>proof_05</code> — Contact Form 7 (<code>/contact-us/</code>, <code>wpcf7-f2548</code>)</strong><br/>DOM probe proves <code>0</code> CAPTCHA/Turnstile fields &amp; <code>0</code> file upload inputs; triggers <code>10</code> console errors.</sub>
</td>
<td width="50%" align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_06_yoast_get_head_json.png" alt="Yoast get_head 200 OK"/><br/>
  <sub><strong><code>proof_06</code> — Yoast Headless Endpoint (<code>/yoast/v1/get_head</code>)</strong><br/>Unauthenticated <code>200 OK</code> confirming Yoast SEO Premium <code>v26.8</code> &amp; schema metadata exposure.</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_07_image_opt_readme.png" alt="Image Optimizer readme 1.7.7"/><br/>
  <sub><strong><code>proof_07</code> — Plugin Version Leak (<code>/image-optimization/readme.txt</code>)</strong><br/>Public <code>200 OK</code> confirming vulnerable <code>Stable tag: 1.7.7</code> (<code>CVE-2026-109889</code> &lt;= 1.7.7).</sub>
</td>
<td width="50%" align="center">
  <img src="01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_08_readme_html_exposed.png" alt="WordPress readme.html exposed"/><br/>
  <sub><strong><code>proof_08</code> — Core Recon File (<code>/readme.html</code>)</strong><br/><code>7,407</code>-byte default installation document served publicly with zero security headers.</sub>
</td>
</tr>
</table>

</details>

---

## Prioritized Remediation Sequence & Ready-to-Deploy Blueprints

Exact, copy-paste-ready **OrderBox DNS records, `.htaccess` header/lockdown rules, and WordPress `wp-config.php` / filter hardening snippets** are prepared inside **[HARDENING-IMPLEMENTATION-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md)**, paired with verifiable pass/fail retest gates in **[REMEDIATION-FIX-PROOF-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md)**.

| Phase | Target Window | Remediation IDs | Primary Objective |
|---|---|---|---|
| **Phase 0 (`Immediate`)** | Before `2026-12-19` | `REM-08`, `REM-01`, `REM-09` | Renew `srgit.com` (`1–3+ yrs`) + registrar MFA/lock; merge duplicate `v=spf1` -> publish `_dmarc`; enforce admin MFA across WP/cPanel/OrderBox |
| **Phase 1 (`P0` Patches)** | `24–48 hrs` (after backup) | `REM-02`, `REM-03`, `REM-04` | Upgrade `Elementor Pro >= 4.2.2`, `Max Mega Menu >= 3.10.11` (+ replace/drop `Pro 2.4.2`), and `Yoast >= 28.9` / `Premium >= 27.6.1` |
| **Phase 2 (`P1` Surface Shrink)** | `Week 1` | `REM-05`, `06`, `07`, `10`, `11`, `12` | Patch `Image Optimizer >= 1.7.8`, `Elementor >= 4.3.6`, `Premium Addons >= 4.11.120`, `UAE >= 1.45.2.1`, `CF7 >= 6.2.5`; inspect `The Plus Addons` & `CookieYes`; remove `Angie`/`MCP` in prod; disable Application Passwords; retire `admin`; deploy CF7 Turnstile |
| **Phase 3 (`P1`/`P2` Edge & Ops)** | `Week 1–2` | `REM-13`..`REM-22` | Scrub `srgit.in` references; self-host `studioux`/`unpkg` + fix `16` CORS font errors; tighten REST CORS allowlist (`Origin: null` off); deploy `HSTS + 5` headers; lock `/wp-cron.php`, `readme.txt`, `CAA`, `DNSSEC`; centralize logs & run isolated `R2`/`R3`/`R4` retests |

---

## Repository Structure & Independent Audit Verification

| **Deliverable Format** | **Audience / Purpose** | **Direct File** |
|---|---|---|
| **Executive Slide Deck (`PDF`)** | Board & Leadership Briefing | [SRGIT Security Assessment_PPT.pdf](SRGIT%20Security%20Assessment_PPT.pdf) |
| **Master Deep-Dive Report (`PDF`)** | Printable / Offline Client Sign-Off | [SRGIT_Security_Assessment_Report.pdf](SRGIT_Security_Assessment_Report.pdf) |
| **Master Deep-Dive Report (`English MD`)** | Engineering & Security Teams (`13` visuals, `8` Mermaid diagrams) | [SRGIT_Security_Assessment_markdown_file.md](SRGIT_Security_Assessment_markdown_file.md) |
| **Master Deep-Dive Report (`Hinglish MD`)** | Roman-Script Hinglish Deep-Dive Edition (`13` visuals, `8` Mermaid diagrams) | [SRGIT-MASTER-HINGLISH-SECURITY-REPORT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/SRGIT-MASTER-HINGLISH-SECURITY-REPORT.md) |
| **Hardening Implementation Pack** | Ready-to-deploy OrderBox DNS, `.htaccess` & WordPress fixes | [HARDENING-IMPLEMENTATION-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md) |
| **Remediation & Retest Criteria** | Acceptance criteria (`PROOF-FIX-0001..0022`) | [REMEDIATION-FIX-PROOF-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md) |

### Repository Directory Layout

```text
.
├── README.md                                  # Executive handover portal (this document)
├── SECURITY.md                                # Confidentiality, scope boundaries (ENG-SRGIT-2026-01) & sanitization log
├── .gitignore                                 # Excludes caches, logs, temp downloads, & local keys
├── SRGIT Security Assessment_PPT.pdf          # Executive presentation deck
├── SRGIT_Security_Assessment_Report.pdf       # Master deep-dive report (PDF export)
├── SRGIT_Security_Assessment_markdown_file.md # Master deep-dive report (English Markdown edition)
│
├── 01-FINAL-ASSESSMENT-AND-PROOF-PACK/        # Primary V19 Client Delivery Package (151 files, 2.50 MB)
│   ├── 00-CONTROL/                            # Reference RoE, approvals, blocker ledger, skill specs & source manifest
│   ├── 01-SCOPE-ASSETS/                       # Asset inventory, trust boundaries & data-flow mapping
│   ├── 02-EVIDENCE-RECONCILIATION/            # SHA-256 EVIDENCE-LEDGER.csv, ID crosswalk & count reconciliation
│   ├── 03-R1-EXTERNAL/                        # DNS, TLS ciphers, redirects & public exposure reports
│   ├── 04-VULNERABILITY-INTELLIGENCE/         # Reconciled 25-CVE CNA/EPSS matrix & verification notes
│   ├── 05-WORDPRESS/                          # Core 7.1.5, plugin build audit & custom 1.0.0 JS/CSS static scan
│   ├── 06-API-AUTHORIZATION/                  # 421-route REST schema parameter audit & canary test plans
│   ├── 07-IDENTITY/                           # Authentication UX, Application Passwords & service account inventory
│   ├── 08-BUSINESS-LOGIC/                     # Contact Form 7 & public workflow checks + synthetic test plans
│   ├── 09-INFRA-SUPPLY-CHAIN/                 # Third-party script/CSS integrity, CDN & sibling domain findings
│   ├── 10-ATTACK-PATH-VALIDATION/             # Canonical AP-01..12 register & 36 atomic YAML transition cards
│   ├── 11-DETECTION-IR/                       # Historical incident reconstruction (BH-01..04) & telemetry matrix
│   ├── 12-AVAILABILITY-RESILIENCE/            # Availability posture, WP-Cron exposure & isolated test envelopes
│   ├── 13-REMEDIATION-RETEST/                 # Copy-paste hardening snippets, tracker & PROOF-FIX-0001..0022
│   ├── 14-REPORTS/                            # Hinglish Master Report, English reports & 13 PNG visuals
│   ├── 15-QA/                                 # Automated cross-check verdict (9 / 9 PASS)
│   └── evidence/                              # 18 V19 JSON live captures (EVD-V19-001 through EVD-V19-017)
│
└── 02-HISTORICAL-ASSESSMENTS-ARCHIVE/         # Preserved multi-generation chain of custody (170 files, 2.73 MB)
    ├── SRGIT-V12-ADVERSARIAL-ASSESSMENT/      # V12 baseline reports & full 25-CVE CNA feed export
    ├── SRGIT-V11-ADVERSARIAL-ASSESSMENT/      # V11 breach reconstruction, WordPress & anti-bot reports
    ├── SRGIT-V8-ADVERSARIAL-ASSESSMENT/       # V8 live Chrome 158 capture, CORS/DNS checks & dossier
    └── SRGIT-RED-TEAM-ASSESSMENT/             # V1/V2 initial recon, 54-URL crawl & EVD-001..026 captures
```

### Verify Cryptographic Evidence Integrity (`75 / 75` Checksums)

Run from the root of this repository to independently verify that every evidence file matches its recorded SHA-256 digest in [`EVIDENCE-LEDGER.csv`](01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv):

```python
import csv, hashlib, pathlib

root = pathlib.Path(".")
with open("01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))
    for r in rows:
        fp = r["file_path"]
        p = root / fp if (root / fp).exists() else root / "01-FINAL-ASSESSMENT-AND-PROOF-PACK" / fp
        assert hashlib.sha256(p.read_bytes()).hexdigest() == r["sha256"], f"Mismatch: {r['evidence_id']}"
print(f"Verified {len(rows)}/{len(rows)} SHA-256 evidence checksums.")
```

---

### Known Assessment Boundaries (`BLK-01` – `BLK-10`)
- **Unauthenticated `R1` Scope Only:** Exploit payload execution, production brute-force, stress testing, and bypassing the edge JS challenge on gated paths were strictly withheld per signed Rules of Engagement (`BLK-01`, `BLK-10`).
- **Role-Based (`R2`/`R3`) & Forensic Gates (`BLK-02`–`04`, `07`, `09`):** Validating the remaining `348 / 421` REST routes, MFA/lockout enforcement, `The Plus Addons`/`CookieYes` backend versions, `7` custom `1.0.0` PHP codebases, and prior breach root cause requires an isolated WordPress staging environment, synthetic test accounts, server/WAF/Workspace logs, and written scope approval for sibling domains (`srgit.in`, `ar.srgit.com`, `cpanel.srgit.com`). See [BLOCKER-REGISTER.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/00-CONTROL/BLOCKER-REGISTER.md).
