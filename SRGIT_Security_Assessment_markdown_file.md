# SRGIT Security Assessment — World-Class Master Findings, Adversarial Exploitation Mechanics & Defense Report (English Edition)

> [!IMPORTANT]
> **Non-Mutation Guarantee & Report Purpose (`2026-12-05 IST`):** No fixes or changes have been made to any live production website file, database, DNS record, or hosting setting during this report or the assessment completed to date. This complete master document explains the entire engineering pipeline for the engagement (**V1 → V2 → V8 → V11 → V12 → V19**), all tools used, and every verified finding (`V8-FND-01` through `V8-FND-15`, `V8-UNK-07/09`, and `AP-01` through `AP-12`) at world-class technical depth in English. It includes real visuals, high-DPI data charts, interactive Mermaid diagrams, and live Chromium screenshots.

---

## Document Metadata & Verification Badge Board

| Engagement Parameter | Verified Value (`SRGIT-V19`) |
|---|---|
| **Client / Primary Scope** | **SRGIT** — `https://srgit.com/` (`AST-001`), `srgit.com` DNS Zone (`AST-002`), `https://www.srgit.com/` (`AST-003`) |
| **Report Language & Format** | **English** (`UTF-8` Markdown + GFM Visual Effects + Mermaid Diagrams + `13` PNG Visuals: `5` Charts + `8` Live Screenshots) |
| **Authorization Governance** | Signed V12 RoE (`ENG-SRGIT-2026-01`, `R1` Unauthenticated Low-Impact External) + Safe Pentest Directive (Exploit, Brute-Force, and Anti-Bot Bypass **Strictly Skipped**) |
| **Assessment Window Covered** | `2026-12-02` to `2026-12-05 IST` (Original Historical Evidence + Live `R1` / Passive Verification Refresh) |
| **Total Reconciled Knowledge Base** | **`175`** Immutable Source Files · **`75`** SHA-256 Verified Evidence Artifacts (`EVD-*`) · **`421`** REST API Routes (`73` Directly Probed) · **`25`** Authoritative CVEs (`0` Placeholders) · **`20`** Executed Tool Runs |
| **Independent QA Gate Verdict** | **`9 / 9` Automated Consistency & Hash Checks `PASSED`** ([REPORT-QA-RESULTS.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/15-QA/REPORT-QA-RESULTS.md) · `0 / 12` False `P4` Over-Claims) |

> [!CAUTION]
> **Most Urgent Alert (`14` Days Remaining — Risk of a Non-Technical Total Outage):**
> A live Verisign RDAP check (`EVD-V19-001`) shows that the **`srgit.com` domain is due to expire at `2026-12-19T13:31:56Z`** — only **14 calendar days** after the report date (`2026-12-05`). If renewal and billing are not verified, the entire website and all `@srgit.com` corporate email services could stop working simultaneously, even without a hacker attack.

---

## Executive Summary — The Complete Story at a Glance

A straightforward summary of the technical investigation reveals **two contrasting realities** on `https://www.srgit.com/`:

1. **Good News (Server Reputation, Core Patch, and Basic Guards):**
   - As of the assessment, the production website `https://www.srgit.com/` (`91.232.125.62` — Hosting-Heroes, UK) and the `studioux.in` root domain are both rated **clean by `0 / 92` VirusTotal security engines** (`EVD-V19-003`). This means there is currently no public malware flag against the production domain itself.
   - WordPress Core has been updated to the **`WordPress 7.1.5`** build released on `2026-11-18` (`20` security fixes + `2` hardening fixes). **`TLSv1.3` / `TLSv1.2` AEAD** encryption is strong (`RC4`, `3DES`, `CBC`, and `static-RSA` are strictly rejected — `EVD-V19-014`). `/xmlrpc.php` is blocked with **`HTTP 403 Forbidden`**, `/wp-content/uploads/` returns **`HTTP 404`** (`EVD-V19-016`), and **`46` sensitive REST API endpoints** (such as `/angie/v1/super-admin/execute`, `/mcp/*`, `/wp/v2/settings`, and `/wp-abilities/v1/*`) stop unauthenticated users with **`401 Unauthorized`, `403`, or `404`** responses.
   - The **CVSS `9.0 CRITICAL`** issue in `Elementor Pro 4.2.1` (`CVE-2026-32475`) was also checked across all **`54 / 54` crawled public pages**. The assessment found **`0` file-upload fields (`<input type="file">`)** on those current public pages (`AP-03-T02 DISPROVED`).

2. **Dangerous Reality (Doors That Remain Open — `4 P0` + `7 P1` + `3 P2`):**
   - **WordPress Core was updated, but several plugins remain outdated:** `Elementor Pro 4.2.1` (critical `9.0` file-upload RCE risk), `Max Mega Menu 3.10.6` (`CVE-2026-134992`, High `7.1` XSS) + **`megamenu-pro 2.4.2` (a build more than `19` months old containing `jquery_html=2` DOM sinks)**, `Yoast SEO Premium 26.8` (`CVE-2026-120413` + `10821` `.htaccess` RCE), `Elementor Core 4.2.3` (`CVE-2026-109883` `7.1` unauthenticated XSS + `11905` draft leak), `Image Optimizer 1.7.7`, `Premium Addons 4.11.117`, `Ultimate Addons 1.36.41`, and `Contact Form 7 6.1.7` are still running within **known vulnerable version ranges**.
   - **Email Spoofing (`SPF PermError` + Missing `DMARC`):** The authoritative OrderBox DNS (`SOA 2026011403`) still publishes **two conflicting `v=spf1` records** simultaneously (`titan ~all` and `_spf.google.com -all`). Under RFC 7208, this results in a **`PermError`**. The `_dmarc` record is also absent, leaving an opening for email spoofing against `@srgit.com`.
   - **Identity & Control-Plane Exposure:** The `admin` (`id=1`) username is openly disclosed through **`5` public locations** (`wp/v2/users`, `/author/admin/`, `author-sitemap.xml`, `oEmbed`, and `/feed/`). No visible CAPTCHA or MFA gate appears on `/wp-login.php`; `Application Passwords` is active (`302`); and the **Angie 1.1.19 AI plugin** registers `/angie/v1/super-admin/execute` (with a `code` parameter). If an administrator session is ever compromised through XSS, phishing, or password reuse, an attacker could gain access to a **ready-made server control plane**.
   - **Browser Supply Chain & Headers:** Public HTML pages have **`0 of 6` security headers** (`HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy`). **`0 of 41` scripts** have an `SRI` hash. The REST API reflects any unknown `Origin` and `Origin: null` while returning `Access-Control-Allow-Credentials: true`. `robots.txt` and the `admin` JSON record still link to the VirusTotal-flagged domain `srgit.in` (`3 malicious / 2 suspicious`), and **`16` live Chrome console errors** (`8` local `.woff2` font CORS failures) still occur when the website loads.

![Finding Risk & Proof Level Matrix](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_01_risk_and_proof_matrix.png)

> [!NOTE]
> **Critical Honesty Distinction (`P1` / `P2` vs. `P4`):** Across the entire assessment, **`0 / 12` Attack Paths were marked `CONFIRMED_END_TO_END (P4)`**. This is because no exploit payload was executed, no brute-force activity was performed, and staging/test user roles were not available, in accordance with the signed `R1` rules and your safe-testing requirements. Throughout this report, **“what was proven live (`P1/P2`)”** is kept strictly separate from **“what impact could follow if an attacker obtains the next required step (Inferred Impact).”**

---

## Chapter 1: The Complete Story from Start to Finish — Assessment Evolution & Reconciliation (`V1` → `V19`)

Your team should understand how the work progressed from **V1 to V19**, what discrepancies were found between previous reports and newer live checks, and how they were resolved with **zero data loss**.

### 1.1 Multi-Generation Assessment Pipeline (`V1` → `V19`)

```mermaid
flowchart LR
    V1["V1 & V2 Foundation (110 Source Files / 49 EVDs): Baseline Recon, DNS, REST wp-json Schema & Sitemap 54-URL Audit"] --> V8["V8 Adversarial Deep Dive (38 Sources / 6 EVDs): Live Chrome 158 DOM/Headers, 54 REST Probes, CORS Origin Reflection & JS Anti-Bot Gate"]
    V8 --> V11["V11 Incident Reconstruction (16 Sources): Previous Breach Hypotheses BH-01..BH-04 & Historical Forensics Framing"]
    V11 --> V12["V12 Complete Master Baseline (6 Sources / 2 EVDs): Signed RoE ENG-SRGIT-2026-01, AP-01..AP-12 Canonical Paths & 25-CVE EPSS/KEV JSON"]
    V12 --> V19["V19 Live Re-Verification & Proof Engineering (18 Fresh JSONs + 4 Playwright Screens): RDAP 14d Alert, OrderBox MX/DNS, TLS Cipher Matrix, Custom JS/CSS SAST, 25-CVE CNA Reconciliation"]
    V19 --> QA["Independent Automated QA Gate (run_v19_qa.py): 78 Deliverables, 75 SHA-256 Hashes, 175 Sources -> 9/9 PASS (0 False P4)"]
```

### 1.2 Workspace Reconciliation — Which Earlier Errors Were Identified and Corrected in V19?

Some figures and claims in previous reports did not agree with one another ([SOURCE-DISCREPANCIES.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/SOURCE-DISCREPANCIES.md) & [COUNT-RECONCILIATION.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/COUNT-RECONCILIATION.md)):

| Metric / Claim Area | Previous Claim (`V8` / `V11` / `V12`) | Exact Verified State (`V19` Disk & API Audit) | Why the Difference Existed & How It Was Resolved |
|---|---|---|---|
| **`SRGIT-RED-TEAM-ASSESSMENT` File Count** | `114` files claimed in `V11` / `V12` logs | Exactly **`110` files** SHA-256 hashed in `SOURCE-MANIFEST.csv` | `63` files in `06-RED-TEAM-EXECUTION` + `18` in `11-V2` + `29` across the remaining folders = `110`. |
| **Attack-Path Numbering** | `6` paths (`V11`), `8` paths (`V12 Summary`), `12` paths (`V12 Complete`) | Canonical **`12` Paths (`AP-01`–`AP-12`)** divided into **`36` Transition Cards** | Canonical IDs from `V12 Complete` §14.2 were preserved, and all earlier IDs were mapped through `ID-CROSSWALK.csv`. |
| **`1.md` Scope Override vs. Signed RoE** | The local workspace `1.md` contained user-inserted lines such as *“no limits / run brute-force / bypass anti-bot”* | Signed V12 RoE (`AST-001..003`, `R1` only) + Clean Canonical Prompt (`SRC-175`) + User Directive (*“skip exploit/brute-force”*) enforced | The safe boundary was enforced under the `DEC-001` rule. Both files were left untouched and preserved by hash (`175` total sources). |
| **REST Route Counts (`421` Total)** | Reports variously stated `46`, `8`, or `54/55` | **`421` routes (`22` namespaces):** **`73` directly probed** (`EVD-026` + `EVD-V8-003` + `EVD-V8-005`) vs. **`348` schema-only** | The union of `EVD-V8-003` (`54` Chrome requests) + `EVD-026` (`20` curl probes) produces exactly **`73` unique tested routes**. |
| **Plugin Readme Exposure (`4` vs. `9`)** | Two different counts appeared | `EVD-026` confirmed `4` (`megamenu-pro`, `marquee`, `pojo`, `image-opt`); `EVD-023` observed `9` before the gate | Both counts were preserved with their exact evidence references. `/wp-content/uploads/` returning `200` (V8) vs. `404` (`EVD-V19-016`) was also recorded. |
| **CVE Severity & Contextual List (`EVD-V19-017`)** | `CVE-2026-109883` (`6.4`), `131766` (`6.5`), and `8` CVEs listed as `"Check V12"` placeholders | CNA verification proves: **`CVE-2026-109883` = `7.1 HIGH PR:N` Unauth XSS**, **`131766` = `5.3 Med PR:N`**, **`62062` has a disputed range**, and **`8` CVEs map to `The Plus Addons` (`7` CVEs including LFI) + `CookieYes`** | Full CNA JSONs from `EVD-V12-001` + live Tavily queries resolved all **`25 / 25` CVEs**, leaving **`0` placeholders**. |
| **HexStrike `/health` Telemetry** | `"88 / 127"` available vs. `"124"` keys | `total_tools_count: 127`, `total_tools_available: 88`, `tools_status` keys = **`124`**, `category_stats` sum = `89/127` | The exact JSON variance was recorded as-is in `CLI-WRAPPER-REGISTER.csv`. |

---

## Chapter 2: Complete Assessment Pipeline & Toolchain Execution (`How the Work Was Done and Which Tools Were Used`)

Instead of relying on a single automated scanner, this assessment used an **8-track parallel evidence pipeline (`Tracks A–H`, `Queues Q1–Q16`)**. This allowed other tracks to continue even when one track was blocked by missing credentials or staging access (`BLK-01..10`).

### 2.1 Execution Pipeline State Machine & Tool Routing

```mermaid
flowchart TD
    INP["Signed V12 RoE + Clean Canonical Prompt (175 Sources SHA-256)"] --> DEC{"Safe Execution Decision Gate (DEC-001..007)"}
    DEC -->|"Active Exploit / Brute-Force / Anti-Bot Bypass"| SKIP["STRICTLY SKIPPED & LOGGED (BLK-10: sqlmap, hydra, wpscan, ffuf, nuclei)"]
    DEC -->|"Authoritative External R1 + Passive OSINT + Offline Code"| PIPE["Parallel Safe Evidence Capture (EVD-V19-001 to EVD-V19-017)"]
    PIPE --> T1["Live DNS/RDAP/TLS/Redirects (OrderBox + Verisign + Python SSL + ARIN/RIPE RDAP)"]
    PIPE --> T2["Live Browser & HTTP Checks (Playwright Chromium + 1.2s Paced Python urllib)"]
    PIPE --> T3["MCP Intelligence Servers (VirusTotal 10 Targets + Tavily 25 CVEs + CF/GH Scope Check)"]
    PIPE --> T4["Offline Deep Audits (421 REST Schema Audit + 6 JS & 4 CSS Static Sink Scan + SHA-256 Ledger)"]
    T1 & T2 & T3 & T4 --> RECON["Transition Card Evaluation (36 YAML Cards AP-01..AP-12) + Proofs"]
    RECON --> QAGATE["Automated QA Script run_v19_qa.py -> 9/9 PASS (78 Deliverables / 75 Hashes)"]
```

### 2.2 Complete Tool Utilization & Execution Record (`20` Live Runs + `124` CLI Keys Verified)

![Pipeline, REST Coverage & Toolchain Chart](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_04_pipeline_and_coverage.png)

The table below records **which tool was verified, what it was used for, the actual result, and which tools were intentionally withheld for safety or scope reasons** ([TOOL-EXECUTION-LOG.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/00-CONTROL/TOOL-EXECUTION-LOG.csv) & [EVD-V19-006/007/008](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-007-hexstrike-health.json)):

<details>
<summary><strong>Click to Expand: Complete Tool Execution Matrix (`TOOL-0001` through `TOOL-0020` + MCP & Kali CLI Audit)</strong></summary>

| Exec ID | Tool / Connector Used | Execution Mode | Target / Input | Key Verified Output & Evidence ID |
|---|---|---|---|---|
| `TOOL-0001` | `rdap.verisign.com` HTTPS REST | `read_only` | `srgit.com` (`AST-002`) | Expiry **`2026-12-19T13:31:56Z`**, `client transfer prohibited`, `delegationSigned: false` (`EVD-V19-001`) |
| `TOOL-0002` | PowerShell `Resolve-DnsName` | `read_only` | Authoritative OrderBox NS | `SOA 2026011403`, conflicting dual `v=spf1` records (`PermError`), `google._domainkey` + `titan1._domainkey`, `_dmarc` absent (`EVD-V19-002`) |
| `TOOL-0003` | Python Raw UDP/TCP DNS (`Type 257/48/43`) | `read_only` | OrderBox + `8.8.8.8` | `CAA` `ancount=0`, `DNSKEY` & `.com DS` absent (`EVD-V19-002B`) |
| `TOOL-0004` | **VirusTotal MCP** (`get_domain/ip_report`) | `passive` | `10` domains/IPs | `srgit.com`, `www`, `studioux.in`, `91.232.125.62`, `69.167.168.8` = `0/92`; **`srgit.in` = `3 mal/2 susp`**; `ar.srgit.com` = `1 mal`; `45.81.23.22/33` = `1 mal/1 susp` (`EVD-V19-003`) |
| `TOOL-0005` | **Tavily MCP** (`tavily_search`) | `passive` | Plugin & WP `7.1.5` CVEs | Fixed releases verified: `Elementor Pro 4.2.2`, `Max Mega Menu 3.10.11`, `Yoast 28.9` / `Prem 27.6.1`, `Elementor 4.2.4/4.3.6`, `ImgOpt 1.7.8` (`EVD-V19-004`) |
| `TOOL-0006` | Python `ssl` TLS Handshake Probe | `read_only` | `srgit.com` & `www`:443 | `TLSv1.3` (`TLS_AES_256_GCM_SHA384`), `notAfter Jan 30 2027`, **`9`-SAN certificate** (`CN=webmail.srgit.com`) (`EVD-V19-005`) |
| `TOOL-0007` | Kali WSL2 `shutil.which` + `--version` | `offline` | Local Kali WSL2 host | Verified **`41` local binary versions** (`curl 8.21.0`, `httpie 3.2.4`, `tshark 4.6.6`, `volatility3 2.28.2`, `subfinder 2.16.0`, etc.) (`EVD-V19-006`) |
| `TOOL-0008` | **HexStrike Daemon** (`127.0.0.1:8888/health`) | `offline` | HexStrike-AI Server | Confirmed live `88/127` available (`124` keys in `tools_status`) (`EVD-V19-007`) |
| `TOOL-0009` | **Cloudflare, GitHub & Postman MCPs** | `read_only` | Connected accounts | Cloudflare `0` SRGIT zones (`BLK-05`), GitHub `0` web repos (`BLK-07`), Postman SSE failed after 5 retries (`BLK-08`) (`EVD-V19-008`) |
| `TOOL-0010` | Python SHA-256 & Schema Reconciler | `offline` | Workspace `175` files + `421` routes | Hashed `175` sources & `EVD-*`, mapped `73/421` tested REST routes |
| `TOOL-0011` | `run_v19_qa.py` QA Enforcer | `offline` | All V19 CSV/MD/YAML files | **`ALL_PASS` (`9 / 9` checks)** (`FINAL-CONSISTENCY-CHECK.csv`) |
| `TOOL-0012` | WSL2 `subfinder`, `waybackurls`, `gau` | `passive` | `srgit.com` | `subfinder` (`30s` timeout), `gau` (`35s` timeout), `waybackurls` `0` hits (`EVD-V19-009` -> cleanly bypassed via Windows Python!) |
| `TOOL-0013` | Python `urllib` (`1.2s`-paced `17` checks) | `read_only` | `srgit.com` & `www` | Confirmed live `0` HTML security headers, CORS untrusted / `null` + `ACAC:true`, `wp/v2/users 200`, `yoast/get_head 200`, Angie/MCP `401`, `halted=false` (`EVD-V19-010`) |
| `TOOL-0014` | Windows Python Wayback CDX + `crt.sh` | `passive` | `srgit.com` history | `200` historical snapshots (`2008–2020`) + `132` CT certificates across `13` unique `*.srgit.com` hostnames (`EVD-V19-011`) |
| `TOOL-0015` | Python `urllib` `5`-Page DOM + `421`-Route Schema Audit | `read_only` / `offline` | `/`, `/services/`, `/contact-us/`, `?s=`, `EVD-016` | Confirmed `19` plugin/theme `?ver=` strings (`megamenu 3.10.6`, `Pro 2.4.2`, `Elementor Pro 4.2.1`, rotating `theplus`), `132` high-interest REST routes (`EVD-V19-012`) |
| `TOOL-0016` | Static JS Sink Scanner (`6` bundles) + REST Meta | `read_only` | Custom `1.0.0` + `megamenu` JS, `/posts` | Custom `1.0.0` JS clean (`0` `eval`/secrets); **`megamenu-pro public.js?ver=2.4.2` = `jquery_html=2`**; `16` posts / `0` comments (`EVD-V19-013`) |
| `TOOL-0017` | Extended Python `ssl` Cipher Matrix + OrderBox MX | `read_only` | `www.srgit.com:443` & DNS MX | `TLSv1.3` + `TLSv1.2 ECDHE-GCM h2` accepted; `RC4` / `static-RSA` / `CBC` rejected; **all `7` MX records use Google Workspace** (`EVD-V19-014`) |
| `TOOL-0018` | Python `urllib` + Regex Audit (`/services/` CSS) | `read_only` | `4` remaining `1.0.0` plugins | `services-list`, `skin-steps`, `stacking-cards`, `mivon-hover-list` CSS returned `200` with `0` hits (`EVD-V19-015`) |
| `TOOL-0019` | Python Redirect Chains + `12` Surfaces + IP RDAP | `read_only` | `http/https`, `OrderBox`, RIPE/ARIN | Null HSTS across all `301` redirects; `uploads/` `404`; `robots.txt -> srgit.in`; `mta-sts` legacy `69.167.168.8`; `91.232.125.62` Hosting-Heroes GB (`EVD-V19-016`) |
| `TOOL-0020` | **Tavily MCP** (`5` query batches) + `EVD-V12-001` Extractor | `passive` | All `25` CVEs | Verified CNA dates/CVSS/fixes across all `25` CVEs; fixed `CVE-2026-109883` (`7.1 PR:N`), `131766`, `62062`, & Plus Addons/CookieYes rows (`EVD-V19-017`) |
| **Live Browser** | **Playwright MCP (Chromium)** + V8 **Chrome 158** | `read_only` | `www.srgit.com`, `wp-login`, `users`, `robots`, `contact-us`, `yoast`, `image-opt`, `readme` | Captured **`8` Live Chromium Proof Screenshots (`2026-12-05`)** + confirmed **`16` live console errors** (`8` local font CORS failures) & `0` CF7 Turnstile/CAPTCHA fields |

</details>

> [!WARNING]
> **Intentionally Skipped Tools (`BLK-10` Governance Boundary):**
> Because of the signed RoE and your safe pentest instruction, no exploitation, brute-force, directory fuzzing, or vulnerability-scanner active payloads were run. This includes **`sqlmap`**, **`hydra`**, **`john`**, **`hashcat`**, **`msfconsole`**, **`msfvenom`**, **`ffuf`**, **`wfuzz`**, **`gobuster`**, **`dirsearch`**, **`feroxbuster`**, **`wpscan`** (active checks), **`dalfox`**, **`xsser`**, **`nuclei`**, and **`nikto`**.

---

## Chapter 3: Production Infrastructure, DNS/Email Baseline & `421`-Route API Surface

Before examining individual website vulnerabilities, it is important to understand the complete **network map and trust boundaries**:

```mermaid
flowchart TD
    USR["Internet Visitor / Attacker Browser"] -->|"HTTP/HTTPS 301 Redirects (HSTS: null)"| WEB["www.srgit.com (91.232.125.62 - Hosting-Heroes GB, Apache + WP 7.1.5 + JS Anti-Bot)"]
    WEB -->|"Shared 9-SAN Let's Encrypt Cert (CN=webmail.srgit.com)"| CP["cpanel / webmail / autodiscover / webdisk (.srgit.com - Out of Scope Host Plane)"]
    WEB -->|"WP REST /wp-json/* (421 Routes / 22 Namespaces)"| PLUG["Installed Stack (Elementor 4.2.3 + Pro 4.2.1 + MegaMenu 3.10.6 + Yoast 26.8 + Angie 1.1.19 + Plus Addons + 7 Custom 1.0.0)"]
    WEB -->|"Loads Browser CSS/JS Automatically (0/41 SRI, 0 CSP)"| EXT["3rd-Party Dependencies: studioux.in CSS @import + unpkg.com (CORB) + cdn.jsdelivr + srgit.in links (3/92 VT Malicious)"]
    REG["Domain Registrar / OrderBox NS (SOA 2026011403) - EXPIRES 2026-12-19!"] -->|"Dual SPF PermError + No DMARC/CAA/DNSSEC"| MAIL["7/7 MX -> Google Workspace + Legacy mta-sts A (69.167.168.8 LiquidWeb)"]
```

![DNS, TLS, Auth & Browser Hardening Scorecard](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_05_dns_tls_auth_posture.png)

### 3.1 Verified Browser Console & Public WordPress Surface Snapshot (`2026-12-05` Live Playwright Proof)

When the live **Playwright Chromium** browser loaded `https://www.srgit.com/` on `2026-12-05` (`proof_01_live_homepage.png`), the homepage appeared visually normal to visitors. However, the background DevTools Console immediately recorded **`16` live browser errors (`8` CORS policy blocks + `8` network failures)**. The reason was that the `www.srgit.com` page requested fonts from `https://srgit.com/wp-content/uploads/elementor/google-fonts/fonts/*.woff2` (without the `www.` origin), but the server did not return an `Access-Control-Allow-Origin` header for those resources. The `/contact-us/` page also generated `10` live console errors (`proof_05`).

| Live Surface Screenshot (`2026-12-05`) | What It Shows (Direct Visual Proof Summary) | Linked Finding IDs |
|---|---|---|
| `proof_01_live_homepage.png` (`https://www.srgit.com/`) | Clean public homepage UI (`AI, Web, WordPress...`), Mega Menu, external assets without SRI, and `16` live font CORS errors in the backend console | `V8-FND-03`, `V8-FND-11`, `V8-FND-14` |
| `proof_02_wp_login_surface.png` (`https://www.srgit.com/wp-login.php`) | Standard WordPress login form **without a visible CAPTCHA or MFA input** (`Lost your password?` active, `SameSite` cookie attribute absent) | `V8-FND-05`, `AP-08` |
| `proof_03_wp_users_admin_leak.png` (`https://www.srgit.com/wp-json/wp/v2/users?per_page=100`) | Public unauthenticated browser response directly exposes **`id: 1`**, **`slug: "admin"`**, **`url: "https://srgit.in"`**, **`email: "contact@srgit.com"`**, a Gravatar hash, and **`Yoast SEO Premium v26.8`** | `V8-FND-04`, `V8-FND-06`, `V8-FND-11` |
| `proof_04_robots_txt_srgit_in.png` (`https://www.srgit.com/robots.txt`) | Live `robots.txt` still advertises `Sitemap:https://srgit.in/sitemap.xml` and `sitemap_1.xml` (a sibling domain flagged by VT at `3/92`) | `V8-FND-11`, `AP-12` |
| `proof_05_contact_form_no_captcha.png` (`https://www.srgit.com/contact-us/`) | Live Contact Form 7 (`wpcf7-f2548`) with `0` Cloudflare Turnstile / reCAPTCHA / anti-bot fields and `0` `<input type="file">`; `10` live console errors | `V8-FND-02`, `V8-FND-10` |
| `proof_06_yoast_get_head_json.png` (`https://www.srgit.com/wp-json/yoast/v1/get_head?url=...`) | Live unauthenticated `200 OK` JSON response discloses `Yoast SEO Premium` plugin v26.8 and `admin` schema-author metadata | `V8-FND-04`, `AP-04` |
| `proof_07_image_opt_readme.png` (`https://www.srgit.com/wp-content/plugins/image-optimization/readme.txt`) | Public `200 OK` plugin `readme.txt` confirms vulnerable **`Stable tag: 1.7.7`** (`CVE-2026-109889` <= 1.7.7) | `V8-FND-09`, `V8-FND-15`, `AP-06` |
| `proof_08_readme_html_exposed.png` (`https://www.srgit.com/readme.html`) | Root WordPress `readme.html` (`7,407` bytes) is publicly accessible with `200 OK`, expanding the fingerprinting surface and exposing missing-header checks | `V8-FND-15` |

![Live Homepage Screenshot](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_01_live_homepage.png)

### 3.2 Authoritative DNS, TLS Ciphers & `9`-SAN Control-Plane Exposure (`EVD-V19-002B`, `014`, `016`)

Live TLS and DNS checks showed that the site's cryptographic transport is strong (`TLSv1.3 TLS_AES_256_GCM_SHA384` + `TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384` with HTTP/2 ALPN; the server rejects weak `RC4`, `3DES`, `CBC`, and static-RSA suites). **However, the domain and routing posture have four major architectural gaps:**

- **Zero HSTS on All `4` Redirect Hops (`EVD-V19-016`):** None of the `301` redirect responses for `http://srgit.com`, `http://www.srgit.com`, or `https://srgit.com` → `https://www.srgit.com/` includes a `Strict-Transport-Security` header (`hsts: null`).
- **`9`-SAN Shared Certificate Coupling (`EVD-V19-005`):** A single Let's Encrypt certificate with `CN=webmail.srgit.com` covers the public website (`srgit.com`, `www.srgit.com`) as well as internal admin/mail control-plane hosts (`cpanel.srgit.com`, `webdisk.srgit.com`, `autoconfig.srgit.com`, `autodiscover.srgit.com`, `cpcalendars.srgit.com`, and `cpcontacts.srgit.com`).
- **Orphaned Legacy `mta-sts` DNS A Record (`EVD-V19-016`):** `mta-sts.srgit.com` still points to the old LiquidWeb server (`69.167.168.8`) in DNS, while the live site runs on `91.232.125.62` (`Hosting-Heroes`, GB) and all `7` MX records point to Google Workspace.
- **`CAA` = `0`, `DNSSEC` = `false`, `AAAA` = `0`:** No `CAA` record restricts which Certificate Authorities may issue certificates (`ancount=0`).

> [!TIP]
> **API Schema Reality Check for Security Engineers (`421` Routes vs. `73` Probed):**
> The `/wp-json/` index file (`EVD-016`) lists **`421` endpoints across `22` namespaces** (`wp/v2`: `124`, `elementor/v1`: `76`, `yoast/v1`: `70`, `angie/v1`: `31`, `cookiez/v1`: `22`, `elementor-one/v1`: `18`, `image-optimizer/v1`: `16`, etc.). Direct live requests were used to verify **`73` routes** (`EVD-026` + `EVD-V8-003` + `EVD-V8-005` + `EVD-V19-010`): **`46` sensitive routes stopped unauthenticated users with `401` / `403` / `404`**, while the remaining `348` routes were queued for `R2` testing because synthetic `Contributor` / `Editor` / `Admin` roles were unavailable (`BLK-02`) ([API-SCHEMA-SECURITY-AUDIT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/06-API-AUTHORIZATION/API-SCHEMA-SECURITY-AUDIT.md)).

---

## Chapter 4: Deep-Dive Findings Analysis — `P0` Immediate & `P1` High Findings (`Part A`: Expiry, `V8-FND-01` – `V8-FND-06`)

In this chapter and the next, every finding is examined through an **eight-point adversarial framework**: **(1) What the Finding Means, (2) Live Verified Proof & Raw Data, (3) How an Attacker Could Exploit It, (4) Whether Exploitation Is Currently Possible and Its Prerequisites, (5) What Happens If It Is Not Fixed, (6) What Is Required to Prevent Exploitation, (7) The Benefits of Fixing It, and (8) Severity & Retest Criteria.**

---

### 🔴 Finding 0 (`P0` URGENT): `V8-FND-15 (Operational Critical)` — The `srgit.com` Domain Is Due to Expire in `14` Days (`2026-12-19`)

- **Severity / Priority:** **`P0` Immediate Operational Critical (`Proof Level: P2`)**
- **Affected Asset:** `srgit.com` (`AST-002` + cascading impact on `AST-001`, `AST-003`, and `@srgit.com` email services)
- **Verified Evidence IDs:** `EVD-V19-001`, `EVD-V19-002B`, `EVD-002`

#### 1. Finding Meaning

The official Verisign registry record for your primary corporate domain, `srgit.com` (`EVD-V19-001`), shows that it is due to expire at **`2026-12-19T13:31:56Z` (19 December 2026)**. The report date is **`2026-12-05`**, which means only **`14` calendar days** remain before expiry. In addition, DNSSEC is disabled for the domain (`delegationSigned: false`) and `CAA` records are absent.

#### 2. Live Verified Proof (`EVD-V19-001` — Direct Verisign RDAP Capture)

```json
{
  "srgit.com": {
    "status": ["client transfer prohibited"],
    "events": {
      "registration": "2007-12-19T13:31:56Z",
      "expiration": "2026-12-19T13:31:56Z",
      "last changed": "2025-12-19T17:26:31Z"
    },
    "secureDNS": { "delegationSigned": false },
    "nameservers": [
      "SUNRISE.EARTH.ORDERBOX-DNS.COM",
      "SUNRISE.MARS.ORDERBOX-DNS.COM",
      "SUNRISE.MERCURY.ORDERBOX-DNS.COM",
      "SUNRISE.VENUS.ORDERBOX-DNS.COM"
    ]
  }
}
```

#### 3. How Could an Attacker Exploit or Abuse This?

1. **Registrar Expiry Trap / Domain Drop-Catching:** Cybercriminals use automated scripts (“drop-catchers”) to monitor corporate domains approaching expiry. If billing fails or auto-renewal is disabled and the domain passes its redemption grace period, an attacker or domain broker could acquire `srgit.com` through a legal auction or re-registration.
2. **Immediate Catch-All Email Hijacking:** Once an attacker controls the expired domain, they could configure wildcard MX records and intercept password-reset messages and incoming client enquiries sent to the domain, including messages associated with Google Workspace and SaaS applications.
3. **Registrar Account Takeover Timing:** Near expiry, IT teams may be expecting urgent renewal messages. An attacker could exploit this timing by sending fake “Registrar Renewal Suspension” phishing emails to steal registrar login and billing credentials.

#### 4. Is This Possible Right Now? (Preconditions)

- **Active domain hijacking is not currently possible** because the `client transfer prohibited` EPP lock is present and `2026-12-19` has not yet arrived. However, **if auto-renewal is disabled or the payment card fails**, a total outage could begin after the `14`-day window without any hacking (`P2` Confirmed Operational Countdown).

#### 5. What Happens If It Is Not Fixed?

- **After `2026-12-19`:** `https://www.srgit.com/`, all subdomains, SSL renewals, and the entire Google Workspace corporate email service (`*@srgit.com`) could stop working. Search visibility could collapse, and if the domain is lost, brand impersonation and password-reset interception could become possible.

#### 6. What Is Required to Prevent This & What Is the Benefit of Fixing It?

- **Required Action (`REM-08`):** Log in to the registrar portal and complete manual renewal immediately for at least `1–3` years. Verify the payment card, enable hardware/app-based **MFA** on the registrar account, and confirm the `clientDeleteProhibited` / registrar lock.
- **Benefit of the Fix:** Prevents a complete outage, removes the domain drop-catching exposure, and secures the domain through `2027–2029+`.

---

### 🔴 Finding 1 (`P0` CRITICAL): `V8-FND-01` — Duplicate `v=spf1` DNS Records (`PermError`) + Missing `DMARC` (`AP-02`)

- **Severity / Priority:** **`P0` Immediate Risk (`Proof Level: P2 Condition Reproduced`)**
- **Affected Asset:** `srgit.com` authoritative DNS (`AST-002`)
- **Verified Evidence IDs:** `EVD-001`, `EVD-V8-004`, `EVD-V12-002`, `EVD-V19-002`, `EVD-V19-014`, `EVD-V19-016`

#### 1. Finding Meaning

`SPF` (Sender Policy Framework) and `DMARC` tell email servers around the world **which servers are allowed to send messages using the `@srgit.com` identity and what to do when a forged message is received**.

The authoritative OrderBox DNS for `srgit.com` publishes **two separate `v=spf1` records** at the same time (`titan` and `google`). RFC 7208 states that when more than one `v=spf1` record is found for a domain, the receiving mail server must treat the result as a **permanent error (`PermError`)**. In addition, the **`_dmarc.srgit.com` record is completely absent**. `EVD-V19-016` also showed that the `mta-sts.srgit.com` A record still points to the old `69.167.168.8` (`LIQUIDWEB`) IP, while `_mta-sts` TXT and BIMI records are also absent.

```mermaid
sequenceDiagram
    participant ATK as "Attacker (External Fake SMTP Server)"
    participant DNS as "OrderBox DNS (SOA 2026011403)"
    participant VIC as "Client / Staff Mail Server (Gmail / Outlook)"

    ATK->>VIC: Sends phishing email claiming From: ceo@srgit.com
    VIC->>DNS: Query TXT SPF for srgit.com
    DNS-->>VIC: Returns TWO TXT records: "v=spf1 include:spf.titan.email ~all" AND "v=spf1 include:_spf.google.com -all"
    Note over VIC: RFC 7208 Rule Violation -> SPF evaluates as PermError!
    VIC->>DNS: Query TXT _dmarc.srgit.com
    DNS-->>VIC: SOA Negative / Absent (No DMARC Policy p=reject!)
    Note over VIC: No reject policy + broken SPF -> a spoofed email may reach an inbox or spam folder without a clear warning!
```

#### 2. Live Verified Proof (`EVD-V19-002` & `EVD-V19-014` Authoritative DNS Queries)

```dns
; Authoritative Nameserver: sunrise.earth.orderbox-dns.com (SOA Serial: 2026011403)
srgit.com.  IN  TXT  "v=spf1 include:spf.titan.email ~all"          ; <-- Conflicting SPF #1
srgit.com.  IN  TXT  "v=spf1 include:_spf.google.com -all"         ; <-- Conflicting SPF #2 -> RFC 7208 PermError!
srgit.com.  IN  TXT  "MS=B8A0B9F60C510CC730CD9CD921767C01999E6692" ; Legacy M365 token

; Authoritative MX (EVD-V19-014) — ALL 7 MX records point EXCLUSIVELY to Google Workspace:
srgit.com.  10  IN  MX  aspmx.l.google.com.
srgit.com.  20  IN  MX  alt1.aspmx.l.google.com. / alt2.aspmx.l.google.com.
srgit.com.  30  IN  MX  aspmx2..5.googlemail.com.

; DKIM Selectors Active:
google._domainkey.srgit.com.  IN  TXT  "v=DKIM1; k=rsa; p=MIIBIjAN... (2048-bit RSA)"
titan1._domainkey.srgit.com.  IN  TXT  "v=DKIM1; k=rsa; p=MIGfMA0G... (Legacy Titan Key)"

; DMARC / MTA-STS TXT / CAA (EVD-V19-002B & EVD-V19-016):
_dmarc.srgit.com.     ->  ABSENT (NXDOMAIN / SOA Negative)
_mta-sts.srgit.com.   ->  ABSENT (while mta-sts.srgit.com A = legacy 69.167.168.8 LIQUIDWEB!)
```

#### 3. How Could an Attacker Exploit This?

1. An attacker could use any open/custom SMTP server or cloud relay to craft an email with `MAIL FROM` or a `From:` header claiming to be `contact@srgit.com` or an SRGIT director.
2. When the recipient's mail server checks SPF for `srgit.com`, it receives a `PermError`; the SPF evaluation therefore does not produce a normal, reliable `-all` failure result.
3. When the server checks `_dmarc.srgit.com`, it finds no `p=quarantine` or `p=reject` policy and no `rua=` reporting address. As a result, **the SRGIT security team may have no DMARC telemetry** showing that someone is sending forged messages using its identity.

#### 4. Is This Possible Right Now?

- **The DNS flaw is 100% live and reproducible (`P2`)**, but a controlled test-email delivery check (`AP-02-T03`) was not run because an approved `R2` test mailbox was unavailable (`BLK-02`).

#### 5. What Happens If It Is Not Fixed?

- **Business Email Compromise (BEC) & Invoice Fraud:** An attacker could impersonate `@srgit.com` and persuade clients to redirect payments or trick staff into password resets and phishing workflows.
- **Legitimate Email Delivery Problems:** Under modern bulk-sender requirements from Gmail and Microsoft, legitimate company emails with `SPF PermError` and no `DMARC` may be routed to spam or rejected.

#### 6. What Is Required to Prevent This & What Is the Benefit of Fixing It?

- **Required Action (`REM-01`):** Remove the duplicate `v=spf1` records and retain **one valid merged `v=spf1` record** (`v=spf1 include:_spf.google.com -all` — provided Titan is not used for outbound mail). Remove or update unused `titan1._domainkey` and the legacy `mta-sts A` record. Publish `v=DMARC1; p=none; rua=mailto:...` at `_dmarc.srgit.com`, then migrate from `p=none` to `p=quarantine` and ultimately `p=reject` after monitoring.
- **Benefit of the Fix:** Reduces spoofing of the exact `@srgit.com` domain, provides DMARC aggregate reports for unauthorized senders, and improves legitimate client email deliverability.

---

### 🔴 Finding 2 (`P0` LATENT CRITICAL): `V8-FND-02` — Elementor Pro `4.2.1` Unauthenticated Arbitrary File Upload RCE Advisory (`CVE-2026-32475`, CVSS `9.0`, `AP-03`)

- **Severity / Priority:** **`P0` Urgent Patch Required (`Proof Level: P1 — Public Surface Upload Precondition Disproved on 54/54 Pages`)**
- **Advisory Metrics (`EVD-V12-001` / `EVD-V19-004`):** `CVE-2026-32475` · CNA `Patchstack` (`2026-08-19`) · **CVSS `9.0 CRITICAL`** (`Wordfence 9.8`) · **`CWE-434`** · **EPSS `40.82%` (`98.69th percentile`)** · **In-the-Wild Attacks Reported (`>190,000` blocked attempts by Wordfence)**
- **Fixed Version Required:** **Elementor Pro `>= 4.2.2`** (Live Observed: **`4.2.1`**)

#### 1. Finding Meaning & Adversarial Logic Diagram

Elementor Pro versions **`<= 4.2.1`** contain a severe file-upload validation flaw (`CVE-2026-32475`, `CWE-434`). If a site has a **published Elementor Form widget containing a File Upload field (especially one that is not required)**, an unauthenticated attacker may be able to exploit a mismatch between the validation loop and file-processing loop to upload a dangerous `.php` web shell.

```mermaid
flowchart LR
    S1["Step 1 (CONFIRMED LIVE): frontend.min.js?ver=4.2.1 -> Vulnerable Elementor Pro <= 4.2.1 Installed"] --> S2{"Step 2 (CHECKED 54/54 URLs): Does any public page expose Elementor Form <input type='file'>?"}
    S2 -->|"Observed Across 54/54 Sitemap URLs"| DIS["RESULT: 0 File Upload Inputs Found -> Public Exploitability DISPROVED Today (P1 Latent Risk)"]
    S2 -->|"Future Risk: Admin/Editor Adds 1 Upload Field OR Hidden Non-Sitemap Landing Page"| EX["Unauthenticated attacker uploads malicious PHP payload -> Remote Code Execution (RCE) + full site and database takeover!"]
```

#### 2. Live Verified Proof (`EVD-010`, `EVD-018`, `EVD-026`, `EVD-V19-012`)

```html
<!-- Confirmed live across homepage, /services/, /contact-us/ (EVD-V19-010 / 012) -->
<script src="https://www.srgit.com/wp-content/plugins/elementor-pro/assets/js/frontend.min.js?ver=4.2.1"></script>
<!-- Public Sitemap Upload Field Crawl Result (EVD-018 / EVD-026): -->
Crawled Sitemap URLs: 54 / 54 | <input type="file"> instances found: 0
```

#### 3. How Could an Attacker Exploit It, and Is It Possible Today?

- **Attack Mechanics:** An attacker could first identify `wp-content/plugins/elementor-pro/assets/js/frontend.min.js?ver=4.2.1` using scanners or search-engine queries. The `40.82%` EPSS score indicates that automated botnets may actively scan for this issue. The attacker would then target forms containing a file-upload field, attempt to bypass MIME/extension validation through request manipulation, place a `.php` file in `wp-content/uploads/elementor/forms/`, and attempt to execute it through the browser to obtain a server shell.
- **Is It Possible Today?** **This attack path is blocked/disproved on the `54` public pages crawled today**, because no public `<input type="file">` widget was found. However, this is a **latent critical risk**: if a private/draft/non-sitemap page contains such a form, or a developer adds a “Career / Resume Upload” form in the future, automated exploitation could become possible very quickly.

#### 4. What Happens If It Is Not Fixed, and What Is Required to Prevent It?

- **If Not Fixed:** Potential full Remote Code Execution (`RCE`), theft of database/customer enquiries, website defacement or ransomware, and hosting-server blacklisting.
- **Required Control (`REM-02`):** After taking a complete database/file backup, immediately update **Elementor Pro to `>= 4.2.2` (preferably the latest supported release)**. Disable PHP execution inside `wp-content/uploads/` using an appropriate server rule (for example, a carefully validated `.htaccess` script block), and audit internal `wp_postmeta` to confirm that no unlisted page has an active upload widget.

---

### 🔴 Finding 3 (`P0` HIGH/CRITICAL): `V8-FND-03` — Max Mega Menu `3.10.6` Unauthenticated XSS (`CVE-2026-134992`) + Legacy Pro `2.4.2` (`19+` Months Stale & DOM Sinks, `AP-01`)

- **Severity / Priority:** **`P0` Urgent (`Proof Level: P2 Condition Reproduced — Outdated Code + Pro Sinks + 0 CSP`)**
- **Advisory Metrics:** `CVE-2026-134992` · CNA `Patchstack` (`2026-11-27`) · **CVSS `7.1 HIGH`** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L`) · **`CWE-79` Stored XSS**
- **Fixed Version Required:** **Max Mega Menu `>= 3.10.11`** (Live Observed: **`3.10.6`** + **`megamenu-pro 2.4.2`**, dated `2025-04-14`)

#### 1. Finding Meaning & Live Proof (`EVD-010`, `EVD-026`, `EVD-V19-012`, `EVD-V19-013`)

The plugin that powers the website's navigation menu, `Max Mega Menu 3.10.6`, is outdated and within the affected range (`<= 3.10.10`). The site also runs **`megamenu-pro 2.4.2`**, whose `readme.txt` timestamp is **`2025-04-14` (more than `19` months old)**. Our static JavaScript audit (`EVD-V19-013`) also found **`jquery_html=2` (`.html(d`) dynamic DOM injection patterns** inside `megamenu-pro/assets/public.js?ver=2.4.2`. Most importantly, **the website has no `Content-Security-Policy (CSP)` header**, meaning the browser has no CSP policy to restrict injected scripts (`AP-01-T02 CONFIRMED`).

#### 2. How Could an Attacker Exploit It & What Are the Prerequisites?

1. An attacker could trigger or store a malicious JavaScript payload through `CVE-2026-134992` or a menu-customization/input flow (`PR:N`, `UI:R` — a user or administrator only needs to view the relevant menu or page).
2. Because the site has **no `CSP` header (`0 / 6` headers)** and a logged-in WordPress administrator may also browse the public front end, the attacker's script could execute in the administrator's browser context when that administrator opens the affected page.
3. The script could then attempt to obtain a WordPress nonce, create a hidden **Administrator** user, generate an `Application Password`, or silently call the **Angie 1.1.19 AI super-admin PHP execution** route.

- **Actual Boundary Today:** Version `3.10.6` (`T01`) and the missing CSP (`T02`) are proven live (`P2`). However, an actual XSS payload test (`T03`) was not run because staging was unavailable (`BLK-03`) and the safe-testing policy prohibits it (`BLK-10`).

#### 3. Risk of Not Fixing It vs. Benefit of Fixing It (`REM-03`, `REM-18`)

- **If Not Fixed:** Visitor-browser redirection/malvertising or administrator-session hijacking (`XSS -> Full WP Admin Takeover`).
- **Required Control & Benefit:** Update Max Mega Menu to **`>= 3.10.11`**, upgrade `megamenu-pro 2.4.2` to a genuine licensed current version or deactivate it, and deploy a **CSP header**. This removes both the vulnerable component and a major script-execution channel.

---

### 🔴 Finding 4 (`P0` HIGH): `V8-FND-04` — Yoast SEO & Yoast SEO Premium `26.8` Multiple CVEs (`CVE-2026-120413`, `10821` RCE, `1293`, `3427`, `AP-04` / `AP-07`)

- **Severity / Priority:** **`P0` Urgent (`Proof Level: P2 Condition Reproduced — Version v26.8 + Live /yoast/v1/get_head 200 OK`)**
- **Affected Asset:** `www.srgit.com` (`AST-003`)

#### 1. Finding Meaning & Reconciled Authoritative CVEs (`EVD-V19-004` & `EVD-V19-017`)

Live HTML and the `/wp-json/wp/v2/users` screenshot (`proof_03_wp_users_admin_leak.png`) clearly show:

`<!-- This site is optimized with the Yoast SEO Premium plugin v26.8 (Yoast SEO v26.8) -->`

This version falls within the vulnerable ranges for **four separate CVEs**:

| CVE ID | Affected Product & Range | Fixed Version | CVSS / Required Role | Potential Exploitation Impact |
|---|---|---|---|---|
| **`CVE-2026-120413`** | Yoast SEO `< 28.9` | **`28.9`** | `3.7 Low` (`PR:N` **Unauthenticated**) | Headless REST `/yoast/v1/get_head?url=...` may expose a private/draft post's title, author, date, and content excerpt without a viewability check (if the URL is known or guessed). |
| **`CVE-2026-10821`** | Yoast SEO Premium `< 27.6.1` | **`27.6.1`** | `6.6 Med` (`PR:H` Author+ / Admin+) | **Arbitrary Apache `.htaccess` directive injection -> Remote Code Execution (`RCE`)!** |
| **`CVE-2026-1293` & `3427`** | Yoast SEO `<= 26.8` / `<= 27.1.1` | **`26.9` / `27.2`** | `6.4 Med` (`PR:L` Contributor+) | Stored XSS through Gutenberg `yoast-schema` and `jsonText` block attributes. |

![Live wp/v2/users Screenshot Proving Admin & Yoast v26.8](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_03_wp_users_admin_leak.png)

![Live /wp-json/yoast/v1/get_head Unauthenticated 200 OK Proof](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_06_yoast_get_head_json.png)

#### 2. Attacker Exploitation Chain & Practical Feasibility

1. **Unauthenticated Recon (`AP-04` — `P2` Reproduced Live):** The live probe `GET /wp-json/yoast/v1/get_head?url=https://www.srgit.com/` directly returns **`HTTP 200 OK` (`10,287` bytes)** (`EVD-V19-010`). If an attacker obtains the URL of a hidden/private draft post (or guesses its slug, such as `/home-page-changes/` or internal templates visible in the `?s=library` results in `EVD-V19-012`), Yoast head metadata may be exposed. Because no private canary slug was available, `AP-04-T03` remains `NOT_EXECUTED`.
2. **Post-Authentication / Contributor Escalation -> `.htaccess` RCE (`AP-07`):** If an attacker gains access to a Contributor/Author account through phishing or credential compromise, `CVE-2026-1293` XSS could help compromise an administrator session. Through `CVE-2026-10821`, the attacker could inject Apache directives such as `AddType application/x-httpd-php` into `.htaccess`, causing uploaded images to be interpreted as PHP and potentially achieving **full server RCE**. (`EVD-016` shows `/yoast/v1/redirects/settings` registered in the live schema; unauthenticated access returns `401`.)

#### 3. Fix & Impact (`REM-04`)

- **If Not Fixed:** Private draft information may leak, while a low-privilege Contributor/Author account could become a route to `.htaccess` manipulation and Apache server RCE.
- **Required Action:** Upgrade Yoast SEO Free to **`>= 28.9`** and Yoast SEO Premium to **`>= 27.6.1`**. Restrict HTML version comments/schema disclosures, and disable the public REST head endpoint if the site does not use a decoupled frontend.

---

### 🟠 Finding 5 (`P1` HIGH): `V8-FND-05` — No Visible MFA/CAPTCHA at the Login Perimeter + `Application Passwords` Active (`302`) + **`Angie 1.1.19` Super-Admin PHP Execute & MCP Plane** (`AP-08` / `AP-09`)

- **Severity / Priority:** **`P1` High Risk (`Proof Level: P2 Condition Reproduced on Login UX; P1/Blocked on Angie Unauth 401`)**
- **Verified Evidence IDs:** `EVD-016`, `EVD-026`, `EVD-V8-003`, `EVD-V19-010`, `visuals/proof_02_wp_login_surface.png`

#### 1. Finding Meaning (Three Layers Combine to Create a Dangerous Multiplier)

This finding combines **three separate layers**:

1. **Soft Front Door (`/wp-login.php`):** The live Playwright screenshot (`proof_02_wp_login_surface.png`) and DOM audit (`EVD-V8-003`) show no visible CAPTCHA, Cloudflare Turnstile, or pre-authentication MFA field on `wp-login.php`. `/wp-login.php?action=lostpassword` is also accessible (`200 OK`). Cookies have `Secure; HttpOnly` set, but the `SameSite` flag is missing (`EVD-V19-016`).
2. **Long-Lived API Credential (`authorize-application.php`):** `GET /wp-admin/authorize-application.php` returns a `302 Found` redirect (`EVD-V19-010`), indicating that the WordPress Application Passwords feature is enabled. Application Passwords are **24-character tokens** that can often authenticate REST API requests without going through an interactive MFA prompt after an administrator has authorized them.
3. **Powerful Control Plane Inside WordPress (`Angie 1.1.19` + `MCP` + `WP Abilities`):** The `EVD-016` REST schema audit identified the **Angie 1.1.19** Elementor AI Assistant plugin (`window.angiePlugin v1.1.19`). It registers **`31` routes**, including **`POST /wp-json/angie/v1/super-admin/execute`** (argument: **`code`**), `GET /super-admin/read` (`path`), `GET /super-admin/list` (`path`), `PATCH/PUT /snippets/{id}/files`, and `/mcp/mcp-adapter-default-server`.

![Live wp-login.php Screenshot Without Visible CAPTCHA or MFA](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_02_wp_login_surface.png)

#### 2. Attacker Exploitation Mechanics (Step by Step — Post-Authentication Multiplier)

```mermaid
flowchart TD
    L1["1. Unauthenticated /wp-login.php (0 CAPTCHA / 0 UI MFA) + Admin Username Known"] -->|"If Password Is Phished, Sprayed (Untested R4), or Admin XSS Session Hijacked"| L2["2. Authenticated Admin Session or Application Password Obtained"]
    L2 --> L3["3. Attacker Calls REST Route: POST /wp-json/angie/v1/super-admin/execute (param: code)"]
    L2 --> L4["4. Attacker Reads wp-config.php Database Passwords via GET /angie/v1/super-admin/read (param: path)"]
    N["NOTE ON CURRENT CONTROL STATE:"] -->|"EVD-V8-003 & EVD-V19-010 Verified Unauthenticated Calls to All 12 Probed Angie/MCP/Abilities Routes Strictly Return 401/403/404!"| SAFE["Unauthenticated Attacker BLOCKED at Boundary Today (AP-09 = BLOCKED_BY_CONTROL)"]
```

- **Important Verification Note:** An unauthenticated attacker **cannot directly execute** `/angie/v1/super-admin/execute` today. Live checks confirmed that `/angie/v1/super-admin/status`, `/mcp/mcp-adapter-default-server`, and `/wp-abilities/v1/abilities` all return **`HTTP 401 Unauthorized` (`98` bytes)** (`AP-09-T02 = BLOCKED_BY_CONTROL`). However, if an administrator's password is exposed or XSS is triggered, the attacker would not need to upload a plugin: **Angie's `super-admin/execute` route provides an API for executing PHP code directly.**

#### 3. Required Controls (`REM-07`, `REM-09`, `REM-10`, `REM-12`) & Expected Impact

- **Required Actions:** Disable/uninstall **`Angie 1.1.19` and unused `MCP` plugins** in production. If Application Passwords are not required, disable them using `add_filter('wp_is_application_passwords_available', '__return_false')`. Enforce phishing-resistant **TOTP/WebAuthn MFA** for all WordPress administrators and add **Cloudflare Turnstile + rate limiting** to `wp-login.php` (test lockout behavior safely in staging).
- **Benefit of the Fix:** Even if a password or token is exposed, an attacker will have fewer opportunities to log in or use the REST code-execution plane.

---

### 🟠 Finding 6 (`P1` HIGH): `V8-FND-06` — `admin` Username, Email Hint (`contact@srgit.com`), and Gravatar Hash Exposed Through `5` Separate Vectors (`AP-08`)

- **Severity / Priority:** **`P1` High Identity Exposure (`Proof Level: P2 Condition Reproduced Live`)**
- **Verified Evidence IDs:** `EVD-014`, `EVD-026`, `EVD-V8-003`, `EVD-V19-010`, `EVD-V19-016`, `visuals/proof_03_wp_users_admin_leak.png`

#### 1. Finding Meaning & the Exact `5` Live Disclosure Vectors

The primary Administrator login username for the WordPress website is literally **`admin`** (`id=1`). Instead of remaining private, it is exposed to anyone without logging in through **five separate public URLs** (reconfirmed live on `2026-12-03/05`):


1. `GET /wp-json/wp/v2/users?per_page=100` -> `200 OK` (`id: 1, name: "admin", slug: "admin", url: "https://srgit.in"`, Gravatar MD5/SHA hash `83283854b609b8aa5a8cc967bec2c92150c1e045e0d0469a7dcca15c5b25a419`, Yoast JSON-LD `"email":"contact@srgit.com"`).
2. `GET /author/admin/` -> `200 OK` (`113,885` B HTML profile archive).
3. `GET /author-sitemap.xml` -> `200 OK` (`726` B, XML listing `<loc>https://www.srgit.com/author/admin/</loc>`).
4. `GET /wp-json/oembed/1.0/embed?url=https://www.srgit.com/` -> `200 OK` (`2,426` B, JSON `author_name: "admin"`, `author_url: ".../author/admin/"`).
5. `GET /feed/` -> `200 OK` (`11,982` B RSS feed `<dc:creator><![CDATA[admin]]></dc:creator>`).

#### 2. How Could an Attacker Use This? & Guardrail

- **Guardrail (§5.3):** Public exposure of a username does **not** mean that the account has been compromised. This is **Identity Enumeration (`P2`)**.
- **How Attackers Could Chain It:** Once a password-spraying bot knows that the login username is `admin` (a common generic target) and has an email hint of `contact@srgit.com`, it no longer needs to discover those identity details. Attackers could target `wp-login.php` with leaked/common passwords or tailored spear-phishing attempts against that exact account.
- **Fix (`REM-11`):** Replace the generic `admin` user with a **non-guessable internal login handle** while keeping a separate public display name. Harden the REST `/wp/v2/users` response, `author-sitemap.xml`, `?author=N` redirects, oEmbed author fields, and RSS `<dc:creator>` metadata.

---

## Chapter 5: Deep-Dive Findings Analysis — Component CVEs, Supply Chain, CORS, Hygiene & `421`-Route API Surface (`V8-FND-07` – `V8-FND-15` + `UNK-07/09`)

![25-CVE & Plugin Version Gap Chart](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_02_plugin_cve_landscape.png)

This chapter examines application plugins, hidden blind spots, custom-code audit results, supply-chain dependencies, CORS reflection, browser security headers, server hygiene, and WordPress's **`421` REST API endpoints** using the same **eight-point adversarial framework**.

---

### 🟠 Finding 7 (`P1` HIGH): `V8-FND-07` — Elementor Core `4.2.3` (`5` CVEs Including Reconciled `CVE-2026-109883` `7.1 HIGH PR:N` Unauthenticated XSS & `CVE-2026-11905` Private Draft Leak, `AP-05`)

- **Severity / Priority:** **`P1` High Risk (`Proof Level: P1 Live Build + P1/R2 Blocked`)**
- **Affected Asset:** `www.srgit.com` (`AST-003`) · Live Observed Build: **`Elementor 4.2.3`** (Fixed Target: **`>= 4.3.6`**)
- **Verified Evidence IDs:** `EVD-010`, `EVD-016`, `EVD-V8-003`, `EVD-V19-004`, `EVD-V19-012`, `EVD-V19-017`

#### 1. Finding Meaning

`Elementor` is not merely a design tool; it is the website's **core page-rendering engine** (`76` REST routes under `/wp-json/elementor/v1/*` and `<meta name="generator" content="Elementor 4.2.3..." />`). Our `EVD-V19-017` advisory cross-check identified a **critical misclassification in the earlier V12 summary**:

1. **`CVE-2026-109883` (`7.1 HIGH` — `PR:N` UNAUTHENTICATED XSS!):** Earlier notes incorrectly classified this as `6.4 Contributor+`. However, the **authoritative Patchstack CNA (`2026-11-06`)** and **Tavily (`PowerSEC` / `Rapid7`)** indicate that this is a **`PR:N` (Unauthenticated) Stored/Reflected XSS** vulnerability affecting `Elementor <= 4.3.5`.
2. **`CVE-2026-11905` (`4.3 Med`, `Contributor+`, `CWE-862`):** Through the `is_public` and `keys_conversion_map` schema arguments of `/wp-json/elementor/v1/post`, a low-privilege Contributor may be able to read the `post_content` and plaintext `post_password` of internal private, pending, draft, or password-protected posts.
3. **`CVE-2026-104718` (`6.8 Med`, Admin+ Element ID XSS)** and **`CVE-2026-120850` (`6.5 Med`, Contributor+ Stored XSS)** — both remain within the affected range through `<= 4.3.5`.
4. **`CVE-2026-62062` (`8.8 HIGH` CSRF):** The Patchstack CNA lists the affected range as `<= 4.3.1` (including `4.2.3`), while the PowerSEC technical write-up narrows it to `4.3.0–4.3.1`.

#### 2. Live Verified Proof (`EVD-010`, `EVD-016`, `EVD-V8-003`, `EVD-V19-012`)

```http
# 1. Live HTML Meta Generator Tag (Observed on /, /services/, /contact-us/):
<meta name="generator" content="Elementor 4.2.3; features: e_font_icon_svg, additional_custom_breakpoints; settings: css_print_method-external, google_font-enabled, font_display-swap">

# 2. Live Unauthenticated Probe Against Sensitive Route (AP-05-T02 Control Check):
GET https://www.srgit.com/wp-json/elementor/v1/post?is_public=false HTTP/1.1
-> HTTP/1.1 401 Unauthorized (98 bytes)
```

#### 3. How Could an Attacker Exploit It? (Step by Step)

1. **Path A (`CVE-2026-109883` Unauthenticated XSS):** An attacker could target a vulnerable Elementor front-end input/widget vector and attempt to inject a JavaScript payload without logging in (`UI:R` — a visitor or administrator would need to trigger it).
2. **Path B (`CVE-2026-11905` + `120850` Contributor Escalation):** If a team member's or freelance Contributor's account were phished or exposed, the attacker could call `/wp-json/elementor/v1/post` with `is_public=false` to attempt to extract confidential upcoming client pages, unpublished offers, and post passwords. The attacker could then attempt to insert Stored XSS into a page widget and hijack an administrator session.

#### 4. Is Exploitation Possible Today? (Prerequisites & Boundary)

- An unauthenticated caller **cannot directly access** `/elementor/v1/post` (`HTTP 401` is enforced — `AP-05-T02`). The actual payload was not executed because Contributor-role testing (`R2`, `BLK-02`) and staging (`R3`, `BLK-03`) were unavailable. However, build `4.2.3` is more than `13` minor patches behind `4.3.6`, leaving unauthenticated `CVE-2026-109883` (`PR:N`) as a significant active risk.

#### 5. What Happens If It Is Not Fixed? & 6. What Is Required to Prevent It? (`REM-06`)

- **If Not Fixed:** Unpublished business strategy and password-protected landing pages could be exposed, and Visitor/Admin XSS could lead to website compromise.
- **Required Control:** **Upgrade Elementor Core to `>= 4.3.6`**. A single official update is expected to address all **five CVEs**, including the disputed `CVE-2026-62062` and `PR:N` `109883`. Also deploy a `Content-Security-Policy` header.

#### 7. Benefit of the Fix & 8. Retest Criteria

- **Benefit:** The page-builder core will be hardened, and compatibility should remain cleaner alongside the Elementor Pro update (`REM-02`).
- **Retest Pass Rule:** The live `<meta name="generator">` should show `Elementor >= 4.3.6`.

---

### 🟠 Finding 8 (`P1` HIGH): `V8-FND-08` — Premium Addons for Elementor `4.11.117` (`CVE-2026-131766` Unauthenticated `PR:N` Broken Access Control + `2` Stored XSS Issues)

- **Severity / Priority:** **`P1` High Risk (`Proof Level: P1 — Version Confirmed on All Probed Pages`)**
- **Affected Asset:** `www.srgit.com` (`AST-003`) · Live Build: **`4.11.117`** (Fixed: **`>= 4.11.120`**)
- **Verified Advisories (`EVD-V19-017`):**
  - **`CVE-2026-131766`:** CNA `Patchstack` (`2026-11-20`) · **CVSS `5.3 MEDIUM`** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N`) · **`CWE-862` Missing Authorization (`PR:N` Unauthenticated!)**
  - **`CVE-2026-131743` & `CVE-2026-129012`:** CNA `Patchstack` · **CVSS `6.5 MED`** (Contributor+ Stored XSS)

#### 1. Finding Meaning & 2. Live Proof (`EVD-010`, `EVD-V19-012`)

The script `premium-addons-for-elementor/assets/frontend/min-js/elements-handler.min.js?ver=4.11.117` loads on every checked page (`/`, `/services/`, and `/contact-us/`), placing the installed version within the affected range (`<= 4.11.119`). The `EVD-V19-017` CNA check confirmed that `CVE-2026-131766` is a **`PR:N` (no login required) missing-authorization defect** that may allow an unauthenticated attacker to bypass a specific AJAX/widget capability check.

#### 3. How Could an Attacker Exploit It? & 4. Prerequisites

1. An attacker could use passive asset fingerprinting (`?ver=4.11.117`) to identify the vulnerable target.
2. Through `CVE-2026-131766`, the attacker could attempt to trigger an AJAX endpoint with a missing nonce/capability check and perform an unauthorized state or data modification (`I:L`). Alternatively, after compromising a Contributor account, the attacker could attempt Stored XSS through the `131743` / `129012` widgets.
- **Boundary:** Active payload exploitation (`R3` / `BLK-03` & `BLK-10`) was intentionally skipped. The report therefore records an advisory/version match, not a confirmed exploit.

#### 5. Risk of Not Fixing It, 6. Fix (`REM-06`), 7. Benefit & 8. Retest

- **If Not Fixed:** An unauthenticated broken-access-control action may be exposed, alongside Contributor-level XSS privilege-escalation risk.
- **Required Control & Benefit:** Upgrade **Premium Addons for Elementor to `>= 4.11.120`**. This is expected to address the `PR:N` broken-access-control issue and both XSS CVEs.
- **Retest Pass Rule:** The HTML script version should show `?ver>=4.11.120`.

---

### 🟠 Finding 9 (`P1` HIGH): `V8-FND-09` — Image Optimizer `1.7.7` Path Traversal / Arbitrary File Deletion -> `wp-config.php` Reset Hijack (`CVE-2026-109889`, `AP-06`)

- **Severity / Priority:** **`P1` High Availability & Site Takeover Risk (`Proof Level: P1 — Live readme.txt 200 OK Confirmed`)**
- **Affected Asset:** `www.srgit.com` (`AST-003`) · Live Build: **`1.7.7`** (Fixed: **`>= 1.7.8`**)
- **Advisory Metrics (`EVD-V12-001` / `EVD-V19-017`):** `CVE-2026-109889` · CNA `Patchstack` (`2026-11-22`) · **CVSS `6.8 Medium`** (`CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:N/I:N/A:H`) · **`CWE-22` Path Traversal** · EPSS `0.76%`

#### 1. Finding Meaning & 2. Live Visual + HTTP Proof

The website has `Image Optimizer by Elementor` installed, and its `readme.txt` file is served publicly with **`200 OK` (`16,305` bytes)** without access restrictions (`Last-Modified: 2026-10-06`). On `2026-12-05`, the Playwright Chromium screenshot confirmed that **`Stable tag: 1.7.7`** was still active (within the `<= 1.7.7` vulnerable range):

![Live image-optimization/readme.txt Screenshot Showing Vulnerable Stable tag 1.7.7](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_07_image_opt_readme.png)

```http
# Live Check (EVD-026, EVD-V8-003, EVD-V8-005):
GET /wp-content/plugins/image-optimization/readme.txt -> HTTP 200 OK (Stable tag: 1.7.7)
GET /wp-json/image-optimizer/v1/stats                 -> HTTP 401 Unauthorized (Blocked Unauth)
GET /wp-json/image-optimizer/v1/backups               -> HTTP 404 Not Found
```

#### 3. How Could an Attacker Exploit It? (The `wp-config.php` Setup-Wizard Kill Chain)

1. **Unauthenticated Access Is Blocked Today (`AP-06-T02`):** The positive finding is that an unauthenticated request to `/image-optimizer/v1/stats` currently receives `401`, and the path-traversal issue requires `PR:H` (Admin/high-privilege role).
2. **Post-Authentication / Chained Impact (`AP-06-T03`):** If an attacker obtains an administrator session through XSS (`AP-01`), CSRF, or a compromised administrator password (`AP-08`), or otherwise obtains `R2` privileges, `CVE-2026-109889` could potentially allow a crafted image-optimization file path such as `../../wp-config.php` to delete the server's **`wp-config.php`** file.
3. If WordPress then detects that `wp-config.php` is missing, the live company website could fail and display the **WordPress Installation Setup Screen (`wp-admin/install.php`)**. An attacker might then try to connect the installation flow to an attacker-controlled remote MySQL database and create a new Administrator account, leading to a persistent takeover.

#### 4. Prerequisites, 5. Damage If Not Fixed, 6. Required Fix (`REM-05`), 7. Benefit & 8. Retest

- **If Not Fixed:** A post-authentication flaw could cause a total site outage (`A:H`) and may create an opportunity to hijack the database reinstallation process.
- **Required Control:** Upgrade to **`Image Optimizer >= 1.7.8`**, block public access to all `readme.txt` / `changelog.txt` files with a server rule (`403`), and keep file permissions restrictive.
- **Retest Pass Rule:** Public access to `image-optimization/readme.txt` should return `403/404`, and the backend plugin inventory should show version `>= 1.7.8`.

---

### 🟠 Finding 10 (`P1` MEDIUM-HIGH): `V8-FND-10` — Contact Form 7 (`6.1.7`) Has `0` CAPTCHA/Turnstile Anti-Bot Protections + Mail-Tag Exposure (`CVE-2026-120406`, `BL-01`)

- **Severity / Priority:** **`P1` Business Logic, Brand Spam & Information Disclosure Risk (`Proof Level: P1/P2 Live DOM Verified`)**
- **Affected Asset:** `wpcf7-f2548` forms on `/`, `/services/`, and `/contact-us/` · Live Build: **`6.1.7`** (Fixed: **`>= 6.2.5`**)
- **Verified Evidence IDs:** `EVD-010`, `EVD-015`, `EVD-V19-012`, `EVD-V19-017`, `visuals/proof_05_contact_form_no_captcha.png`

#### 1. Finding Meaning & 2. Live Playwright DOM + Visual Proof (`2026-12-05`)

The website's lead-capture contact forms (`wpcf7-f2548`) run **Contact Form 7 `6.1.7`** (`< 6.2.5`, **`CVE-2026-120406` `3.7 Low PR:N` special Mail-Tag information disclosure**). On `2026-12-05`, a live Playwright DOM script on `/contact-us/` confirmed that the form contains **`0` reCAPTCHA fields, `0` Cloudflare Turnstile fields, and `0` file-upload (`<input type="file">`) inputs**. It also generated `10` console errors:

![Live /contact-us/ Contact Form 7 Screenshot Showing Zero CAPTCHA or Turnstile Protection](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_05_contact_form_no_captcha.png)

```json
// Live Playwright browser_evaluate Result on https://www.srgit.com/contact-us/ (2026-12-05):
{
  "formClass": "wpcf7-form init",
  "inputCount": 11,
  "inputs": ["hidden x6 (_wpcf7=2548, version=6.1.7, locale, unit_tag, container_post, posted_data_hash)", "text", "email", "tel", "select-one", "submit"],
  "captchaOrTurnstileDetected": false,
  "fileInputDetected": false,
  "consoleErrorCount": 10
}
```

#### 3. How Could an Attacker or Spammer Exploit It?

1. **Automated REST Lead Bombing (`BL-01`):** A bot could send repeated requests directly to `POST /wp-json/contact-form-7/v1/contact-forms/2548/feedback` without completing a challenge and potentially generate thousands of fake form submissions within minutes.
2. **SMTP Quota Exhaustion & Business Disruption:** Google Workspace daily SMTP sending limits could be consumed, causing legitimate customer auto-replies or internal alerts to bounce. Real client enquiries could also become buried under spam.
3. **Mail-Tag Disclosure (`CVE-2026-120406`):** If the form's autoresponder/confirmation emails are configured with special mail-tags (such as `_post_title` or `_post_author_email`), private draft/post context could be exposed. This depends on the form's configuration.

#### 4. Prerequisites & 5–8. Impact / Fix (`REM-06`, `REM-12`)

- **Is It Possible Today?** Automated spam abuse may be possible **without logging in**. An intentional live test submission was skipped to avoid polluting the client's inbox. The edge JavaScript gate was observed on sequential sensitive paths; the public REST `/feedback` endpoint needs a control such as Turnstile.
- **Required Control & Benefit:** Upgrade **Contact Form 7 to `>= 6.2.5`** and add server-validated **Cloudflare Turnstile (preferred) or Google reCAPTCHA v3**, together with a honeypot and rate limiting. This should protect the sales inbox and address the mail-tag CVE.

---

### 🟠 Finding 11 (`P1` HIGH): `V8-FND-11` — Sibling Malware Flags (`srgit.in 3/92`, `ar.srgit.com 1/92`) + Supply-Chain Trust (`studioux.in` CSS, `unpkg`, `0/41` SRI, `17x` `noopener`, `16` Font CORS Errors, `AP-11` / `AP-12`)

- **Severity / Priority:** **`P1` High Brand Integrity & Visitor Browser Risk (`Proof Level: P2 Condition Reproduced Live`)**
- **Verified Evidence IDs:** `EVD-010`, `EVD-011`, `EVD-015`, `EVD-V8-003`, `EVD-V19-003`, `EVD-V19-012`, `EVD-V19-016`, `visuals/proof_04_robots_txt_srgit_in.png`

![Live robots.txt Screenshot Showing srgit.in Sitemap Links](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_04_robots_txt_srgit_in.png)

#### 1. Finding Meaning & 2. Five Concrete Live Proofs

The `www.srgit.com` production site (`91.232.125.62`) and the `studioux.in` root domain are both rated **clean by `0 / 92` VirusTotal engines**. However, the production HTML and `robots.txt` still connect visitor browsers to unsafe cross-domain references and unverified third-party dependency chains:

1. **Hardcoded Links to Malware-Flagged `srgit.in` (`EVD-V19-003` + `proof_03` + `proof_04`):** The live `robots.txt` contains **`Sitemap:https://srgit.in/sitemap.xml` and `sitemap_1.xml`**. The `wp/v2/users` response contains `admin.url = "https://srgit.in"`, and `/contact-us/` still includes `srgit.in` references. However, VirusTotal flags **`srgit.in` (`3 malicious / 2 suspicious` — 2026-11-26)** and **`ar.srgit.com` (`1 malicious` — 2026-05-07)**.
2. **External CSS `@import` Hijack Surface (`studioux.in`):** Public theme/CSS code loads `@import url("https://studioux.in/mockupdesign/style.css")`. The specific CSS path returned `404` and the root domain was rated `0/92` clean, but SRGIT does not control that external vendor domain.
3. **Unpinned / Broken `<script src="https://unpkg.com">`:** The missing version and exact JavaScript file path cause the browser to report a `CORB` / redirect error (`EVD-V8-003`).
4. **`0 / 41` Subresource Integrity (`SRI`) + `17 / 17` Missing `rel="noopener noreferrer"`:** No `<script>` element has an `integrity="sha384-..."` hash. Additionally, `17` external `target="_blank"` links are exposed to **`window.opener` reverse-tabnabbing** risk.
5. **`16` Live Browser Console Errors (`2026-12-05` Playwright):** The `www.srgit.com` page attempts to load fonts from the non-www origin `https://srgit.com/wp-content/uploads/elementor/google-fonts/fonts/*.woff2`. Because the response lacks the required CORS header, **`8` fonts fail and generate `16` errors**.

#### 3. How Could an Attacker Exploit It? (Watering-Hole Supply-Chain Attack)

- If an attacker cannot directly compromise the more strongly protected `www.srgit.com` server, they could target a weaker external dependency (for example, if `studioux.in` expires or is compromised, or if the flagged `srgit.in` host is compromised) and place a payload there.
- Because the site has neither **`SRI` (`0/41`) nor `CSP` (`0/6`)**, a visitor's browser may load and run compromised third-party CSS/JS without integrity or policy protection. Possible consequences include a phishing overlay, a fake-form skimmer, or search-engine crawler poisoning. Also, a `target="_blank"` link without `noopener` can allow the newly opened tab to manipulate the original SRGIT tab through reverse tabnabbing.

#### 4. Prerequisites & 5–8. Fix Blueprint (`REM-13`, `REM-14`)

- **Strict Boundary (`AP-12-T03`):** `srgit.in`, `ar.srgit.com`, and `studioux.in` are not within the authorized scope, so no active probing was performed (`BLOCKED_SCOPE`).
- **If Not Fixed:** Search engines may encounter the `robots.txt` link to `srgit.in` and associate the brand with a lower-reputation domain. The `16` font errors may harm UX/SEO, and a compromise of an upstream vendor could put `www.srgit.com` visitors at risk.
- **Required Controls & Retest:** Replace all `srgit.in` references with `https://www.srgit.com/`; self-host the `studioux.in` CSS and `unpkg.com` libraries (or pin exact versions and add `integrity="sha384-..."` plus `crossorigin="anonymous"`); standardize Google font URLs to the `www.srgit.com` origin (target: `0` console errors); and add `rel="noopener noreferrer"` to all `target="_blank"` links.

---

### 🟠 Finding 12 (`P1` HIGH UNKNOWN RISK + `P1/P2` ADD-ONS): `V8-FND-12`, `V8-UNK-09` (`The Plus Addons` LFI Blind Spot!), `V8-UNK-07` (`CookieYes`), and `7` Custom `1.0.0` Plugins (`BLK-07`)

This section covers **four important plugin layers**. Of these, **`V8-UNK-09` is the most concerning hidden blind spot**:

#### 12A. Ultimate Addons for Elementor `1.36.41` (`V8-FND-12` — `CVE-2026-66688`)

- **Live Proof (`EVD-010`, `EVD-V19-012`):** `uael-frontend.min.js?ver=1.36.41` is active on the homepage, `/services/`, and `/contact-us/` (`<= 1.45.2` vulnerable, fixed in **`>= 1.45.2.1`**).
- **Exploitation & Fix (`REM-06`):** `CVSS 6.5 Med` Contributor+ Stored XSS — if a Contributor account is compromised, a malicious widget script could reach an administrator. Upgrade to **`>= 1.45.2.1`**.

#### 12B. **`The Plus Addons for Elementor` Free/Pro (`V8-UNK-09` — Obscured Rotating Version + `8.6 / 8.8 HIGH` LFI Blind Spot!)**

- **Finding Meaning & Live Proof (`EVD-026`, `EVD-V8-006`, `EVD-V19-012`):** The live `/services/` page loads `the-plus-addons` and `theplus_elementor_addon` CSS/JS, **but the plugin conceals its actual version and displays a rotating timestamp query string on each page refresh** (`?ver=1796066535` -> `?ver=1796301866`). When we checked its `readme.txt`, an edge-side anti-bot gate blocked access with a **`12.1 KB` “One moment, please...” JavaScript page** (`BLK-01`).
- **Why This Unknown Is Extremely Serious (`EVD-V19-017` Advisory Check):** If this plugin is on an old branch (as several other Elementor/MegaMenu plugins on the site are), it has **`7` documented CVEs**, including:
  - **`CVE-2023-47178` (`8.6 HIGH` `PR:N` — Unauthenticated Local File Inclusion!):** A flaw in versions `< 5.2.9` that may allow unauthenticated inclusion/reading of server PHP/template files.
  - **`CVE-2024-5455` (`8.8 HIGH` `PR:L` — Contributor+ Local File Inclusion!):** A flaw affecting versions `<= 5.5.6`.
  - Plus `CVE-2025-46434` (`6.5 Med` BAC `< 6.3.7`) and `3` Stored XSS CVEs (`CVE-2026-116848 <= 6.5.3`, `96829`, `5243`).
- **Required Action (`REM-06`):** Verify the exact installed version in the WordPress Admin `Plugins` list and immediately update the Free version to **`>= 6.6.0`** and Pro to its latest supported branch.

#### 12C. `CookieYes` (`cookie-law-info`, `V8-UNK-07` — `22` Active REST Routes & Hidden Version)

- **Live Proof (`EVD-016`, `EVD-026`):** `/wp-json/` registers **`22` endpoints** under `/cookiez/v1/*` (`17` write methods), while `readme.txt` returns `404`.
- **Advisory Risk (`EVD-V19-017`):** If the installed build is `< 3.5.8`, **`CVE-2026-104719` (`6.4 Med` Stored XSS)** may apply. The exact installed version must be checked in the backend dashboard; target **`>= 3.5.8`** (`REM-06`).

#### 12D. **`7` Custom / Bespoke `1.0.0` Add-On Plugins (`EVD-V19-013` & `015`: Positive Client Code vs. `BLK-07` Server PHP Blind Spot)**

- **`7` Custom Plugins Audited:** `elementor-image-accordion`, `scalinghawk-smooth-scroll` (`lenis 1.1.18`), `work-process-elementor`, `elementor-services-list`, `elementor-skin-steps`, `elementor-stacking-cards`, and `mivon-hover-list`.
- **Positive Finding:** Static code analysis (`EVD-V19-013` + `015`) found **`0` hardcoded secrets, `0` `eval()` / `document.write` calls, and `0` suspicious external URLs** in the public `1.0.0` JavaScript and CSS bundles of these plugins.
- **Remaining Gap (`BLK-07`):** The custom plugins' PHP backend files (nonces, `current_user_can()`, SQL queries, and output escaping) cannot be assessed from the public client-side bundles. An internal PHP SAST audit is recommended after the source files are provided through an authorized channel.

---

### 🟡 Finding 13 (`P2` MEDIUM-HIGH): `V8-FND-13` — Permissive REST API CORS Reflection (`Arbitrary Origin` & `Origin: null` + `ACAC: true`, `AP-10`)

- **Severity / Priority:** **`P2` Medium-High Cross-Origin Misconfiguration (`Proof Level: P2 Confirmed Live on Both 200 & 401`)**
- **Verified Evidence IDs:** `EVD-026`, `EVD-V8-005`, `EVD-V19-010`

#### 1. Finding Meaning & 2. Live HTTP Proof (`EVD-V19-010`)

The browser's **Same-Origin Policy (SOP)** normally prevents another website (`evil.com`) from reading data associated with a user's logged-in SRGIT session. However, on `www.srgit.com/wp-json/*`, the server reflects any unknown `Origin` — including the particularly risky **`Origin: null`** (which an attacker can create using a sandboxed `<iframe>`) — into `Access-Control-Allow-Origin` and also returns **`Access-Control-Allow-Credentials: true`**.

```http
# Test 1: Untrusted Attacker Domain Reflected With Credentials Allowed (EVD-V19-010)
OPTIONS /wp-json/ HTTP/1.1
Host: www.srgit.com
Origin: https://untrusted-audit-check.example

< HTTP/1.1 200 OK
< Access-Control-Allow-Origin: https://untrusted-audit-check.example
< Access-Control-Allow-Credentials: true
< Access-Control-Allow-Methods: OPTIONS, GET, POST, PUT, PATCH, DELETE

# Test 2: Sandboxed "Origin: null" Reflected Even on Authenticated /me Route (EVD-V8-005)
GET /wp-json/wp/v2/users/me HTTP/1.1
Host: www.srgit.com
Origin: null

< HTTP/1.1 401 Unauthorized
< Access-Control-Allow-Origin: null
< Access-Control-Allow-Credentials: true
```

#### 3. Attacker Exploitation Sequence & 4. Verification Boundary

```mermaid
sequenceDiagram
    participant MAL as "Malicious External Website (attacker.example or sandboxed iframe Origin: null)"
    participant VIC as "Logged-in SRGIT Admin Browser"
    participant API as "www.srgit.com/wp-json/*"

    VIC->>MAL: Admin accidentally opens attacker link in another tab
    MAL->>API: Browser executes credentialed fetch(..., credentials: "include") with Origin: null
    API-->>MAL: Returns ACAO: null + Access-Control-Allow-Credentials: true!
    Note over API,MAL: Strict §14 distinction: WP Core REST cookie authentication requires X-WP-Nonce (limiting blind cross-origin theft today), but a custom plugin endpoint without nonce validation, or an XSS/token leak, could turn CORS into session-data exposure.
```

- **Honest Assessment (`AP-10-T03`):** CORS reflection alone was not treated as `P4` data theft (`§14` guardrail + `R2` canary unavailable). WordPress Core REST cookie authentication requires `X-WP-Nonce`, which blocks a simple cross-site fetch against core endpoints. Nevertheless, **`Origin: null` + `ACAC: true` is a severe anti-pattern** that could directly undermine browser same-origin protections on custom/plugin endpoints that lack equivalent nonce validation.

#### 5–8. Risk, Fix (`REM-17`), Benefit & Retest

- **Required Fix (`REM-17`):** Disable wildcard/dynamic `Origin` reflection using the `wp_headers` / `rest_send_cors_headers` hooks. Allow only exact approved domains, and **strictly reject `Origin: null` when `Access-Control-Allow-Credentials: true` would otherwise be returned**. Use `SameSite=Lax/Strict` cookies where compatible with application requirements.
- **Retest Pass Rule:** Requests with `Origin: https://untrusted...` and `Origin: null` must not receive permissive `ACAO` / `ACAC: true` headers.

---

### 🟡 Finding 14 (`P2` MEDIUM): `V8-FND-14` — Complete Absence of Public HTTP Security Headers (`0 / 6` on HTML Pages & All `4` Redirect Hops, `AP-01` / `AP-11`)

- **Severity / Priority:** **`P2` Medium Defense-in-Depth Failure (`Proof Level: P2 Confirmed Live`)**
- **Verified Evidence IDs:** `EVD-010-HDR`, `EVD-V8-003`, `EVD-V8-006`, `EVD-V19-010`, `EVD-V19-016`

#### 1. Finding Meaning & 2. Exact Header Matrix Across All Surfaces

HTTP security headers tell the browser **how it should safely handle the website** (for example, enforce HTTPS, restrict scripts, or prevent framing). `EVD-V19-010` and `EVD-V19-016` confirmed that the public HTML pages on `www.srgit.com` (`/`, `/services/`, `/contact-us/`) and all four `301` redirect hops have **`0` of the `6` assessed security headers**:

| Security Header | `/wp-login.php` | `/wp-json/*` | Public HTML (`/`, `/services/`) | All `4` `301` Redirect Hops (`EVD-V19-016`) | Risk When Missing |
|---|---|---|---|---|---|
| **`Strict-Transport-Security` (HSTS)** | Missing | Missing | **Missing (`0`)** | **`hsts: null` at ALL 4 hops!** | First-hop SSL stripping / HTTP downgrade attacks on public Wi-Fi |
| **`Content-Security-Policy` (CSP)** | `frame-ancestors 'self'` only | Missing | **Missing (`0`)** | Missing | **No XSS mitigation layer:** an injected script has no CSP policy to restrict execution |
| **`X-Frame-Options` (XFO)** | `SAMEORIGIN` | Missing | **Missing (`0`)** | Missing | A malicious page may embed SRGIT forms in an invisible `<iframe>` (**clickjacking**) |
| **`X-Content-Type-Options` (XCTO)** | Missing | `nosniff` | **Missing (`0`)** | Missing | MIME-sniffing and file-type confusion |
| **`Referrer-Policy`** | `strict-origin-when-cross-origin` | Missing | **Missing (`0`)** | Missing | Full internal URLs/query parameters may be disclosed to external linked sites |
| **`Permissions-Policy`** | Missing | Missing | **Missing (`0`)** | Missing | Browser geolocation/camera/microphone/payment APIs lack an explicit site-level policy |

#### 3–8. Exploitation Chain, Impact If Not Fixed, Fix (`REM-18`) & Retest

- **Amplification Effect:** Missing CSP and XFO do not independently compromise a site, but they can make other XSS vulnerabilities (`Max Mega Menu`, `Elementor`, and `Yoast`) more damaging because the browser has fewer policy controls to limit injected scripts and framing.
- **Required Control:** Configure HSTS (`max-age=31536000; includeSubDomains`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy` at the Apache `.htaccess` or server-vhost layer. Deploy **Content-Security-Policy** in stages (`Report-Only` first, followed by enforcement after testing).

---

### 🟡 Finding 15 (`P2/P3` MIXED): `V8-FND-15` — Operational & Reconnaissance Leaks (`/readme.html`, `?s=library`, `/wp-cron.php`), Missing `CAA` / `DNSSEC` / `security.txt`, Shared `9`-SAN Certificate & Positive TLS Posture

This final umbrella finding captures both the verified **server-hygiene exposures** and the **positive defenses** observed in evidence `EVD-V19-001` through `016`:

![Live /readme.html Exposed Screenshot Proving Fingerprinting & Missing Header Surface](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/proof_08_readme_html_exposed.png)

#### 1. Verified Hygiene & Reconnaissance Exposure Points (`EVD-V19-002B`, `005`, `012`, `014`, `016`)

1. **Unauthenticated Reconnaissance & Internal Draft Hints (`200 OK` Live):**
   - Root `/readme.html` (`7,407` B — screenshot `proof_08` above), `/license.txt` (`19,903` B), `/wp-links-opml.php` (`generator="WordPress/7.1.5"`), and `4+` plugin `readme.txt` files return `200 OK` directly.
   - Public site search (`GET /?s=elementor` / `library` — `EVD-V19-012`) reveals **`4` internal draft/library-looking slugs** (`/home-page-changes/`, `/home-changes/`, `/home-2-2/`; the latter paths also appear in the sitemap) and `2` Elementor snippet matches (`16688`, `4134`).
   - `/.well-known/security.txt` and `/security.txt` return **`404 Not Found`**, leaving no published vulnerability-disclosure contact for ethical security researchers.
2. **Publicly Reachable `/wp-cron.php` (`200 OK HEAD` — Availability/CPU Risk):**
   - An external caller can directly request `https://www.srgit.com/wp-cron.php` and receive `200 OK`. Unauthenticated bots could repeatedly request it and potentially consume PHP worker CPU (`REM-20`).
3. **DNS & TLS Architectural Hygiene (`EVD-V19-002B`, `005`, `016`):**
   - `CAA` records: `0` (`ancount=0`); DNSSEC disabled (`delegationSigned: false`); IPv6 (`AAAA`) absent. A single **`9`-SAN** Let's Encrypt certificate (`notAfter: Jan 30 2027`) with `CN=webmail.srgit.com` couples the public website and cPanel control-plane hosts (`cpanel.srgit.com`, `webdisk`, `autoconfig`, `autodiscover`, `cpcalendars`, `cpcontacts`, `srgit.com`, and `www.srgit.com`).
4. **Confirmed Server Strengths (Positive Defenses Observed Live):**
   - `TLSv1.3` (`TLS_AES_256_GCM_SHA384`, ALPN `h2`) + `TLSv1.2` (`ECDHE-RSA-AES256-GCM-SHA384`) with strict AEAD are enabled. Weak `RC4/DES/CBC/static-RSA` handshakes are rejected (`EVD-V19-014`).
   - `/xmlrpc.php` (`403 Forbidden`), `/wp-content/debug.log` (`404`), `/.git/HEAD` (`404`), `/wp-config.php.bak` (`404`), and the `/wp-content/uploads/` directory listing (`404` in `EVD-V19-016`) are properly restricted.

#### 2. Required Controls (`REM-18`, `REM-19`, `REM-20`)

- Block public access to `/readme.html`, `/license.txt`, and all plugin `readme.txt` files through `.htaccess` (`403/404`); remove or make staging/change pages such as `/home-page-changes/` private; set `DISABLE_WP_CRON` to `true` in `wp-config.php` and use an operating-system cron job; configure `CAA` (`letsencrypt.org`, `digicert.com`, `sectigo.com`) and DNSSEC at OrderBox; and publish `/.well-known/security.txt`.

---

### 5.10 Technical Deep Dive: `421`-Route WP REST API Schema & High-Risk Parameter Audit (`EVD-016` + `EVD-V19-012`)

Inspection of the `/wp-json/` index ([API-SCHEMA-SECURITY-AUDIT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/06-API-AUTHORIZATION/API-SCHEMA-SECURITY-AUDIT.md)) showed that the site registers **`421` REST routes across `22` namespaces** (`1,165` `wp/v2` arguments + `170` `elementor/v1` + `121` `yoast/v1` + `36` `angie/v1`, etc.). A parameter-level audit of all **`132` high-interest sensitive routes** identified the following critical schema parameters:

| REST Namespace & Route | Methods | Sensitive Parameter(s) | Potential Abuse Vector (If Exposed / Auth Broken / Admin XSS) | Live Unauthenticated `R1` Check Today |
|---|---|---|---|---|
| `/angie/v1/super-admin/execute` | `POST` | **`code`** | Arbitrary PHP/super-admin code execution inside the WordPress runtime | Tested sibling `/status` route -> **`401 Unauthorized`** (unauthenticated boundary holds; high risk after authentication) |
| `/angie/v1/super-admin/read` & `/list` | `GET` | **`path`** | Arbitrary filesystem directory listing and reading of `wp-config.php` database credentials | **`401 Unauthorized` unauthenticated**; dangerous if an Admin XSS/session token is exposed |
| `/angie/v1/snippets/(id)/files` | `GET/PATCH/PUT` | **`files`, `filename`** | Reading or overwriting executable theme/snippet code files | **`401 Unauthorized` unauthenticated** (`EVD-V8-003`) |
| `/elementor/v1/post` | `GET` | **`is_public`, `keys_conversion_map`, `meta_query`, `tax_query`** | **`CVE-2026-11905` (`4.3`, Contributor+):** potential extraction of private/draft content and `post_password` | **`401 Unauthorized` unauthenticated**; **`R2` Contributor check `BLK-02`** |
| `/elementor/v1/notes` & `/notes/summary` | `GET/POST` | **`route_url`, `mentioned_usernames`, `is_public`** | Extraction of internal editorial comments, hidden route URLs, and username lists | **`401 Unauthorized` unauthenticated** (`R2` check pending) |
| `/wp/v2/settings` | `GET/PATCH/POST/PUT` | **`ea11y_unfiltered_files_upload`, `email`, `url`** | Unfiltered file-upload toggle (`SVG` / script risk) and site-wide changes if authenticated | **`401 Unauthorized` unauthenticated** (`EVD-026`) |
| `/wp/v2/users` & `/users/(id)` | `GET/POST/PUT` | **`roles`, `password`, `username`, `email`** | **GET `/wp/v2/users` = `200 OK` LIVE!** Discloses `id:1`, `admin`, and email (`POST` blocked with `401`) | **Unauthenticated GET exposed (`P2` Live!)**; write access blocked with `401` |
| `/oembed/1.0/proxy` & `/yoast/v1/file_size` | `GET` | **`url`** | Potential SSRF parameters if the server allows arbitrary outbound URLs | `oembed/proxy` unauthenticated `401`; `yoast/v1/get_head` **`200 OK` LIVE!** |
| `/bsf-core/v1/license/activate` | `POST` | **`license-key`, `product-id`** | License tampering / outbound vendor request (`R2` untested) | Schema registered; unauthenticated `R2` untested (`348` schema-only queue) |
| `/wp-abilities/v1/abilities/(name)/run` | `GET/POST/PUT/DELETE` | **`input`** | Dynamic capability-driven WordPress abilities execution engine | Tested `/abilities` -> **`401 Unauthorized` unauthenticated** (`EVD-V8-003`) |

> [!NOTE]
> **API Scope Honesty Rule (`73` Probed vs. `348` Pending `R2`):** At the unauthenticated boundary, **`46` probed sensitive routes return `401/403/404`** (`EVD-026` + `EVD-V8-003` + `EVD-V19-010`). The remaining **`348` routes** (mostly `POST/PATCH/DELETE` or role-gated routes) could not be fully assessed without synthetic `Subscriber` / `Contributor` / `Author` / `Editor` accounts (`BLK-02`).

---

## Chapter 6: Canonical Attack-Path Validation (`AP-01` – `AP-12`) & `25`-CVE Intelligence Ledger

A major strength of this assessment is that it did not label a path **`CONFIRMED_END_TO_END (P4)`** merely because a scanner produced a “red alert.” Each canonical path from **`AP-01` through `AP-12`** was divided into **three atomic transitions (`T01` Entry -> `T02` Control/Boundary -> `T03` Safe Proof Canary)** and assessed ([AP-01-AP-12-REGISTER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/10-ATTACK-PATH-VALIDATION/AP-01-AP-12-REGISTER.csv)).

![Canonical Attack-Path Validation Scoreboard](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/visuals/chart_03_attack_path_scoreboard.png)

### 6.1 Summary Matrix — `AP-01` Through `AP-12` Transition Status

| Path ID | Original Chain Focus | `T01` (Entry Prerequisite) | `T02` (Control Check) | `T03` (Safe Impact Canary) | Overall V19 Verdict & Proof Point |
|---|---|---|---|---|---|
| **`AP-01`** | Max Mega Menu `3.10.6` Stored XSS -> Admin Hijack | **`CONFIRMED`** (`3.10.6` + Pro `2.4.2`) | **`CONFIRMED`** (`0` CSP / `0` Security Headers) | `BLOCKED` (`BLK-03/10` Staging XSS) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-02`** | Dual SPF `PermError` + Missing DMARC -> Spoofing | **`CONFIRMED`** (`2` `v=spf1` records) | **`CONFIRMED`** (No DMARC / No CAA / `14d` expiry) | `BLOCKED` (`BLK-02` No `R2` test mailbox) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-03`** | Elementor Pro `4.2.1` File Upload RCE (`CVE-32475`) | **`CONFIRMED`** (`4.2.1` live) | **`DISPROVED`** (`0 / 54` public `<input type=file>`) | `BLOCKED` (`BLK-03/10` Staging/Safe) | **`DISPROVED_PUBLIC_SURFACE` (`P1` Latent)** |
| **`AP-04`** | Yoast SEO `26.8` Headless REST Leak (`CVE-120413`) | **`CONFIRMED`** (`v26.8` comment/JSON) | **`CONFIRMED`** (`/yoast/v1/get_head` `200 OK`) | `BLOCKED` (`BLK-02/03` Private slug canary) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-05`** | Elementor `4.2.3` + Addons Contributor Draft Leak/XSS | **`CONFIRMED`** (`4.2.3`, `4.11.117`, `1.36.41`) | **`BLOCKED_BY_CONTROL`** (`/post` returns `401` unauthenticated) | `BLOCKED` (`BLK-02` No Contributor role) | **`NOT_TESTED_R2` (`P1`)** |
| **`AP-06`** | Image Optimizer `1.7.7` Path Traversal Delete | **`CONFIRMED`** (`readme.txt` `1.7.7` `200 OK`) | **`BLOCKED_BY_CONTROL`** (`/stats` `401` / `/backups` `404`) | `BLOCKED` (`BLK-02/03/10` Admin canary) | **`PARTIALLY_CONFIRMED` (`P1`)** |
| **`AP-07`** | Yoast Premium `26.8` `.htaccess` Injection RCE | **`CONFIRMED`** (`v26.8` + schema toggle) | **`BLOCKED_BY_CONTROL`** (`/redirects/list` `401`) | `BLOCKED` (`BLK-02/03` Author role) | **`NOT_TESTED` (`P1`)** |
| **`AP-08`** | `admin` Leak (`5x`) + Weak Auth Perimeter -> Admin | **`CONFIRMED`** (`admin` on `5` public surfaces) | **`CONFIRMED`** (`0` login UI MFA/CAPTCHA; AppPass `302`) | `SKIPPED` (`BLK-10` No production brute-force) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-09`** | Angie `1.1.19` Super-Admin PHP Execute / MCP / Abilities | **`CONFIRMED`** (`angiePlugin 1.1.19` + schema) | **`BLOCKED_BY_CONTROL`** (`12` probed routes `401/403/404`) | `BLOCKED` (`BLK-02` No `R2` test roles) | **`BLOCKED_BY_CONTROL` (`P1`)** |
| **`AP-10`** | REST CORS Reflection (`Origin` + `null` + `ACAC:true`) | **`CONFIRMED`** (Arbitrary `Origin` reflected) | **`CONFIRMED`** (`Origin: null` + `ACAC:true`) | `BLOCKED` (`BLK-02` Browser-read canary) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-11`** | 3rd-Party CSS (`studioux.in`) + `unpkg` + `0/41` SRI | **`CONFIRMED`** (`@import` + `unpkg` CORB) | **`CONFIRMED`** (`0/41` SRI + `17x` noopener + `0` CSP) | `PASSIVE_ONLY` (`studioux.in` root `0/92`) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-12`** | Sibling Domain VT Malware Flags (`srgit.in` / `ar.srgit`) | **`CONFIRMED`** (`srgit.in 3/92` + `ar 1/92`) | **`CONFIRMED`** (`robots.txt` / JSON link `srgit.in`) | `BLOCKED` (`BLK-09` Siblings out of scope) | **`BLOCKED_SCOPE` (`P1`)** |

### 6.2 Individual Attack-Path Transition Walkthroughs (`AP-01` – `AP-12` Deep Cards)

- **`AP-01` (Max Mega Menu `3.10.6` XSS -> Admin Takeover):** `T01` confirmed live (`?ver=3.10.6` + Pro `2.4.2` `jquery_html=2` sinks); `T02` confirmed live (`0` CSP header means no CSP-based XSS mitigation); `T03` staging XSS payload not executed (`BLK-03/10`). **Verdict: `PARTIALLY_CONFIRMED (P2)`.** Pivot risk: an administrator viewing the affected menu could trigger session compromise (`REM-03`, `REM-18`).
- **`AP-02` (Dual SPF `PermError` + Missing DMARC -> Corporate Spoofing):** `T01` confirmed live (2 conflicting `v=spf1` records on OrderBox SOA `2026011403`); `T02` confirmed live (`_dmarc` absent, `CAA=0`, `DNSSEC=false`, `14d` expiry); `T03` spoofed test email skipped without an `R2` dedicated inbox (`BLK-02`). **Verdict: `PARTIALLY_CONFIRMED (P2)`.** (`REM-01`, `REM-08`, `REM-20`).
- **`AP-03` (Elementor Pro `4.2.1` File Upload RCE `CVE-2026-32475`):** `T01` confirmed live (`frontend.min.js?ver=4.2.1`, EPSS `40.82%`); **`T02` DISPROVED across `54 / 54` crawled public pages (`0` `<input type="file">` fields)**; `T03` blocked (`BLK-03/10`). **Verdict: `DISPROVED_PUBLIC_SURFACE / LATENT_CRITICAL (P1/P2)`.** Patch before adding any future upload form (`REM-02`).
- **`AP-04` (Yoast `26.8` Headless REST Leak `CVE-2026-120413`):** `T01` confirmed live (`Yoast SEO Premium v26.8` in HTML & JSON); `T02` confirmed live (`GET /wp-json/yoast/v1/get_head?url=https://www.srgit.com/` returns `HTTP 200 OK`); `T03` private-draft slug canary not executed (`BLK-02/03`). **Verdict: `PARTIALLY_CONFIRMED (P2)`.** (`REM-04`).
- **`AP-05` (Elementor `4.2.3` + Addons Contributor Draft Leak & XSS):** `T01` confirmed live (`4.2.3`, `4.11.117`, `1.36.41` + `/elementor/v1/post` arguments); `T02` **`BLOCKED_BY_CONTROL`** (`401` unauthenticated on `/elementor/v1/post`); `T03` synthetic Contributor test unavailable (`BLK-02`). **Verdict: `NOT_TESTED_R2 (P1)`.** (`REM-06`).
- **`AP-06` (Image Optimizer `1.7.7` Path Traversal `CVE-2026-109889`):** `T01` confirmed live (`readme.txt 200 OK`, `Stable tag: 1.7.7`); `T02` **`BLOCKED_BY_CONTROL`** (`/stats 401`, `/backups 404`); `T03` administrator traversal/deletion skipped (`BLK-02/03/10`). **Verdict: `PARTIALLY_CONFIRMED (P1)`.** (`REM-05`).
- **`AP-07` (Yoast Premium `26.8` `.htaccess` Injection RCE `CVE-2026-10821`):** `T01` confirmed live (`v26.8` + `/yoast/v1/redirects` schema); `T02` **`BLOCKED_BY_CONTROL`** (`/redirects` `401` unauthenticated); `T03` Author+ test blocked (`BLK-02/03`). **Verdict: `NOT_TESTED (P1)`.** (`REM-04`).
- **`AP-08` (`admin` Disclosure `5x` + No UI MFA/CAPTCHA -> Privileged Account):** `T01` confirmed across `5` endpoints (`wp/v2/users`, `/author/admin/`, `author-sitemap.xml`, `oEmbed`, `/feed/`); `T02` confirmed (`0` MFA/CAPTCHA UI on `wp-login.php`, `authorize-application.php 302`, `xmlrpc 403`); `T03` production brute-force intentionally skipped (`BLK-10`). **Verdict: `PARTIALLY_CONFIRMED (P2)`.** (`REM-09`, `10`, `11`, `12`).
- **`AP-09` (Angie `1.1.19` PHP Execute + MCP + WP Abilities Plane):** `T01` confirmed (`window.angiePlugin v1.1.19` + `super-admin/execute` `code` argument); `T02` **`BLOCKED_BY_CONTROL`** (all `12` probed routes strictly return `401` / `403` / `404` unauthenticated); `T03` `R2` role-capability test blocked (`BLK-02`). **Verdict: `BLOCKED_BY_CONTROL / NOT_TESTED_R2 (P1)`.** (`REM-07`, `REM-10`).
- **`AP-10` (Permissive REST CORS Reflection + `Origin: null` + `ACAC: true`):** `T01` confirmed (arbitrary origin reflected with `ACAC: true`); `T02` confirmed (`Origin: null` + `ACAC: true` on `200` and `401 /users/me`); `T03` authenticated browser-read canary blocked (`BLK-02` + `X-WP-Nonce` mitigation nuance). **Verdict: `PARTIALLY_CONFIRMED (P2)`.** (`REM-17`).
- **`AP-11` (Third-Party CSS `studioux.in` + `unpkg` + `0/41` SRI + `0` CSP):** `T01` confirmed (`@import studioux.in`, bare `unpkg.com` CORB, `8` font CORS failures); `T02` confirmed (`0/41` SRI, `17/17` missing `noopener`, `0/6` headers); `T03` passive VT for `studioux.in` root `0/92` clean, active vendor probing out of scope (`BLK-09`). **Verdict: `PARTIALLY_CONFIRMED (P2)`.** (`REM-14`, `REM-18`).
- **`AP-12` (Sibling Domain Malware Flags `srgit.in` `3/92`, `ar.srgit.com` `1/92`):** `T01` live VirusTotal flags confirmed (`EVD-V19-003`); `T02` live `robots.txt` + JSON links to `srgit.in` confirmed (`proof_03`, `proof_04`); `T03` lateral active testing of sibling domains blocked (`BLK-09`, out of scope). **Verdict: `BLOCKED_SCOPE (P1)`.** (`REM-13`).

---

### 6.3 Full `25`-CVE Verified Intelligence Table (`EVD-V19-017` — Zero Placeholders)

<details>
<summary><strong>Click to Expand: Authoritative 25-CVE Ledger (`EVD-V12-001` CNA Data + `EVD-V19-004/017` Live Tavily Cross-Checks)</strong></summary>

| CVE ID | Plugin Slug | CNA Date / Source | Affected / Fixed | CNA Score & Vector | EPSS Score | SRGIT Verified Status |
|---|---|---|---|---|---|---|
| `CVE-2026-32475` | `elementor-pro` | `2026-08-19` (`Patchstack`) | `<=4.2.1` -> `4.2.2` | **`9.0 CRITICAL`** (`PR:N` CWE-434) | `40.82%` (`98.7%`) | `LATENT_VERSION_MATCHED_0_OF_54_UPLOAD_FORMS` |
| `CVE-2026-134992` | `megamenu` | `2026-11-27` (`Patchstack`) | `<=3.10.10` -> `3.10.11` | **`7.1 HIGH`** (`PR:N` CWE-79) | `0.26%` | `VERSION_MATCHED_UNAUTH_XSS_R3_BLOCKED` |
| `CVE-2026-120413` | `wordpress-seo` | `2026-11-22` (`WPScan`) | `<28.9` -> `28.9` | `3.7 LOW` (`PR:N` CWE-200) | `0.82%` | `VERSION_AND_ROUTE_MATCHED (/yoast/v1/get_head)` |
| `CVE-2026-10821` | `wordpress-seo-premium` | `2026-09-02` (`WPScan`) | `<27.6.1` -> `27.6.1` | `6.6 MED` (`PR:H` `.htaccess` CWE-74) | `0.51%` | `VERSION_AND_SCHEMA_MATCHED_R2_BLOCKED` |
| `CVE-2026-1293` | `wordpress-seo` | `2026-02-06` (`Wordfence`) | `<=26.8` -> `26.9` | `6.4 MED` (`PR:L` CWE-79) | `0.22%` | `VERSION_MATCHED_R2_BLOCKED` |
| `CVE-2026-3427` | `wordpress-seo` | `2026-03-22` (`Wordfence`) | `<=27.1.1` -> `27.2` | `6.4 MED` (`PR:L` CWE-79) | `0.22%` | `VERSION_MATCHED_R2_BLOCKED` |
| `CVE-2026-11905` | `elementor` | `2026-10-15` (`Wordfence`) | `<=4.2.3` -> `4.2.4` | `4.3 MED` (`PR:L` CWE-862) | `0.28%` | `VERSION_AND_ARGS_MATCHED_R2_BLOCKED` |
| **`CVE-2026-109883`** | `elementor` | `2026-11-06` (`Patchstack`) | `<=4.3.5` -> `4.3.6` | **`7.1 HIGH` (`PR:N` CWE-79)** | `0.22%` | `RECONCILED CNA PR:N HIGH XSS (vs prior 6.4)` |
| `CVE-2026-104718` | `elementor` | `2026-11-11` (`WPScan`) | `<4.3.6` -> `4.3.6` | `6.8 MED` (`PR:H` CWE-79) | `0.43%` | `VERSION_MATCHED_R2_BLOCKED` |
| `CVE-2026-120850` | `elementor` | `2026-11-07` (`Patchstack`) | `<=4.3.5` -> `4.3.6` | `6.5 MED` (`PR:L` CWE-79) | `0.20%` | `VERSION_MATCHED_R2_BLOCKED` |
| **`CVE-2026-62062`** | `elementor` | `2026-09-25` (`Patchstack`) | `<=4.3.1` vs `4.3.0-4.3.1` -> `4.3.2` | **`8.8 HIGH`** (`PR:N` CWE-352 CSRF) | `0.19%` | `DISPUTED_RANGE_CNA_VS_BLOG_PATCH_TO_4.3.6` |
| **`CVE-2026-131766`** | `premium-addons` | `2026-11-20` (`Patchstack`) | `<=4.11.119` -> `4.11.120` | **`5.3 MED` (`PR:N` CWE-862)** | `0.41%` | `RECONCILED PR:N BAC_R3_BLOCKED` |
| `CVE-2026-131743` | `premium-addons` | `2026-11-20` (`Patchstack`) | `<=4.11.119` -> `4.11.120` | `6.5 MED` (`PR:L` CWE-79) | `0.32%` | `VERSION_MATCHED_R2_BLOCKED` |
| `CVE-2026-129012` | `premium-addons` | `2026-11-17` (`Patchstack`) | `<=4.11.118` -> `4.11.119` | `6.5 MED` (`PR:L` CWE-79) | `0.18%` | `VERSION_MATCHED_R2_BLOCKED` |
| `CVE-2026-109889` | `image-optimization` | `2026-11-22` (`Patchstack`) | `<=1.7.7` -> `1.7.8` | `6.8 MED` (`PR:H` CWE-22 Delete) | `0.76%` | `VERSION_MATCHED_R2_BLOCKED` |
| `CVE-2026-66688` | `ultimate-elementor` | `2026-08-06` (`Patchstack`) | `<=1.45.2` -> `1.45.2.1` | `6.5 MED` (`PR:L` CWE-79) | `0.14%` | `VERSION_MATCHED_R2_BLOCKED` |
| `CVE-2026-120406` | `contact-form-7` | `2026-11-18` (`WPScan`) | `<6.2.5` -> `6.2.5` | `3.7 LOW` (`PR:N` CWE-200) | `0.24%` | `VERSION_MATCHED_CONDITIONAL (Mail-Tags)` |
| `CVE-2026-116848` | `the-plus-addons` | `2026-10-29` (`Patchstack`) | `<=6.5.3` -> `6.6.0` | `6.5 MED` (`PR:L` CWE-79) | `0.17%` | `VERSION_OBSCURED (?ver= epoch + BLK-01)` |
| `CVE-2026-96829` | `the-plus-addons` | `2026-09-30` (`Patchstack`) | `<=6.5.1` -> `6.5.2` | `6.5 MED` (`PR:L` CWE-79) | `0.17%` | `VERSION_OBSCURED (V8-UNK-09 / BLK-01)` |
| `CVE-2026-5243` | `the-plus-addons` | `2026-05-14` (`Wordfence`) | `<=6.4.11` -> `6.4.12` | `6.4 MED` (`PR:L` CWE-79) | `0.21%` | `VERSION_OBSCURED (V8-UNK-09 / BLK-01)` |
| `CVE-2025-46434` | `theplus_elementor_addon` | `2026-01-07` (`Patchstack`) | `<6.3.7` -> `6.3.7` | `6.5 MED` (`PR:L` CWE-862) | `0.21%` | `VERSION_OBSCURED (V8-UNK-09 / BLK-01)` |
| `CVE-2024-5341` | `theplus_elementor_addon` | `2024-05-30` (`Wordfence`) | `<=5.5.4` -> `5.5.5` | `6.4 MED` (`PR:L` CWE-79) | `0.27%` | `VERSION_OBSCURED (V8-UNK-09 / BLK-01)` |
| **`CVE-2024-5455`** | `theplus_elementor_addon` | `2024-06-21` (`Wordfence`) | `<=5.5.6` -> `5.5.7` | **`8.8 HIGH` (`PR:L` CWE-98 LFI)** | `0.62%` | `VERSION_OBSCURED (V8-UNK-09 / BLK-01)` |
| **`CVE-2023-47178`** | `theplus_elementor_addon` | `2024-05-17` (`Patchstack`) | `<=5.2.8` -> `5.2.9` | **`8.6 HIGH` (`PR:N` CWE-22 Unauth LFI)** | `0.69%` | `VERSION_OBSCURED (V8-UNK-09 / BLK-01)` |
| `CVE-2026-104719` | `cookie-law-info` | `2026-11-04` (`WPScan`) | `<3.5.8` -> `3.5.8` | `6.4 MED` (CWE-79) | `0.30%` | `VERSION_UNKNOWN_404_README (V8-UNK-07)` |

</details>

---

## Chapter 7: Historical Incident Reconstruction (`BH-01..04`), Authentication/Availability Resilience & Detection Telemetry (`DET-01..05`)

### 7.1 Previous Cyber Compromise & Outage — What Is Known and What Remains Unknown?

The client previously reported a data-theft incident and website outage. Our forensic reconstruction ([INCIDENT-RECONSTRUCTION.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/11-DETECTION-IR/INCIDENT-RECONSTRUCTION.md) & [HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md)) strictly distinguishes **observed artifacts from evidence gaps**, rather than treating speculation as fact:

```mermaid
flowchart LR
    T1["2025-04-14: megamenu-pro 2.4.2 Installed (Unpatched 19+ Months)"] --> T2["2026-05-07: VT Flag on ar.srgit.com (1/92) & 45.81.23.22/33 Hosting Era"]
    T2 --> T3["2026-11-18: WordPress 7.1.5 Core Patched (20 Security Fixes) + www.srgit.com Rebuilt on 91.232.125.62"]
    T3 --> T4["2026-11-26: VT Flag on Sibling srgit.in (3 Malicious / 2 Suspicious)"]
    T4 --> T5["2026-12-05 Live Audit: Core Clean (0/92 VT), Plugins (4.2.1/3.10.6/26.8), Dual SPF & Angie Remain Unpatched!"]
```

- **Competing Root-Cause Hypotheses (`BH-01..BH-04` — All `LOW_UNVERIFIED` Until Hosting Logs Are Provided, `BLK-04`):**
  1. **`BH-01` (Vulnerable Plugin Weakness):** The strongest technical suspect is a vulnerable plugin (`Elementor Pro 4.2.1` and forms before the rebuild, `Yoast 26.8`, `Max Mega Menu 3.10.6`, or `The Plus Addons`), because Core was patched while plugins remained outdated — *unverified without PHP error logs and file modification timestamps*.
  2. **`BH-02` (Staff Credential / Email Compromise):** Dual SPF `PermError`, missing DMARC, exposed `admin` username (`5x`), and no visible login MFA — *unverified without Google Workspace and WordPress authentication logs*.
  3. **`BH-03` (Hosting / cPanel / Shared Control Plane):** Shared `9`-SAN certificate and legacy flagged IPs `45.81.23.22/33` and `69.167.168.8` — *unverified without cPanel/SSH audit trails*.
  4. **`BH-04` (Sibling Domain / Supplier Cross-Contamination):** `srgit.in` (`3/92` flagged on `2026-11-26`) and the `studioux.in` CSS dependency — *unverified without DNS and billing ownership evidence*.

### 7.2 Authentication, Availability & Detection Telemetry Posture (`DET-01` – `DET-05`)

| Control / Telemetry Layer | Live Observed Behaviour (`2026-12-03` – `2026-12-05`) | Honest Remaining Gap (`BLK-02..04` / `BLK-10`) |
|---|---|---|
| **`/xmlrpc.php` Abuse Block** | **`HTTP 403 Forbidden`** confirmed (`EVD-V19-010`) — the XML-RPC brute-force vector is blocked | This legacy attack vector is closed cleanly |
| **`/wp-login.php` Brute-Force / MFA** | No visible CAPTCHA / Turnstile / pre-authentication MFA field (`proof_02`); `Application Passwords` active (`302`) | Actual lockout threshold and server-side MFA status **NOT TESTED** (no staging `BLK-03`; production brute-force skipped `BLK-10`) |
| **Edge JavaScript Anti-Bot Interstitial** | Sequential sensitive-path scans trigger a **`12.1 KB` “One moment, please...”** challenge page (`EVD-V8-006`) | Triggers selectively on static sensitive URLs; normal Chrome / slowly paced JSON checks (`1.2s`) pass without triggering it |
| **Availability & Load Resilience** | Live homepage responds quickly over `TLSv1.3` HTTP/2, **but `/wp-cron.php` (`200 OK` HEAD) is publicly reachable** | Synthetic load/stress tests were strictly prohibited on live production (`R4` isolated environment unavailable, `BLK-03`) |
| **Detection & SIEM Visibility (`DET-01..05`)** | `54` Chrome REST requests (`V8`) + `17` HTTP checks (`V19`) produced **no visible block/SOC alert response**; no DMARC `rua=` reporting inbox exists | Apache/WAF/WP/Workspace/CrowdStrike logs were not supplied by the owner (`BLK-04`) |

---

## Chapter 8: Master Strategic Impact Matrix & Non-Invasive Roadmap (`Impact of Fixing vs. Not Fixing`)

> [!TIP]
> **Important:** The plan below is a decision-support roadmap only. No changes have been made to the website. When you are ready to deploy, the exact copy/paste DNS, `.htaccess`, and WordPress code needed for all `22` items has already been prepared in [HARDENING-IMPLEMENTATION-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md) & [REMEDIATION-FIX-PROOF-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md).

### 8.1 Side-by-Side Comparison: “If Not Fixed” vs. “If Fixed”

| Priority Tier & Remediations | If Not Fixed (Unmitigated Business & Attacker Risk) | If Fixed (Expected Defense & Operational Benefit) | Verified Retest Criterion (To Be Checked Later) |
|---|---|---|---|
| **`P0` Immediate (`REM-08`)**<br>Renew `srgit.com` (less than `14` days remaining!) + Lock + MFA | **Complete website and email shutdown after `2026-12-19`**; domain drop-catchers could acquire the domain and hijack catch-all mail | Business continuity through the renewed term (`2027–2029+`), reduced hijacking exposure, and a clean registrar audit | Verisign RDAP `expiration` >= `2027-12-19` and transfer lock confirmed |
| **`P0` Immediate (`REM-01`)**<br>Fix Dual SPF `PermError` + Publish `_dmarc` | **BEC phishing / invoice fraud** against `@srgit.com` without the company's knowledge; legitimate email may be routed to spam by Google/Outlook | Strong email authentication (`PASS` SPF + DKIM + DMARC); `rua=` reports provide visibility into forged senders | OrderBox returns exactly **`1` merged `v=spf1`** record + active `v=DMARC1` TXT |
| **`P0` Immediate (`REM-02, 03, 04`)**<br>Backup + Patch `Elementor Pro`, `Max Mega Menu`, `Yoast` | Automated botnets may exploit `CVE-2026-32475` RCE if an upload widget is added; Stored XSS may enable Admin takeover and `.htaccess` RCE risk | Closes `CVE-2026-32475` (`9.0`), `134992` (`7.1`), `120413`, and `10821` exposure paths through supported updates | Live DOM/`readme` versions `>=4.2.2`, `>=3.10.11`, `>=28.9` / `27.6.1` |
| **`P1` Short-Term (`REM-05, 06, 07, 09, 10, 11, 12`)**<br>Patch remaining add-ons + Check Plus Addons/CookieYes + MFA + Disable Angie/AppPass + Retire `admin` + CF7 Turnstile | `CVE-2026-109883` (`7.1 PR:N`), `131766` (`PR:N`), `109889` (`wp-config` deletion), unknown `Plus Addons` LFI exposure, password spraying against `admin` followed by possible `Angie` `super-admin/execute` compromise, and CF7 lead spam | Significant reduction in attack surface; MFA + removed Angie + disabled App Passwords reduce the impact of a leaked password; spam flooding is mitigated | `Elementor>=4.3.6`, `ImgOpt>=1.7.8`, `Premium>=4.11.120`, `UAE>=1.45.2.1`, `CF7>=6.2.5`; stop all `5` `admin` disclosure vectors and verify Turnstile |
| **`P1/P2` Infrastructure & Browser (`REM-13..22`)**<br>Clean `srgit.in` links + Self-host `studioux`/`unpkg` + Fix CORS & `0/6` Security Headers + `CAA`/`DNSSEC`/OS Cron/Git Backups | Visitor-browser compromise through upstream dependencies; XSS amplification due to missing CSP; untrusted `Origin: null` CORS; public `/wp-cron.php` CPU exhaustion; and insufficient recovery visibility | `0` font CORS console errors, browser SRI + CSP protection, clean ecosystem links, OS-level cron, verified immutable backups, and SIEM alerting | `curl` shows HSTS + 5 headers on all hops; `OPTIONS` does not return credentials for untrusted origins; Playwright console shows `0` font errors; `CAA` and DS records are live |

### 8.2 Active Blocker Registry (`Why Some Tests Stopped — BLK-01` through `BLK-10`)

1. **`BLK-01`:** The edge JavaScript anti-bot interstitial (“One moment, please...”) blocks sensitive static paths externally (for example, the `theplus` readme).
2. **`BLK-02 / BLK-03`:** An isolated **WordPress staging clone** and synthetic `Subscriber` / `Contributor` / `Editor` / `Admin` test accounts were unavailable. Therefore, the `348` API routes, XSS canaries, upload-bypass checks, and login lockout tests were not run.
3. **`BLK-04 / BLK-07`:** Historical server/WAF/WordPress/cPanel logs and the PHP source files for `7` bespoke `1.0.0` plugins were unavailable.
4. **`BLK-05 / BLK-08 / BLK-09 / BLK-10`:** Connected Cloudflare (`0` SRGIT zones), GitHub (`0` web repositories), and Postman (SSE error) could not manage production assets; `srgit.in` / `ar.srgit.com` / `cpanel` are out of scope; and brute-force/exploit testing was skipped under the safe-testing policy.

---

### Final Closing Word (Next Steps — When You Are Ready)

- **Zero-Change Guarantee Confirmed:** Up to the generation of this report, not a single line of code or setting has been changed on `srgit.com` / `www.srgit.com`.
- **Step 1 (First Priority — Urgent Non-Code Action):** Before **`2026-12-19`**, check the `srgit.com` renewal, payment card, and registrar MFA in the registrar portal. This is the most urgent operational action.
- **Step 2 (When You Decide to Deploy the Fixes):** Implement the exact DNS, `.htaccess`, and WordPress snippets from [HARDENING-IMPLEMENTATION-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md), then request a **retest**. Each check can then be repeated and `PROOF-FIX-0001..0022` marked `VERIFIED` when the corresponding evidence passes.
- **Step 3 (If Deep Staging `R2/R3/R4` Testing Is Required):** Provide an isolated staging copy and synthetic role accounts (or the incident server logs and plugin source ZIP). The remaining `348` REST routes, MFA/lockout behavior, and historical forensics can then be assessed further.

---

*Prepared with strict anti-hallucination verification (`run_v19_qa.py` -> `9/9 PASS`) | Supporting Master Ledger:* [EVIDENCE-LEDGER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv) · [FINDINGS-REGISTER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/FINDINGS-REGISTER.csv) · [ADVISORY-APPLICABILITY-MATRIX.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/04-VULNERABILITY-INTELLIGENCE/ADVISORY-APPLICABILITY-MATRIX.csv)
