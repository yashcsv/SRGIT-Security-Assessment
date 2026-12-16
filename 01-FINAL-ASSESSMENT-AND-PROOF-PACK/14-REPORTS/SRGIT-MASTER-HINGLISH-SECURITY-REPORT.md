# SRGIT Security Assessment — World-Class Master Findings, Adversarial Exploitation Mechanics & Defense Report (Hinglish Edition)

> [!IMPORTANT]
> **Non-Mutation Guarantee & Report Purpose (`2026-12-05 IST`):** Is report ke dauran aur abhi tak kisi bhi live production website file, database, DNS record, ya hosting setting mein **koi bhi fix ya badlaav nahi kiya gaya hai**. Yeh poora master document aapke pure engagement (**V1 -> V2 -> V8 -> V11 -> V12 -> V19**) ki complete engineering pipeline, istemaal kiye gaye saare tools, aur **har ek verified finding (`V8-FND-01` se `V8-FND-15` + `V8-UNK-07/09` + `AP-01` se `AP-12`)** ko **100% Roman-script Hinglish** mein world-class technical depth ke saath explain karta hai — real visuals, high-DPI data charts, interactive Mermaid diagrams, aur live Chromium screenshots ke saath.

---

## Document Metadata & Verification Badge Board

| Engagement Parameter | Verified Value (`SRGIT-V19`) |
|---|---|
| **Client / Primary Scope** | **SRGIT** — `https://srgit.com/` (`AST-001`), `srgit.com` DNS Zone (`AST-002`), `https://www.srgit.com/` (`AST-003`) |
| **Report Language & Format** | **Roman-Script Hinglish** (`UTF-8` Markdown + GFM Visual Effects + Mermaid Diagrams + `13` PNG Visuals: `5` Charts + `8` Live Screenshots) |
| **Authorization Governance** | Signed V12 RoE (`ENG-SRGIT-2026-01`, `R1` Unauthenticated Low-Impact External) + Safe Pentest Directive (Exploit/Brute-Force/Anti-Bot Bypass **Strictly Skipped**) |
| **Assessment Window Covered** | `2026-12-02` se `2026-12-05 IST` (Original Historical Evidence + Live `R1` / Passive Verification Refresh) |
| **Total Reconciled Knowledge Base** | **`175`** Immutable Source Files · **`75`** SHA-256 Verified Evidence Artifacts (`EVD-*`) · **`421`** REST API Routes (`73` Directly Probed) · **`25`** Authoritative CVEs (`0` Placeholders) · **`20`** Executed Tool Runs |
| **Independent QA Gate Verdict** | **`9 / 9` Automated Consistency & Hash Checks `PASSED`** ([REPORT-QA-RESULTS.md](../15-QA/REPORT-QA-RESULTS.md) · `0 / 12` False `P4` Over-Claims) |

> [!CAUTION]
> **Sabse Bada Urgent Alert (`14` Din Baaki — Non-Technical Total Outage Khatra):**
> Live Verisign RDAP check (`EVD-V19-001`) ne prove kiya hai ki **`srgit.com` domain `2026-12-19T13:31:56Z` ko expire ho raha hai** — yaani aaj (`2026-12-05`) se sirf **14 calendar days** baaki hain! Agar renewal & billing verify nahi hui, toh kisi bhi hacker attack ke bina hi **poori website aur saari `@srgit.com` company emails ek saath band** ho sakti hain.

---

## Executive Summary — Ek Nazar Mein Poori Kahani

Agar hum poori technical investigation ko simple aur seedhi Hinglish bhasha mein samjhein, toh aaj **`https://www.srgit.com/`** par **do alag sachaiyan (two contrasting realities)** ek saath dikhti hain:

1. **Good News (Server Reputation, Core Patch & Basic Guards):**
   - Aaj production website `https://www.srgit.com/` (`91.232.125.62` — Hosting-Heroes, UK) aur `studioux.in` root domain **VirusTotal ke `92` security engines mein `0 / 92` Clean** hain (`EVD-V19-003`). Iska matlab abhi production domain par koi live public malware flag nahi hai.
   - WordPress Core ko `2026-11-18` wale latest **`WordPress 7.1.5`** build par update kiya gaya hai (`20` security fixes + `2` hardening fixes), **`TLSv1.3` / `TLSv1.2` AEAD** encryption strong hai (`RC4`/`3DES`/`CBC`/`static-RSA` strict rejected hain — `EVD-V19-014`), `/xmlrpc.php` par **`HTTP 403 Forbidden`** block laga hai, `/wp-content/uploads/` par **`HTTP 404`** aata hai (`EVD-V19-016`), aur **`46` sensitive REST API endpoints** (jaise `/angie/v1/super-admin/execute`, `/mcp/*`, `/wp/v2/settings`, `/wp-abilities/v1/*`) unauthenticated user ko **`401 Unauthorized` / `403` / `404`** par rok dete hain.
   - Aur `Elementor Pro 4.2.1` mein jo **CVSS `9.0 CRITICAL` (`CVE-2026-32475`)** bug hai, uske liye poore **`54 / 54` crawled public pages** par check karne par **`0` File Upload fields (`<input type="file">`)** mile (`AP-03-T02 DISPROVED` on current public pages)!

2. **Dangerous Reality (Jo Doors Abhi Bhi Khule Hain — `4 P0` + `7 P1` + `3 P2`):**
   - **WordPress Core update hua, par Plugins puraane hi chhoot gaye:** `Elementor Pro 4.2.1` (Critical `9.0` upload RCE risk), `Max Mega Menu 3.10.6` (`CVE-2026-134992`, High `7.1` XSS) + **`megamenu-pro 2.4.2` (`19+` mahine purana build jisme `jquery_html=2` DOM sinks hain)**, `Yoast SEO Premium 26.8` (`CVE-2026-120413` + `10821` `.htaccess` RCE), `Elementor Core 4.2.3` (`CVE-2026-109883` `7.1` Unauth XSS + `11905` draft leak), `Image Optimizer 1.7.7`, `Premium Addons 4.11.117`, `Ultimate Addons 1.36.41`, aur `Contact Form 7 6.1.7` abhi bhi **known vulnerable version ranges** mein live run kar rahe hain.
   - **Email Spoofing (`SPF PermError` + Absent `DMARC`):** Authoritative OrderBox DNS (`SOA 2026011403`) aaj bhi ek saath **do conflicting `v=spf1` records** bhejta hai (`titan ~all` aur `_spf.google.com -all`), jisse RFC 7208 ke hisaab se **`PermError`** hota hai, aur `_dmarc` record gayab hai — yaani `@srgit.com` email spoofing ke liye darwaza khula hai.
   - **Identity & Control Plane Exposure:** `admin` (`id=1`) username **5 public jagahon** se khul ke leak hota hai (`wp/v2/users`, `/author/admin/`, `author-sitemap.xml`, `oEmbed`, `/feed/`), `/wp-login.php` par koi visible CAPTCHA ya MFA gate nahi dikhta, `Application Passwords` active hai (`302`), aur **`Angie 1.1.19` AI plugin** mein `/angie/v1/super-admin/execute` (`code` parameter!) registered hai — yaani agar kabhi ek admin session XSS, phishing ya password reuse se compromise hua, toh attacker ko **ready-made server control plane** mil sakta hai.
   - **Browser Supply-Chain & Headers:** Public HTML pages par **0 of 6 security headers** (`HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) maujood hain, **0 of 41 scripts** par `SRI` hash hai, REST API **kisi bhi unknown `Origin` aur `Origin: null` ko `Access-Control-Allow-Credentials: true` ke saath reflect** karta hai, `robots.txt` aur `admin` JSON aaj bhi **VirusTotal flagged domain `srgit.in` (`3 malicious / 2 suspicious`)** ka link dikhate hain, aur **`16` live Chrome console errors** (`8` local `.woff2` font CORS failures) aaj bhi website load par fire hote hain!

![Finding Risk & Proof Level Matrix](visuals/chart_01_risk_and_proof_matrix.png)

> [!NOTE]
> **Critical Honesty Distinction (`P1` / `P2` vs. `P4`):** Hamari poori assessment mein **`0 / 12` Attack Paths ko `CONFIRMED_END_TO_END (P4)` mark kiya gaya hai**, kyunki humne signed `R1` rules aur aapke safe-testing niyam ke mutabik **koi exploit payload execute nahi kiya, koi brute-force nahi chalaya, aur staging/test user roles abhi uplabdh nahi the**. Is report mein har jagah **"kya live prove hua (`P1/P2`)"** aur **"agar attacker ko aage ka step mil jaaye toh kya impact hoga (Inferred Impact)"** bilkul alag aur crystal-clear rakha gaya hai.

---

## Chapter 1: Starting Se End Tak Poori Kahani — Assessment Evolution & Reconciliation (`V1` -> `V19`)

Bahut zaroori hai ki aapki team yeh samjhe ki **V1 se V19 tak kaam aage kaise badha**, puraane reports aur naye live checks ke beech kya discrepancies mili, aur unhe kaise **zero data loss** ke saath solve kiya gaya.

### 1.1 Multi-Generation Assessment Pipeline (`V1` -> `V19`)

```mermaid
flowchart LR
    V1["V1 & V2 Foundation (110 Source Files / 49 EVDs): Baseline Recon, DNS, REST wp-json Schema & Sitemap 54-URL Audit"] --> V8["V8 Adversarial Deep Dive (38 Sources / 6 EVDs): Live Chrome 158 DOM/Headers, 54 REST Probes, CORS Origin Reflection & JS Anti-Bot Gate"]
    V8 --> V11["V11 Incident Reconstruction (16 Sources): Previous Breach Hypotheses BH-01..BH-04 & Historical Forensics Framing"]
    V11 --> V12["V12 Complete Master Baseline (6 Sources / 2 EVDs): Signed RoE ENG-SRGIT-2026-01, AP-01..AP-12 Canonical Paths & 25-CVE EPSS/KEV JSON"]
    V12 --> V19["V19 Live Re-Verification & Proof Engineering (18 Fresh JSONs + 4 Playwright Screens): RDAP 14d Alert, OrderBox MX/DNS, TLS Cipher Matrix, Custom JS/CSS SAST, 25-CVE CNA Reconciliation"]
    V19 --> QA["Independent Automated QA Gate (run_v19_qa.py): 78 Deliverables, 75 SHA-256 Hashes, 175 Sources -> 9/9 PASS (0 False P4)"]
```

### 1.2 Workspace Reconciliation — Kaunsi Purani Galatiyan V19 Mein Pakdi aur Theek Ki Gayin?

Pichhli reports mein kuch numbers aur claims aapas mein match nahi ho rahe the ([SOURCE-DISCREPANCIES.md](../02-EVIDENCE-RECONCILIATION/SOURCE-DISCREPANCIES.md) & [COUNT-RECONCILIATION.md](../02-EVIDENCE-RECONCILIATION/COUNT-RECONCILIATION.md)):

| Metric / Claim Area | Purana Claim (`V8`/`V11`/`V12`) | Exact Verified Sachai (`V19` Disk & API Audit) | Kyun Difference Tha & Kaise Resolve Kiya |
|---|---|---|---|
| **`SRGIT-RED-TEAM-ASSESSMENT` File Count** | `114` files claimed in `V11`/`V12` logs | Exactly **`110` files** SHA-256 hashed in `SOURCE-MANIFEST.csv` | `63` files in `06-RED-TEAM-EXECUTION` + `18` in `11-V2` + `29` across baaki folders = `110`. |
| **Attack-Path Numbering** | `6` paths (`V11`), `8` paths (`V12 Summary`), `12` paths (`V12 Complete`) | Canonical **`12` Paths (`AP-01`–`AP-12`)** broken into **`36` Transition Cards** | `V12 Complete` §14.2 ke canonical IDs preserve kiye aur `ID-CROSSWALK.csv` se saare purane IDs map kiye. |
| **`1.md` Scope Override vs. Signed RoE** | Local workspace `1.md` mein user-inserted *"no limits / run brute-force / bypass anti-bot"* lines thin | Signed V12 RoE (`AST-001..003` `R1` only) + Clean Canonical Prompt (`SRC-175`) + User Directive (*"skip exploit/brute-force"*) enforced | `DEC-001` rule ke tahat safe boundary enforce ki gayi; dono files untouched hash karke preserve ki gayin (`175` total sources). |
| **REST Route Counts (`421` Total)** | Kahin `46`, kahin `8`, kahin `54/55` likha tha | **`421` routes (`22` namespaces)**: **`73` directly probed** (`EVD-026` + `EVD-V8-003` + `EVD-V8-005`) vs. **`348` schema-only** | `EVD-V8-003` (`54` Chrome requests) + `EVD-026` (`20` curl probes) ka union exact **`73` unique tested routes** deta hai. |
| **Plugin Readme Exposure (`4` vs. `9`)** | Do alag counts dikhte the | `EVD-026` ne `4` (`megamenu-pro`, `marquee`, `pojo`, `image-opt`) confirm kiye; `EVD-023` ne gate se pehle `9` dekhe | Dono exact evidence references ke saath preserve kiye gaye; `/wp-content/uploads/` `200` (V8) vs `404` (`EVD-V19-016`) bhi record hua. |
| **CVE Severity & Contextual List (`EVD-V19-017`)** | `CVE-2026-109883` (`6.4`), `131766` (`6.5`), aur `8` CVEs `"Check V12"` placeholders | CNA Verification proves: **`CVE-2026-109883` = `7.1 HIGH PR:N` Unauth XSS**, **`131766` = `5.3 Med PR:N`**, **`62062` disputed range**, aur **`8` CVEs = `The Plus Addons` (`7` CVEs incl. LFI) + `CookieYes`** | `EVD-V12-001` ke full CNA JSONs + live Tavily queries se saare **`25 / 25` CVEs** resolve hue — **`0` placeholders baaki**. |
| **HexStrike `/health` Telemetry** | `"88 / 127"` available vs `"124"` keys | `total_tools_count: 127`, `total_tools_available: 88`, `tools_status` keys = **`124`**, `category_stats` sum = `89/127` | Exact JSON variance `CLI-WRAPPER-REGISTER.csv` mein as-is record kiya gaya. |

---

## Chapter 2: Complete Assessment Pipeline & Toolchain Execution (`Kaise Kaam Kiya & Kya Tools Use Kiye`)

Is assessment mein kisi single automated scanner par bharosa karne ke bajaye ek **8-Track Parallel Evidence Pipeline (`Tracks A–H`, `Queues Q1–Q16`)** chalayi gayi, taaki agar ek track credential ya staging missing hone se block ho (`BLK-01..10`), toh doosra track bina ruke complete ho sake.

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

![Pipeline, REST Coverage & Toolchain Chart](visuals/chart_04_pipeline_and_coverage.png)

Neeche diya gaya table batata hai ki **kaunsa tool verify hua, kis kaam ke liye chala, kya real result aaya, aur kaunse tools safety ya scope ke kaaran intentionally rok diye gaye** ([TOOL-EXECUTION-LOG.csv](../00-CONTROL/TOOL-EXECUTION-LOG.csv) & [EVD-V19-006/007/008](../evidence/EVD-V19-007-hexstrike-health.json)):

<details>
<summary><strong>Click to Expand: Complete Tool Execution Matrix (`TOOL-0001` se `TOOL-0020` + MCP & Kali CLI Audit)</strong></summary>

| Exec ID | Tool / Connector Used | Execution Mode | Target / Input | Key Verified Output & Evidence ID |
|---|---|---|---|---|
| `TOOL-0001` | `rdap.verisign.com` HTTPS REST | `read_only` | `srgit.com` (`AST-002`) | Expiry **`2026-12-19T13:31:56Z`**, `client transfer prohibited`, `delegationSigned: false` (`EVD-V19-001`) |
| `TOOL-0002` | PowerShell `Resolve-DnsName` | `read_only` | Authoritative OrderBox NS | `SOA 2026011403`, dual `v=spf1` conflict (`PermError`), `google._domainkey` + `titan1._domainkey`, `_dmarc` absent (`EVD-V19-002`) |
| `TOOL-0003` | Python Raw UDP/TCP DNS (`Type 257/48/43`) | `read_only` | OrderBox + `8.8.8.8` | `CAA` `ancount=0`, `DNSKEY` & `.com DS` absent (`EVD-V19-002B`) |
| `TOOL-0004` | **VirusTotal MCP** (`get_domain/ip_report`) | `passive` | `10` domains/IPs | `srgit.com`, `www`, `studioux.in`, `91.232.125.62`, `69.167.168.8` = `0/92`; **`srgit.in` = `3 mal/2 susp`**; `ar.srgit.com` = `1 mal`; `45.81.23.22/33` = `1 mal/1 susp` (`EVD-V19-003`) |
| `TOOL-0005` | **Tavily MCP** (`tavily_search`) | `passive` | Plugin & WP `7.1.5` CVEs | Fixed releases verified: `Elementor Pro 4.2.2`, `Max Mega Menu 3.10.11`, `Yoast 28.9`/`Prem 27.6.1`, `Elementor 4.2.4/4.3.6`, `ImgOpt 1.7.8` (`EVD-V19-004`) |
| `TOOL-0006` | Python `ssl` TLS Handshake Probe | `read_only` | `srgit.com` & `www`:443 | `TLSv1.3` (`TLS_AES_256_GCM_SHA384`), `notAfter Jan 30 2027`, **`9`-SAN cert** (`CN=webmail.srgit.com`) (`EVD-V19-005`) |
| `TOOL-0007` | Kali WSL2 `shutil.which` + `--version` | `offline` | Local Kali WSL2 host | Verified **`41` local binary versions** (`curl 8.21.0`, `httpie 3.2.4`, `tshark 4.6.6`, `volatility3 2.28.2`, `subfinder 2.16.0`, etc.) (`EVD-V19-006`) |
| `TOOL-0008` | **HexStrike Daemon** (`127.0.0.1:8888/health`) | `offline` | HexStrike-AI Server | Confirmed live `88/127` available (`124` keys in `tools_status`) (`EVD-V19-007`) |
| `TOOL-0009` | **Cloudflare, GitHub & Postman MCPs** | `read_only` | Connected accounts | Cloudflare `0` SRGIT zones (`BLK-05`), GitHub `0` web repos (`BLK-07`), Postman SSE failed after 5 retries (`BLK-08`) (`EVD-V19-008`) |
| `TOOL-0010` | Python SHA-256 & Schema Reconciler | `offline` | Workspace `175` files + `421` routes | Hashed `175` sources & `EVD-*`, mapped `73/421` tested REST routes |
| `TOOL-0011` | `run_v19_qa.py` QA Enforcer | `offline` | All V19 CSV/MD/YAML files | **`ALL_PASS` (`9 / 9` checks)** (`FINAL-CONSISTENCY-CHECK.csv`) |
| `TOOL-0012` | WSL2 `subfinder`, `waybackurls`, `gau` | `passive` | `srgit.com` | `subfinder` (`30s` timeout), `gau` (`35s` timeout), `waybackurls` `0` hits (`EVD-V19-009` -> bypassed cleanly via Windows Python!) |
| `TOOL-0013` | Python `urllib` (`1.2s`-paced `17` checks) | `read_only` | `srgit.com` & `www` | Confirmed live `0` HTML sec headers, CORS untrusted/`null` + `ACAC:true`, `wp/v2/users 200`, `yoast/get_head 200`, Angie/MCP `401`, `halted=false` (`EVD-V19-010`) |
| `TOOL-0014` | Windows Python Wayback CDX + `crt.sh` | `passive` | `srgit.com` history | `200` historical snapshots (`2008–2020`) + `132` CT certificates across `13` unique `*.srgit.com` hostnames (`EVD-V19-011`) |
| `TOOL-0015` | Python `urllib` `5`-Page DOM + `421`-Route Schema Audit | `read_only` / `offline` | `/`, `/services/`, `/contact-us/`, `?s=`, `EVD-016` | Confirmed `19` plugin/theme `?ver=` strings (`megamenu 3.10.6`, `Pro 2.4.2`, `Elementor Pro 4.2.1`, rotating `theplus`), `132` high-interest REST routes (`EVD-V19-012`) |
| `TOOL-0016` | Static JS Sink Scanner (`6` bundles) + REST Meta | `read_only` | Custom `1.0.0` + `megamenu` JS, `/posts` | Custom `1.0.0` JS clean (`0` `eval`/secrets); **`megamenu-pro public.js?ver=2.4.2` = `jquery_html=2`**; `16` posts / `0` comments (`EVD-V19-013`) |
| `TOOL-0017` | Extended Python `ssl` Cipher Matrix + OrderBox MX | `read_only` | `www.srgit.com:443` & DNS MX | `TLSv1.3` + `TLSv1.2 ECDHE-GCM h2` accepted; `RC4`/`static-RSA`/`CBC` rejected; **all `7` MX Google Workspace** (`EVD-V19-014`) |
| `TOOL-0018` | Python `urllib` + Regex Audit (`/services/` CSS) | `read_only` | `4` remaining `1.0.0` plugins | `services-list`, `skin-steps`, `stacking-cards`, `mivon-hover-list` CSS returned `200` with `0` hits (`EVD-V19-015`) |
| `TOOL-0019` | Python Redirect Chains + `12` Surfaces + IP RDAP | `read_only` | `http/https`, `OrderBox`, RIPE/ARIN | Null HSTS across all `301` redirects; `uploads/` `404`; `robots.txt -> srgit.in`; `mta-sts` legacy `69.167.168.8`; `91.232.125.62` Hosting-Heroes GB (`EVD-V19-016`) |
| `TOOL-0020` | **Tavily MCP** (`5` query batches) + `EVD-V12-001` Extractor | `passive` | All `25` CVEs | Verified CNA dates/CVSS/fixes across all `25` CVEs; fixed `CVE-2026-109883` (`7.1 PR:N`), `131766`, `62062`, & Plus Addons/CookieYes rows (`EVD-V19-017`) |
| **Live Browser** | **Playwright MCP (Chromium)** + V8 **Chrome 158** | `read_only` | `www.srgit.com`, `wp-login`, `users`, `robots`, `contact-us`, `yoast`, `image-opt`, `readme` | Captured **`8` Live Chromium Proof Screenshots (`2026-12-05`)** + confirmed **`16` live console errors** (`8` local font CORS fails) & `0` CF7 Turnstile/CAPTCHA fields |

</details>

> [!WARNING]
> **Intentionally Skipped Tools (`BLK-10` Governance Boundary):**
> Signed RoE aur aapki safe pentest instruction ke kaaran kisi bhi exploitation, brute-force, directory fuzzing ya vulnerability scanner active payload ko nahi chalaya gaya — jaise **`sqlmap`**, **`hydra`**, **`john`**, **`hashcat`**, **`msfconsole`**, **`msfvenom`**, **`ffuf`**, **`wfuzz`**, **`gobuster`**, **`dirsearch`**, **`feroxbuster`**, **`wpscan`** (active checks), **`dalfox`**, **`xsser`**, **`nuclei`**, aur **`nikto`**.

---

## Chapter 3: Production Infrastructure, DNS/Email Baseline & `421`-Route API Surface

Website ke har vulnerability ko samajhne se pehle uska poora **network map aur trust boundaries** dekhna zaroori hai:

```mermaid
flowchart TD
    USR["Internet Visitor / Attacker Browser"] -->|"HTTP/HTTPS 301 Redirects (HSTS: null)"| WEB["www.srgit.com (91.232.125.62 - Hosting-Heroes GB, Apache + WP 7.1.5 + JS Anti-Bot)"]
    WEB -->|"Shared 9-SAN Let's Encrypt Cert (CN=webmail.srgit.com)"| CP["cpanel / webmail / autodiscover / webdisk (.srgit.com - Out of Scope Host Plane)"]
    WEB -->|"WP REST /wp-json/* (421 Routes / 22 Namespaces)"| PLUG["Installed Stack (Elementor 4.2.3 + Pro 4.2.1 + MegaMenu 3.10.6 + Yoast 26.8 + Angie 1.1.19 + Plus Addons + 7 Custom 1.0.0)"]
    WEB -->|"Loads Browser CSS/JS Automatically (0/41 SRI, 0 CSP)"| EXT["3rd-Party Dependencies: studioux.in CSS @import + unpkg.com (CORB) + cdn.jsdelivr + srgit.in links (3/92 VT Malicious)"]
    REG["Domain Registrar / OrderBox NS (SOA 2026011403) - EXPIRES 2026-12-19!"] -->|"Dual SPF PermError + No DMARC/CAA/DNSSEC"| MAIL["7/7 MX -> Google Workspace + Legacy mta-sts A (69.167.168.8 LiquidWeb)"]
```

![DNS, TLS, Auth & Browser Hardening Scorecard](visuals/chart_05_dns_tls_auth_posture.png)

### 3.1 Verified Browser Console & Public WordPress Surface Snapshot (`2026-12-05` Live Playwright Proof)

Jab humne aaj `2026-12-05` ko live **Playwright Chromium** se `https://www.srgit.com/` load kiya (`proof_01_live_homepage.png`), toh homepage visitors ke liye visually normal khula, par background DevTools Console mein turant **`16` live browser errors (`8` CORS policy blocks + `8` network fails)** record hue — kyunki `www.srgit.com` page par fonts `https://srgit.com/wp-content/uploads/elementor/google-fonts/fonts/*.woff2` (bina `www.` origin ke) se maange gaye aur server ne un par `Access-Control-Allow-Origin` header nahi bheja! Isi tarah `/contact-us/` page par `10` live console errors record hue (`proof_05`).

| Live Surface Screenshot (`2026-12-05`) | Kya Dikhata Hai (Direct Visual Proof Summary) | Linked Finding IDs |
|---|---|---|
| `proof_01_live_homepage.png` (`https://www.srgit.com/`) | Clean public homepage UI (`AI, Web, WordPress...`), Mega Menu, bina SRI ke external assets, aur backend console mein `16` live font CORS errors | `V8-FND-03`, `V8-FND-11`, `V8-FND-14` |
| `proof_02_wp_login_surface.png` (`https://www.srgit.com/wp-login.php`) | Standard WordPress Login form **bina kisi visible CAPTCHA ya MFA input ke** (`Lost your password?` active, `SameSite` cookie absent) | `V8-FND-05`, `AP-08` |
| `proof_03_wp_users_admin_leak.png` (`https://www.srgit.com/wp-json/wp/v2/users?per_page=100`) | Public unauthenticated browser mein **`id: 1`**, **`slug: "admin"`**, **`url: "https://srgit.in"`**, **`email: "contact@srgit.com"`**, Gravatar hash aur **`Yoast SEO Premium v26.8`** seedha exposed! | `V8-FND-04`, `V8-FND-06`, `V8-FND-11` |
| `proof_04_robots_txt_srgit_in.png` (`https://www.srgit.com/robots.txt`) | Live `robots.txt` aaj bhi `Sitemap:https://srgit.in/sitemap.xml` aur `sitemap_1.xml` (VT flagged `3/92` sibling) advertise karta hai | `V8-FND-11`, `AP-12` |
| `proof_05_contact_form_no_captcha.png` (`https://www.srgit.com/contact-us/`) | Live Contact Form 7 (`wpcf7-f2548`) with `0` Cloudflare Turnstile / reCAPTCHA / anti-bot fields & `0` `<input type="file">`; `10` live console errors | `V8-FND-02`, `V8-FND-10` |
| `proof_06_yoast_get_head_json.png` (`https://www.srgit.com/wp-json/yoast/v1/get_head?url=...`) | Live unauthenticated `200 OK` JSON response disclosing `Yoast SEO Premium plugin v26.8` aur `admin` schema author metadata | `V8-FND-04`, `AP-04` |
| `proof_07_image_opt_readme.png` (`https://www.srgit.com/wp-content/plugins/image-optimization/readme.txt`) | Public `200 OK` plugin `readme.txt` confirming vulnerable **`Stable tag: 1.7.7`** (`CVE-2026-109889` <= 1.7.7) | `V8-FND-09`, `V8-FND-15`, `AP-06` |
| `proof_08_readme_html_exposed.png` (`https://www.srgit.com/readme.html`) | Root WordPress `readme.html` (`7,407` bytes) publicly `200 OK` accessible, fingerprint surface & missing header check | `V8-FND-15` |

![Live Homepage Screenshot](visuals/proof_01_live_homepage.png)

### 3.2 Authoritative DNS, TLS Ciphers & `9`-SAN Control-Plane Exposure (`EVD-V19-002B`, `014`, `016`)

Live TLS aur DNS checks ne dikhaya ki site ka cryptographic transport strong hai (`TLSv1.3 TLS_AES_256_GCM_SHA384` + `TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384` with HTTP/2 ALPN, aur server weak `RC4`, `3DES`, `CBC` aur static-RSA suites ko reject karta hai), **lekin domain aur routing posture mein 4 bade architectural gaps hain**:
- **Zero HSTS on All `4` Redirect Hops (`EVD-V19-016`):** `http://srgit.com`, `http://www.srgit.com`, `https://srgit.com` -> `https://www.srgit.com/` ke kisi bhi `301` redirect response mein `Strict-Transport-Security` header present nahi hai (`hsts: null`).
- **`9`-SAN Shared Certificate Coupling (`EVD-V19-005`):** `CN=webmail.srgit.com` ke ek hi Let's Encrypt cert mein public website (`srgit.com`, `www.srgit.com`) aur internal admin/mail control planes (`cpanel.srgit.com`, `webdisk.srgit.com`, `autoconfig.srgit.com`, `autodiscover.srgit.com`, `cpcalendars.srgit.com`, `cpcontacts.srgit.com`) jude hain.
- **Orphan Legacy `mta-sts` DNS A Record (`EVD-V19-016`):** `mta-sts.srgit.com` DNS mein purane LiquidWeb server (`69.167.168.8`) ko point karta hai jabki live site `91.232.125.62` (`Hosting-Heroes`, GB) par aur sabhi `7` MX records Google Workspace par chal rahe hain!
- **`CAA` = `0`, `DNSSEC` = `false`, `AAAA` = `0`:** Kisi bhi Certificate Authority ko restrict karne wala `CAA` record exist nahi karta (`ancount=0`).

> [!TIP]
> **Security Engineers ke liye API Schema Reality Check (`421` Routes vs. `73` Probed):**
> `/wp-json/` index file (`EVD-016`) mein **`421` endpoints (`22` namespaces)** listed hain (`wp/v2`: `124`, `elementor/v1`: `76`, `yoast/v1`: `70`, `angie/v1`: `31`, `cookiez/v1`: `22`, `elementor-one/v1`: `18`, `image-optimizer/v1`: `16`, etc.). Inmein se **`73` routes** par direct live requests verify kiye gaye (`EVD-026` + `EVD-V8-003` + `EVD-V8-005` + `EVD-V19-010`): **`46` sensitive routes ne unauthenticated user ko `401`/`403`/`404` par rok diya**, jabki baaki `348` routes ko `Contributor`/`Editor`/`Admin` synthetic roles (`BLK-02`) na hone ki wajah se `R2` test ke liye queue mein rakha gaya hai ([API-SCHEMA-SECURITY-AUDIT.md](../06-API-AUTHORIZATION/API-SCHEMA-SECURITY-AUDIT.md)).


---

## Chapter 4: Deep-Dive Findings Analysis — `P0` Immediate & `P1` High Findings (`Part A`: `Expiry`, `V8-FND-01` – `V8-FND-06`)

Is chapter aur agle chapter mein har ek finding ko **8-point adversarial framework** par tod kar explain kiya gaya hai: **(1) Finding Meaning, (2) Live Verified Proof & Raw Data, (3) Hacker Isko Kaise Exploit Kar Sakta Hai?, (4) Kya Abhi Exploit Hona Possible Hai? (Prerequisites), (5) Agar Fix NAHI Kiya Toh Kya Hoga?, (6) Exploitation Rokne Ke Liye Kya Zaroori Hai?, (7) Fix Karne Se Kya Fayda Hoga?, aur (8) Severity & Retest Criterion.**

---

### 🔴 Finding 0 (`P0` URGENT): `V8-FND-15 (Operational Critical)` — `srgit.com` Domain `14` Din Mein Expire Ho Raha Hai (`2026-12-19`)

- **Severity / Priority:** **`P0` Immediate Operational Critical (`Proof Level: P2`)**
- **Affected Asset:** `srgit.com` (`AST-002` + cascades to `AST-001`, `AST-003`, aur `@srgit.com` emails)
- **Verified Evidence IDs:** `EVD-V19-001`, `EVD-V19-002B`, `EVD-002`

#### 1. Finding Meaning (Asaan Bhasha Mein Kya Hai?)
Aapke primary corporate domain `srgit.com` ka official Verisign registry record (`EVD-V19-001`) dikhata hai ki yeh domain **`2026-12-19T13:31:56Z` (19 December 2026)** ko expire ho raha hai. Aaj **`2026-12-05`** hai — yaani domain expiry mein sirf **`14` calendar days** baaki hain. Saath hi domain par `DNSSEC` band (`delegationSigned: false`) aur `CAA` records absent hain.

#### 2. Live Verified Proof (`EVD-V19-001` — Verisign RDAP Direct Capture)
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

#### 3. Hacker Isko Kaise Exploit Kar Sakta Hai & Kaise Abuse Possible Hai?
1. **Registrar Panel Expiry Trap / Domain Drop-Catching:** Cybercriminals automated scripts ("drop-catchers") chala kar roz expiring corporate domains par nazar rakhte hain. Agar billing fail hoti hai ya domain auto-renew nahi hota aur redemption grace period cross kar jaata hai, toh koi bhi attacker ya domain broker **`srgit.com` ko legal auction ya re-registration se khareed sakta hai**.
2. **Immediate Catch-All Email Hijacking:** Jaise hi attacker ke paas expired domain aata hai, woh wildcard MX setup karke aapke clients, banks, aur Google Workspace/SaaS apps ke saare password-reset emails aur incoming client inquiries intercept kar sakta hai.
3. ** Registrar Account Takeover Timing:** Expiry ke aas-paas IT teams urgent renewal emails ka wait karti hain — attacker isi samay fake "Registrar Renewal Suspension" phishing emails bhej kar domain registrar login + billing credentials chura sakta hai.

#### 4. Kya Abhi Possible Hai? (`Preconditions`)
- **Abhi active hijacking possible nahi hai** kyunki `client transfer prohibited` EPP lock laga hai aur `2026-12-19` abhi aaya nahi hai. Lekin **agar auto-renew off hai ya card fail ho gaya**, toh bina kisi hacking ke hi `14` din baad total blackout shuru ho jaayega (`P2` Confirmed Operational Countdown).

#### 5. Agar Fix NAHI Kiya Toh Kya Hoga?
- **`2026-12-19` ke baad:** `https://www.srgit.com/`, sabhi subdomains, SSL renewals, aur poori Google Workspace company email (`*@srgit.com`) **turant band ho jaayegi**. SEO ranking crash hogi aur agar domain haath se gaya toh **brand impersonation & permanent credential reset hijack** ho sakta hai.

#### 6. Rokne Ke Liye Kya Zaroori Hai & Fix Karne Se Kya Fayda Hoga?
- **Zaroori Step (`REM-08`):** Registrar portal mein login karke manual renewal **minimum `1–3` saal ke liye turant complete** karein, valid payment card check karein, registrar account par hardware/app **MFA** on karein, aur domain par `clientDeleteProhibited` / registrar lock verify karein.
- **Fix Karne Ka Fayda:** Complete outage khatam, drop-catching threat `0%`, aur domain `2027–2029+` tak securely lock ho jaayega.

---

### 🔴 Finding 1 (`P0` CRITICAL): `V8-FND-01` — Duplicate `v=spf1` DNS Records (`PermError`) + Absent `DMARC` (`AP-02`)

- **Severity / Priority:** **`P0` Immediate Risk (`Proof Level: P2 Condition Reproduced`)**
- **Affected Asset:** `srgit.com` Authoritative DNS (`AST-002`)
- **Verified Evidence IDs:** `EVD-001`, `EVD-V8-004`, `EVD-V12-002`, `EVD-V19-002`, `EVD-V19-014`, `EVD-V19-016`

#### 1. Finding Meaning (Asaan Bhasha Mein Kya Hai?)
`SPF` (Sender Policy Framework) aur `DMARC` duniya ke email servers ko batate hain ki **"kaunsa server `@srgit.com` naam se email bhej sakta hai, aur fake email aaye toh uska kya karna hai."**
OrderBox authoritative DNS par **`srgit.com` mein ek ke bajaye DO alag-alag `v=spf1` records** ek saath published hain (`titan` aur `google`). RFC 7208 standard kehta hai ki agar kisi domain par ek se zyada `v=spf1` record mil jaayein, toh receiving mail server **permanent error (`PermError`)** maan leta hai! Upar se **`_dmarc.srgit.com` record bilkul gayab hai**, aur `EVD-V19-016` ne dikhaya ki `mta-sts.srgit.com` A record abhi bhi purani `69.167.168.8` (`LIQUIDWEB`) IP par atka hai aur `_mta-sts` TXT / BIMI bhi absent hain.

```mermaid
sequenceDiagram
    participant ATK as "Attacker (External Fake SMTP Server)"
    participant DNS as "OrderBox DNS (SOA 2026011403)"
    participant VIC as "Client / Staff Mail Server (Gmail / Outlook)"

    ATK->>VIC: Sends Phishing Email claiming From: ceo@srgit.com
    VIC->>DNS: Query TXT spf for srgit.com
    DNS-->>VIC: Returns TWO TXT records: "v=spf1 include:spf.titan.email ~all" AND "v=spf1 include:_spf.google.com -all"
    Note over VIC: RFC 7208 Rule Violation -> SPF Evaluates as PermError!
    VIC->>DNS: Query TXT _dmarc.srgit.com
    DNS-->>VIC: SOA Negative / Absent (No DMARC Policy p=reject!)
    Note over VIC: No Reject Policy + Broken SPF -> Spoofed Email Can Reach Inbox or Spam Folder Unalerted!
```

#### 2. Live Verified Proof (`EVD-V19-002` & `EVD-V19-014` Authoritative DNS Queries)
```dns
; Authoritative Nameserver: sunrise.earth.orderbox-dns.com (SOA Serial: 2026011403)
srgit.com.  IN  TXT  "v=spf1 include:spf.titan.email ~all"          ; <-- Conflicting SPF #1
srgit.com.  IN  TXT  "v=spf1 include:_spf.google.com -all"          ; <-- Conflicting SPF #2 -> RFC 7208 PermError!
srgit.com.  IN  TXT  "MS=B8A0B9F60C510CC730CD9CD921767C01999E6692"  ; Legacy M365 token

; Authoritative MX (EVD-V19-014) — ALL 7 MX point EXCLUSIVELY to Google Workspace:
srgit.com.  10  IN  MX  aspmx.l.google.com.
srgit.com.  20  IN  MX  alt1.aspmx.l.google.com.  /  alt2.aspmx.l.google.com.
srgit.com.  30  IN  MX  aspmx2..5.googlemail.com.

; DKIM Selectors Active:
google._domainkey.srgit.com.  IN  TXT  "v=DKIM1; k=rsa; p=MIIBIjAN... (2048-bit RSA)"
titan1._domainkey.srgit.com.  IN  TXT  "v=DKIM1; k=rsa; p=MIGfMA0G... (Legacy Titan Key)"

; DMARC / MTA-STS TXT / CAA (EVD-V19-002B & EVD-V19-016):
_dmarc.srgit.com.     ->  ABSENT (NXDOMAIN / SOA Negative)
_mta-sts.srgit.com.   ->  ABSENT  (while mta-sts.srgit.com A = legacy 69.167.168.8 LIQUIDWEB!)
```

#### 3. Hacker Isko Kaise Exploit Kar Sakta Hai?
1. Attacker koi bhi open/custom SMTP server ya cloud relay use karke `MAIL FROM` / header `From: contact@srgit.com` ya kisi SRGIT director ka naam daal kar email craft karta hai.
2. Recipient ka mail server jab `srgit.com` ka SPF check karta hai, toh `PermError` milne se `SPF -all` fail nahi hota.
3. Jab server `_dmarc.srgit.com` check karta hai, toh wahan `p=quarantine` ya `p=reject` aur `rua=` reporting email hi nahi milta — isliye **SRGIT security team ko pata bhi nahi chalta (`0` telemetry)** ki kisi ne aapke naam se fake mail bheja!

#### 4. Kya Abhi Possible Hai?
- **DNS flaw 100% live reproducible hai (`P2`)**, par controlled test mail delivery check (`AP-02-T03`) abhi `R2` approved test mailbox na hone ki wajah se run nahi kiya gaya (`BLK-02`).

#### 5. Agar Fix NAHI Kiya Toh Kya Hoga?
- **Business Email Compromise (BEC) & Invoice Fraud:** Attacker `@srgit.com` bankar clients se payment redirect karwa sakta hai ya staff se passwords reset/phish kar sakta hai.
- **Legitimate Mail Delivery Drop:** Gmail aur Microsoft modern bulk-sender rules ke hisaab se `SPF PermError` + absent `DMARC` waali real company emails ko spam mein daal sakte hain ya bounce kar sakte hain.

#### 6. Rokne Ke Liye Kya Zaroori Hai & Fix Karne Se Kya Fayda Hoga?
- **Zaroori Step (`REM-01`):** Dono duplicate `v=spf1` records hata kar **sirf EK valid merged `v=spf1` record** rakhein (`v=spf1 include:_spf.google.com -all` — jab tak Titan mail outbound verify na ho), unused `titan1._domainkey` / legacy `mta-sts A` remove/update karein, aur `_dmarc.srgit.com` par `v=DMARC1; p=none; rua=mailto:...` laga kar `p=quarantine` -> `p=reject` par migrate karein.
- **Fix Karne Ka Fayda:** Exact `@srgit.com` domain spoofing block hogi, DMARC aggregate reports se har unauthorized sender ka alert milega, aur client email deliverability badhegi.

---

### 🔴 Finding 2 (`P0` LATENT CRITICAL): `V8-FND-02` — Elementor Pro `4.2.1` Unauthenticated Arbitrary File Upload RCE Advisory (`CVE-2026-32475`, CVSS `9.0`, `AP-03`)

- **Severity / Priority:** **`P0` Urgent Patch Required (`Proof Level: P1 — Public Surface Upload Precondition Disproved on 54/54 Pages`)**
- **Advisory Metrics (`EVD-V12-001` / `EVD-V19-004`):** `CVE-2026-32475` · CNA `Patchstack` (`2026-08-19`) · **CVSS `9.0 CRITICAL`** (`Wordfence 9.8`) · **`CWE-434`** · **EPSS `40.82%` (`98.69th percentile`)** · **In-the-Wild Attacks Reported (`>190,000` blocked attempts by Wordfence)**
- **Fixed Version Required:** **Elementor Pro `>= 4.2.2`** (Live Observed: **`4.2.1`**)

#### 1. Finding Meaning & Adversarial Logic Diagram
Elementor Pro versions **`<= 4.2.1`** mein ek severe file-upload validation flaw hai (`CVE-2026-32475`, `CWE-434`). Agar site par koi **published Elementor Form widget ho jisme File Upload field ho (especially non-required)**, toh unauthenticated attacker validation loop aur file-processing loop ke mismatch ka faayda utha kar dangerous `.php` web-shell upload kar sakta hai.

```mermaid
flowchart LR
    S1["Step 1 (CONFIRMED LIVE): frontend.min.js?ver=4.2.1 -> Vulnerable Elementor Pro <= 4.2.1 Installed"] --> S2{"Step 2 (CHECKED 54/54 URLs): Does any public page expose Elementor Form <input type='file'>?"}
    S2 -->|"Observed Across 54/54 Sitemap URLs"| DIS["RESULT: 0 File Upload Inputs Found -> Public Exploitability DISPROVED Today (P1 Latent Risk)"]
    S2 -->|"Future Risk: Admin/Editor Adds 1 Upload Field OR Hidden Non-Sitemap Landing Page"| EX["Unauth Attacker Uploads Malicious PHP Payload -> Instant Remote Code Execution (RCE) + Full Site & DB Takeover!"]
```

#### 2. Live Verified Proof (`EVD-010`, `EVD-018`, `EVD-026`, `EVD-V19-012`)
```html
<!-- Confirmed live across homepage, /services/, /contact-us/ (EVD-V19-010 / 012) -->
<script src="https://www.srgit.com/wp-content/plugins/elementor-pro/assets/js/frontend.min.js?ver=4.2.1"></script>
<!-- Public Sitemap Upload Field Crawl Result (EVD-018 / EVD-026): -->
Crawled Sitemap URLs: 54 / 54 | <input type="file"> instances found: 0
```

#### 3. Hacker Isko Kaise Exploit Kar Sakta Hai & Kya Abhi Possible Hai?
- **Attack Mechanics:** Attacker pehle scanner ya Google dork se `wp-content/plugins/elementor-pro/assets/js/frontend.min.js?ver=4.2.1` dhundhta hai (`40.82%` EPSS probability batata hai ki automated botnets isko actively scan karte hain!). Phir woh aise forms ko target karta hai jahan file upload field attached ho, MIME/extension check ko request manipulation se bypass karke `.php` file `wp-content/uploads/elementor/forms/` mein drop karta hai aur browser se execute karke poora server shell le leta hai.
- **Abhi Possible Hai?** **Aaj public crawled `54` pages par yeh attack path BLOCKED/DISPROVED hai** kyunki koi public `<input type="file">` widget mila hi nahi. Lekin yeh **Time-Bomb (`Latent Critical`)** hai: kisi private/draft/non-sitemap page par agar form ho, ya kal kisi developer ne ek "Career / Resume Upload" form bana diya, toh **minutes mein automated botnet website hack kar sakta hai**!

#### 4. Agar Fix NAHI Kiya Toh Kya Hoga & Rokne Ke Liye Kya Zaroori Hai?
- **Fix Na Karne Par:** Complete Remote Code Execution (`RCE`), database/customer enquiries chori, website defacement ya ransomware, aur hosting server blacklist.
- **Rokne Ke Liye (`REM-02`):** Full DB/file backup ke baad **Elementor Pro ko immediately `>= 4.2.2` (latest)** update karein, `wp-content/uploads/` mein Apache/PHP execution off rakhein (`php_flag engine off` / `.htaccess` script block), aur internal `wp_postmeta` audit karke confirm karein ki kisi unlisted page par upload widget active nahi hai.

---

### 🔴 Finding 3 (`P0` HIGH/CRIT): `V8-FND-03` — Max Mega Menu `3.10.6` Unauthenticated XSS (`CVE-2026-134992`) + Legacy Pro `2.4.2` (`19+` Months Stale & DOM Sinks, `AP-01`)

- **Severity / Priority:** **`P0` Urgent (`Proof Level: P2 Condition Reproduced — Outdated Code + Pro Sinks + 0 CSP`)**
- **Advisory Metrics:** `CVE-2026-134992` · CNA `Patchstack` (`2026-11-27`) · **CVSS `7.1 HIGH`** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L`) · **`CWE-79` Stored XSS**
- **Fixed Version Required:** **Max Mega Menu `>= 3.10.11`** (Live Observed: **`3.10.6`** + **`megamenu-pro 2.4.2`** dated `2025-04-14`)

#### 1. Finding Meaning & Live Proof (`EVD-010`, `EVD-026`, `EVD-V19-012`, `EVD-V19-013`)
Website ke har page ke navigation menu ko chalane wala plugin `Max Mega Menu 3.10.6` vulnerably outdated hai (`<= 3.10.10` affected). Iske saath hi **`megamenu-pro 2.4.2`** chal raha hai jiska `readme.txt` timestamp **`2025-04-14` (`19+` mahine purana!)** hai — aur hamari static JS audit (`EVD-V19-013`) mein **`megamenu-pro/assets/public.js?ver=2.4.2`** ke andar **`jquery_html=2` (`.html(d`)** dynamic DOM injection patterns bhi mile! Aur sabse badi baat: poori website par **`Content-Security-Policy (CSP)` bilkul absent hai**, yaani browser kisi bhi injected `<script>` ko bina roke execute kar dega (`AP-01-T02 CONFIRMED`).

#### 2. Hacker Isko Kaise Exploit Kar Sakta Hai & Prerequisites
1. Attacker `CVE-2026-134992` ya menu customization/input flow ke through malicious JavaScript payload trigger/store karta hai (`PR:N`, `UI:R` — user/admin ko bas menu ya page view karna hai).
2. Kyunki site par koi **`CSP` header nahi hai (`0 / 6` headers)**, aur WordPress mein logged-in Admin bhi front-end dekhta rehta hai, jab **Admin us page ko kholega**, toh attacker ka script Admin ke browser context mein run ho jaayega!
3. Script turant WordPress nonce fetch karke naya **hidden Administrator user** bana sakta hai, `Application Password` generate kar sakta hai, ya **`Angie 1.1.19` AI super-admin PHP execute** route ko silently call kar sakta hai!
- **Real Boundary Today:** Version `3.10.6` (`T01`) aur missing CSP (`T02`) 100% live prove hain (`P2`), par actual XSS payload test (`T03`) staging na hone (`BLK-03`) aur safe policy (`BLK-10`) ke kaaran run nahi kiya gaya.

#### 3. Fix Na Karne Ka Risk vs. Fix Karne Ka Fayda (`REM-03`, `REM-18`)
- **Fix Na Karne Par:** Visitor browser redirection/malvertising ya Admin session hijacking (`XSS -> Full WP Admin Takeover`).
- **Rokne Ke Liye & Fayda:** Max Mega Menu ko **`>= 3.10.11`** par update karein, `megamenu-pro 2.4.2` ko genuine licensed latest version par upgrade karein ya deactivate karein, aur **CSP header** lagayein — isse both vulnerability aur script-execution channel ek saath band honge.

---

### 🔴 Finding 4 (`P0` HIGH): `V8-FND-04` — Yoast SEO & Yoast SEO Premium `26.8` Multiple CVEs (`CVE-2026-120413`, `10821` RCE, `1293`, `3427`, `AP-04` / `AP-07`)

- **Severity / Priority:** **`P0` Urgent (`Proof Level: P2 Condition Reproduced — Version v26.8 + Live /yoast/v1/get_head 200 OK`)**
- **Affected Asset:** `www.srgit.com` (`AST-003`)

#### 1. Finding Meaning & Authoritative CVEs Reconciled (`EVD-V19-004` & `EVD-V19-017`)
Live HTML aur `/wp-json/wp/v2/users` screenshot (`proof_03_wp_users_admin_leak.png`) saaf-saaf dikhata hai:
`<!-- This site is optimized with the Yoast SEO Premium plugin v26.8 (Yoast SEO v26.8) -->`.
Yeh version **4 alag-alag CVEs** ke vulnerable range mein aata hai:

| CVE ID | Affected Product & Range | Fixed Version | CVSS / Role Req | Hacker Exploitation Impact |
|---|---|---|---|---|
| **`CVE-2026-120413`** | Yoast SEO `< 28.9` | **`28.9`** | `3.7 Low` (`PR:N` **Unauth**) | Headless REST `/yoast/v1/get_head?url=...` private/draft post ki title, author, date aur content excerpt bina viewability check ke dikha sakta hai (if URL known/guessed) |
| **`CVE-2026-10821`** | Yoast SEO Premium `< 27.6.1` | **`27.6.1`** | `6.6 Med` (`PR:H` Author+/Admin+) | **Arbitrary Apache `.htaccess` Directive Injection -> Remote Code Execution (`RCE`)!** |
| **`CVE-2026-1293` & `3427`** | Yoast SEO `<= 26.8` / `<= 27.1.1` | **`26.9` / `27.2`** | `6.4 Med` (`PR:L` Contributor+) | Stored XSS via Gutenberg `yoast-schema` aur `jsonText` block attributes |

![Live wp/v2/users Screenshot Proving Admin & Yoast v26.8](visuals/proof_03_wp_users_admin_leak.png)

![Live /wp-json/yoast/v1/get_head Unauthenticated 200 OK Proof](visuals/proof_06_yoast_get_head_json.png)

#### 2. Hacker Exploitation Chain & Real Feasibility
1. **Unauthenticated Recon (`AP-04` — `P2` Reproduced Live):** Live probe `GET /wp-json/yoast/v1/get_head?url=https://www.srgit.com/` seedha **`HTTP 200 OK` (`10,287` bytes)** deta hai (`EVD-V19-010`). Agar kisi attacker ko koi hidden/private draft post URL mil jaaye (ya slug guess kare, jaise `EVD-V19-012` mein `/home-page-changes/` ya `?s=library` mein internal templates dikh rahe hain!), toh Yoast head metadata leak ho sakta hai (private canary slug na hone se `AP-04-T03` abhi `NOT_EXECUTED` hai).
2. **Post-Auth / Contributor Escalation -> `.htaccess` RCE (`AP-07`):** Agar attacker kisi Contributor/Author account tak pahunch jaaye (phishing ya Credential compromise se), toh `CVE-2026-1293` XSS se Admin hijack aur `CVE-2026-10821` ke through Apache **`.htaccess` mein `AddType application/x-httpd-php`** jaisi directives inject karke **uploads/images ko PHP ki tarah run karke full server RCE** achieve kar sakta hai! (`EVD-016` schema mein `/yoast/v1/redirects/settings` live registered hai, unauth `401` blocked hai).

#### 3. Fix & Impact (`REM-04`)
- **Fix Na Karne Par:** Private draft leak + low-privilege Contributor/Author account ke through `.htaccess` manipulation aur Apache server RCE.
- **Zaroori Step:** Yoast SEO Free ko **`>= 28.9`** aur Yoast SEO Premium ko **`>= 27.6.1`** par upgrade karein, HTML version comments/schema restrict karein, aur public REST headless endpoint band karein agar decoupled frontend nahi chal raha.

---

### 🟠 Finding 5 (`P1` HIGH): `V8-FND-05` — Login Perimeter Par Visible MFA/CAPTCHA Absent + `Application Passwords` Active (`302`) + **`Angie 1.1.19` Super-Admin PHP Execute & MCP Plane** (`AP-08` / `AP-09`)

- **Severity / Priority:** **`P1` High Risk (`Proof Level: P2 Condition Reproduced on Login UX; P1/Blocked on Angie Unauth 401`)**
- **Verified Evidence IDs:** `EVD-016`, `EVD-026`, `EVD-V8-003`, `EVD-V19-010`, `visuals/proof_02_wp_login_surface.png`

#### 1. Finding Meaning (Teeno Risks Milkar Ek Dangerous Multiplier Banate Hain!)
Yeh akeli finding **teen alag layers** ko jodti hai:
1. **Soft Front Door (`/wp-login.php`):** Live Playwright screenshot (`proof_02_wp_login_surface.png`) aur DOM audit (`EVD-V8-003`) mein `wp-login.php` par **koi visible CAPTCHA, Cloudflare Turnstile, ya pre-auth MFA field nahi hai**, aur `/wp-login.php?action=lostpassword` khula (`200 OK`) hai. Cookies `Secure; HttpOnly` set hain par `SameSite` flag missing hai (`EVD-V19-016`).
2. **Long-Lived API Backdoor (`authorize-application.php`):** `GET /wp-admin/authorize-application.php` par `302 Found` redirect aata hai (`EVD-V19-010`) — iska matlab **WordPress Application Passwords feature enabled** hai! Application Passwords **24-character tokens** hote hain jo aksar **MFA bypass karke REST API authenticate** kar dete hain agar ek baar admin authorize kar de!
3. **Nuclear Control Plane Inside WordPress (`Angie 1.1.19` + `MCP` + `WP Abilities`):** `EVD-016` REST schema audit mein humne dekha ki site par Elementor ka **`Angie 1.1.19`** AI Assistant plugin installed hai (`window.angiePlugin v1.1.19`), jo **`31` routes** register karta hai — including **`POST /wp-json/angie/v1/super-admin/execute`** (argument: **`code`**!), `GET /super-admin/read` (`path`), `GET /super-admin/list` (`path`), `PATCH/PUT /snippets/{id}/files`, aur `/mcp/mcp-adapter-default-server`!

![Live wp-login.php Screenshot Without Visible CAPTCHA or MFA](visuals/proof_02_wp_login_surface.png)

#### 2. Hacker Exploitation Mechanics (Step-by-Step — Post-Auth Multiplier!)
```mermaid
flowchart TD
    L1["1. Unauth /wp-login.php (0 CAPTCHA / 0 UI MFA) + admin Username Known"] -->|"If Password Phished, Sprayed (Untested R4), or Admin XSS Session Hijacked"| L2["2. Authenticated Admin Session or Application Password Obtained"]
    L2 --> L3["3. Attacker Calls REST Route: POST /wp-json/angie/v1/super-admin/execute (param: code)"]
    L2 --> L4["4. Attacker Reads wp-config.php DB Passwords via GET /angie/v1/super-admin/read (param: path)"]
    N["NOTE ON TODAYS CONTROL STATE:"] -->|"EVD-V8-003 & EVD-V19-010 Verified Unauth Calls to All 12 Probed Angie/MCP/Abilities Routes Strictly Return 401/403/404!"| SAFE["Unauth Attacker BLOCKED at Boundary Today (AP-09 = BLOCKED_BY_CONTROL)"]
```

- **Important Honesty Check:** Unauthenticated attacker aaj directly `/angie/v1/super-admin/execute` **NAHI chala sakta** — humne live verify kiya ki `/angie/v1/super-admin/status`, `/mcp/mcp-adapter-default-server`, aur `/wp-abilities/v1/abilities` sab **`HTTP 401 Unauthorized` (`98` bytes)** par block hain (`AP-09-T02 = BLOCKED_BY_CONTROL`). Lekin agar kabhi kisi admin ka password leak hua ya koi XSS trigger hua, toh attacker ko plugins upload karne ki bhi zaroorat nahi — **`Angie` ka `super-admin/execute` seedha PHP code run karne ka API deta hai!**

#### 3. Rokne Ke Liye Kya Zaroori Hai (`REM-07`, `REM-09`, `REM-10`, `REM-12`) & Impact
- **Zaroori Steps:** Production se **`Angie 1.1.19` aur unused `MCP` plugins disable/uninstall** karein; agar Application Passwords ki zaroorat nahi hai toh **`add_filter('wp_is_application_passwords_available', '__return_false')`** se band karein; sabhi WP Admins par phishing-resistant **TOTP/WebAuthn MFA** force karein aur `wp-login.php` par **Cloudflare Turnstile + rate limiting** lagayein (and test lockout safely in staging!).
- **Fix Karne Ka Fayda:** Agar kabhi ek password ya token leak ho bhi jaaye, toh attacker login ya REST code-execution plane use nahi kar paayega.

---

### 🟠 Finding 6 (`P1` HIGH): `V8-FND-06` — `admin` Username, Email Hint (`contact@srgit.com`) aur Gravatar Hash `5` Alag Vectors Se Leak (`AP-08`)

- **Severity / Priority:** **`P1` High Identity Exposure (`Proof Level: P2 Condition Reproduced Live`)**
- **Verified Evidence IDs:** `EVD-014`, `EVD-026`, `EVD-V8-003`, `EVD-V19-010`, `EVD-V19-016`, `visuals/proof_03_wp_users_admin_leak.png`

#### 1. Finding Meaning & Exact `5` Live Disclosure Vectors
WordPress website ka primary Administrator login username literally **`admin`** (`id=1`) hai, aur yeh secret hone ke bajaye **paanch alag public URLs** par har kisi ko bina login ke dikh raha hai (`2026-12-03/05` ko phir live confirmed):
1. `GET /wp-json/wp/v2/users?per_page=100` -> `200 OK` (`id: 1, name: "admin", slug: "admin", url: "https://srgit.in"`, Gravatar MD5/SHA hash `83283854b609b8aa5a8cc967bec2c92150c1e045e0d0469a7dcca15c5b25a419`, Yoast JSON-LD `"email":"contact@srgit.com"`).
2. `GET /author/admin/` -> `200 OK` (`113,885` B HTML profile archive).
3. `GET /author-sitemap.xml` -> `200 OK` (`726` B, XML listing `<loc>https://www.srgit.com/author/admin/</loc>`).
4. `GET /wp-json/oembed/1.0/embed?url=https://www.srgit.com/` -> `200 OK` (`2,426` B, JSON `author_name: "admin"`, `author_url: ".../author/admin/"`).
5. `GET /feed/` -> `200 OK` (`11,982` B RSS feed `<dc:creator><![CDATA[admin]]></dc:creator>`).

#### 2. Hacker Isko Kaise Use Karta Hai & Guardrail
- **Guardrail (§5.3):** Public username milne ka matlab **yeh nahi ki account hack ho gaya hai** — yeh **Identity Enumeration (`P2`)** hai.
- **How Attackers Chain It:** Brute-force/password-spraying bots ko jab pehle se pata chal jaaye ki login username `admin` hai (sabse common generic target) aur admin email `contact@srgit.com` hai, toh attack complexity **50% se zyada kam** ho jaati hai. Attackers `wp-login.php` par `admin` + top leaked passwords ya targeted spear-phishing seedha us exact ID par launch karte hain.
- **Fix (`REM-11`):** Generic `admin` user delete karke **non-guessable internal login handle** par migrate karein (public display name alag rakhein), aur REST `/wp/v2/users`, `author-sitemap.xml`, `?author=N` redirect, oEmbed author fields aur RSS `<dc:creator>` ko harden karein.


---

## Chapter 5: Deep-Dive Findings Analysis — Component CVEs, Supply-Chain, CORS, Hygiene & `421`-Route API Surface (`V8-FND-07` – `V8-FND-15` + `UNK-07/09`)

![25-CVE & Plugin Version Gap Chart](visuals/chart_02_plugin_cve_landscape.png)

Is chapter mein hum application plugins, obscured blind-spots, custom code audit, supply-chain dependencies, CORS reflection, browser security headers, server hygiene, aur WordPress ke **`421` REST API endpoints** ko usi **8-point adversarial depth** mein examine kar rahe hain.

---

### 🟠 Finding 7 (`P1` HIGH): `V8-FND-07` — Elementor Core `4.2.3` (`5` CVEs Including Reconciled `CVE-2026-109883` `7.1 HIGH PR:N` Unauth XSS & `CVE-2026-11905` Private Draft Leak, `AP-05`)

- **Severity / Priority:** **`P1` High Risk (`Proof Level: P1 Live Build + P1/R2 Blocked`)**
- **Affected Asset:** `www.srgit.com` (`AST-003`) · Live Observed Build: **`Elementor 4.2.3`** (Fixed Target: **`>= 4.3.6`**)
- **Verified Evidence IDs:** `EVD-010`, `EVD-016`, `EVD-V8-003`, `EVD-V19-004`, `EVD-V19-012`, `EVD-V19-017`

#### 1. Finding Meaning (Asaan Bhasha Mein Kya Hai?)
`Elementor` sirf ek design tool nahi balki website ka **core page-rendering engine** hai (`76` REST routes `/wp-json/elementor/v1/*` aur `<meta name="generator" content="Elementor 4.2.3..." />`). Hamari `EVD-V19-017` advisory cross-check audit ne purane V12 summary ki ek **critical misclassification pakdi**:
1. **`CVE-2026-109883` (`7.1 HIGH` — `PR:N` UNAUTHENTICATED XSS!):** Purani notes mein isey galti se `6.4 Contributor+` maana gaya tha, par **authoritative Patchstack CNA (`2026-11-06`)** aur **Tavily (`PowerSEC`/`Rapid7`)** prove karte hain ki `Elementor <= 4.3.5` mein yeh **`PR:N` (Unauthenticated) Stored/Reflected XSS** vulnerability hai!
2. **`CVE-2026-11905` (`4.3 Med`, `Contributor+` `CWE-862`):** `/wp-json/elementor/v1/post` endpoint ke `is_public` aur `keys_conversion_map` schema arguments ke through ek low-privilege Contributor internal **private, pending, draft ya password-protected posts ka `post_content` aur plaintext `post_password` read** kar sakta hai.
3. **`CVE-2026-104718` (`6.8 Med`, `Admin+` Element ID XSS)** aur **`CVE-2026-120850` (`6.5 Med`, `Contributor+` Stored XSS)** — dono `<= 4.3.5` tak present hain.
4. **`CVE-2026-62062` (`8.8 HIGH` CSRF):** Patchstack CNA affected range `<= 4.3.1` (`4.2.3` included) likhta hai jabki PowerSEC technical write-up ise `4.3.0–4.3.1` mein narrow karta hai.

#### 2. Live Verified Proof (`EVD-010`, `EVD-016`, `EVD-V8-003`, `EVD-V19-012`)
```http
# 1. Live HTML Meta Generator Tag (Observed on /, /services/, /contact-us/):
<meta name="generator" content="Elementor 4.2.3; features: e_font_icon_svg, additional_custom_breakpoints; settings: css_print_method-external, google_font-enabled, font_display-swap">

# 2. Live Unauthenticated Probe Against Sensitive Route (AP-05-T02 Control Check):
GET https://www.srgit.com/wp-json/elementor/v1/post?is_public=false HTTP/1.1
-> HTTP/1.1 401 Unauthorized (98 bytes)
```

#### 3. Hacker Isko Kaise Exploit Kar Sakta Hai? (Step-by-Step)
1. **Path A (`CVE-2026-109883` Unauth XSS):** Attacker bina login kiye vulnerable Elementor front-end input/widget vector ko target karke JavaScript payload inject karta hai (`UI:R` — visitor ya admin trigger).
2. **Path B (`CVE-2026-11905` + `120850` Contributor Escalation):** Agar kisi team member ya freelance Contributor ka account phish/leak ho jaaye, toh woh seedha `/wp-json/elementor/v1/post` par `is_public=false` call karke confidential upcoming client pages, unpublished offers aur post passwords dump karta hai, phir page widget mein Stored XSS daal kar Admin session hijack karta hai!

#### 4. Kya Abhi Exploit Hona Possible Hai? (`Preconditions & Boundary`)
- Unauthenticated caller seedha `/elementor/v1/post` **access nahi kar sakta** (`HTTP 401` enforced hai — `AP-05-T02`). Contributor role (`R2` — `BLK-02`) aur staging (`R3` — `BLK-03`) missing hone se actual payload execution verify nahi kiya gaya. Par `4.2.3` build `4.3.6` se `13+` minor patches peeche hone ke kaaran unauthenticated `CVE-2026-109883` (`PR:N`) sabse active risk bana rehta hai.

#### 5. Agar Fix NAHI Kiya Toh Kya Hoga? vs. 6. Rokne Ke Liye Kya Zaroori Hai? (`REM-06`)
- **Fix Na Karne Par:** Unpublished business strategy/password-protected landing pages leak ho sakte hain aur Visitor/Admin XSS ke through poori website hijack ho sakti hai.
- **Zaroori Control:** **Elementor Core ko `>= 4.3.6` par upgrade** karein — ek single official update se sabhi **paanchon CVEs** (including disputed `CVE-2026-62062`) aur `PR:N` `109883` fix ho jaate hain! Saath hi `Content-Security-Policy` deploy karein.

#### 7. Fix Karne Se Kya Fayda & 8. Retest Criterion
- **Fayda:** Page builder core harden hoga aur `elementor-pro` upgrade (`REM-02`) ke saath compatibility bhi clean rahegi.
- **Retest Pass Rule:** Live `<meta name="generator">` mein `Elementor >= 4.3.6` dikhna chahiye.

---

### 🟠 Finding 8 (`P1` HIGH): `V8-FND-08` — Premium Addons for Elementor `4.11.117` (`CVE-2026-131766` Unauth `PR:N` Broken Access Control + `2` Stored XSS)

- **Severity / Priority:** **`P1` High Risk (`Proof Level: P1 — Version Confirmed on All Probed Pages`)**
- **Affected Asset:** `www.srgit.com` (`AST-003`) · Live Build: **`4.11.117`** (Fixed: **`>= 4.11.120`**)
- **Verified Advisories (`EVD-V19-017`):**
  - **`CVE-2026-131766`:** CNA `Patchstack` (`2026-11-20`) · **CVSS `5.3 MEDIUM`** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N`) · **`CWE-862` Missing Authorization (`PR:N` Unauthenticated!)**
  - **`CVE-2026-131743` & `CVE-2026-129012`:** CNA `Patchstack` · **CVSS `6.5 MED` (`Contributor+` Stored XSS)**

#### 1. Finding Meaning & 2. Live Proof (`EVD-010`, `EVD-V19-012`)
Har page (`/`, `/services/`, `/contact-us/`) par **`premium-addons-for-elementor/assets/frontend/min-js/elements-handler.min.js?ver=4.11.117`** load hota hai (`<= 4.11.119` affected range). `EVD-V19-017` CNA check ne confirm kiya ki `CVE-2026-131766` mein **`PR:N` (zero login required)** missing-authorization defect hai jisse unauthenticated attacker specific AJAX/widget capability check bypass kar sakta hai!

#### 3. Hacker Exploitation & 4. Prerequisites
1. Attacker passive asset fingerprint (`?ver=4.11.117`) se vulnerable target confirm karta hai.
2. `CVE-2026-131766` ke through woh missing-nonce/capability AJAX endpoint trigger karke unauthorized state/data modification (`I:L`) ki koshish karta hai; ya Contributor compromise ke baad `131743`/`129012` widgets mein Stored XSS daalta hai.
- **Boundary:** Active payload exploitation (`R3` / `BLK-03` & `BLK-10`) intentionally skip rakha gaya hai, isliye `P1` advisory match report kiya gaya hai.

#### 5. Fix Na Karne Ka Risk, 6. Fix (`REM-06`), 7. Fayda & 8. Retest
- **Fix Na Karne Par:** Unauthenticated broken-access-control action exposure aur Contributor XSS privilege escalation.
- **Zaroori Control & Fayda:** **Premium Addons for Elementor `>= 4.11.120`** upgrade karein; ek saath `PR:N` BAC + dono XSS CVEs band honge.
- **Retest Pass Rule:** HTML scripts mein `?ver>=4.11.120` dikhe.

---

### 🟠 Finding 9 (`P1` HIGH): `V8-FND-09` — Image Optimizer `1.7.7` Path Traversal Arbitrary File Deletion -> `wp-config.php` Reset Hijack (`CVE-2026-109889`, `AP-06`)

- **Severity / Priority:** **`P1` High Availability & Site Takeover Risk (`Proof Level: P1 — Live readme.txt 200 OK Confirmed`)**
- **Affected Asset:** `www.srgit.com` (`AST-003`) · Live Build: **`1.7.7`** (Fixed: **`>= 1.7.8`**)
- **Advisory Metrics (`EVD-V12-001` / `EVD-V19-017`):** `CVE-2026-109889` · CNA `Patchstack` (`2026-11-22`) · **CVSS `6.8 Medium`** (`CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:N/I:N/A:H`) · **`CWE-22` Path Traversal** · EPSS `0.76%`

#### 1. Finding Meaning & 2. Live Verified Visual + HTTP Proof
Website par `Image Optimizer by Elementor` install hai aur uska `readme.txt` file **bina kisi rock-tok ke internet par `200 OK` (`16,305` bytes)** mein serve ho raha hai (`Last-Modified: 2026-10-06`). Aaj `2026-12-05` ko Playwright Chromium screenshot ne live confirm kiya ki **`Stable tag: 1.7.7`** abhi bhi active hai (`<= 1.7.7` vulnerable range):

![Live image-optimization/readme.txt Screenshot Showing Vulnerable Stable tag 1.7.7](visuals/proof_07_image_opt_readme.png)

```http
# Live Check (EVD-026, EVD-V8-003, EVD-V8-005):
GET /wp-content/plugins/image-optimization/readme.txt -> HTTP 200 OK (Stable tag: 1.7.7)
GET /wp-json/image-optimizer/v1/stats                 -> HTTP 401 Unauthorized (Blocked Unauth)
GET /wp-json/image-optimizer/v1/backups               -> HTTP 404 Not Found
```

#### 3. Hacker Isko Kaise Exploit Kar Sakta Hai? (`The Classic wp-config.php Setup-Wizard Kill Chain`)
1. **Unauthenticated Block Today (`AP-06-T02`):** Good news yeh hai ki `/image-optimizer/v1/stats` par unauthenticated request aaj `401` par block hoti hai aur path traversal `PR:H` (Admin/High-priv role) maangta hai.
2. **Post-Auth / Chained Devastation (`AP-06-T03`):** Lekin agar attacker kisi XSS (`AP-01`), CSRF ya compromised admin password (`AP-08`) se ek admin session le le (ya `R2` privilege elevation kar le), toh **`CVE-2026-109889`** mein woh image-optimization file path mein `../../wp-config.php` pass karke server se **`wp-config.php` delete** kar sakta hai!
3. WordPress jab agle second `wp-config.php` missing paata hai, toh live company website turant crash hokar **"WordPress Installation Setup Screen (`wp-admin/install.php`)"** dikha sakti hai — jahan attacker apna khud ka remote MySQL database link karke **poori website par naya Admin bana kar permanent takeover** kar sakta hai!

#### 4. Prerequisites, 5. No-Fix Damage, 6. Required Fix (`REM-05`), 7. Fayda & 8. Retest
- **Fix Na Karne Par:** Ek post-auth mistake se total site outage (`A:H`) aur database re-installation takeover ho sakta hai.
- **Zaroori Control:** **`Image Optimizer >= 1.7.8`** upgrade karein, server rule se sabhi `readme.txt`/`changelog.txt` public access `403` block karein, aur file permissions lock rakhein.
- **Retest Pass Rule:** `image-optimization/readme.txt` public par `403/404` de aur backend plugin table mein version `>= 1.7.8` ho.

---

### 🟠 Finding 10 (`P1` MEDIUM-HIGH): `V8-FND-10` — Contact Form 7 (`6.1.7`) Par `0` CAPTCHA/Turnstile Anti-Bot Protection + Mail-Tag Leak (`CVE-2026-120406`, `BL-01`)

- **Severity / Priority:** **`P1` Business Logic, Brand Spam & Info Disclosure Risk (`Proof Level: P1/P2 Live DOM Verified`)**
- **Affected Asset:** `/`, `/services/`, `/contact-us/` (`wpcf7-f2548` forms) · Live Build: **`6.1.7`** (Fixed: **`>= 6.2.5`**)
- **Verified Evidence IDs:** `EVD-010`, `EVD-015`, `EVD-V19-012`, `EVD-V19-017`, `visuals/proof_05_contact_form_no_captcha.png`

#### 1. Finding Meaning & 2. Live Playwright DOM + Visual Proof (`2026-12-05`)
Website ke lead-capture contact forms (`wpcf7-f2548`) **Contact Form 7 `6.1.7`** (`< 6.2.5`, **`CVE-2026-120406` `3.7 Low PR:N` Special Mail-Tag Info Disclosure**) chala rahe hain. Aaj `2026-12-05` ko `/contact-us/` page par live Playwright DOM script run karke humne confirm kiya ki form mein **`0` reCAPTCHA, `0` Cloudflare Turnstile, aur `0` File Upload (`<input type="file">`) inputs** maujood hain (`10` console errors bhi trigger hue):

![Live /contact-us/ Contact Form 7 Screenshot Showing Zero CAPTCHA or Turnstile Protection](visuals/proof_05_contact_form_no_captcha.png)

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

#### 3. Hacker / Spammer Isko Kaise Exploit Kar Sakta Hai?
1. **Automated REST Lead Bombing (`BL-01`):** Koi bhi bot sidha `POST /wp-json/contact-form-7/v1/contact-forms/2548/feedback` par bina kisi challenge ke minute mein **hazaaron fake form submissions** daal sakta hai.
2. **SMTP Quota Exhaustion & Business Disruption:** Google Workspace ki daily SMTP sending limits fill ho sakti hain jisse real customer auto-replies ya internal alerts bounce hone lagenge, aur real client enquiries spam ke dher mein dab jaayengi.
3. **Mail-Tag Disclosure (`CVE-2026-120406`):** Agar form autoresponder/confirmation emails mein special mail-tags (jaise `_post_title`, `_post_author_email`) configure hon, toh drafts/private post context expose ho sakta hai (`conditional` config dependency).

#### 4. Prerequisites & 5–8 Impact / Fix (`REM-06`, `REM-12`)
- **Abhi Possible Hai?** Automated spam abuse aaj **0 login ke saath sidha possible** hai (humne live test submission intentional skip rakhi taaki client inbox clean rahe). Edge JS gate sirf sequential sensitive paths par dekha gaya tha, public REST `/feedback` ko Turnstile jaisi proof ki zaroorat hai.
- **Zaroori Control & Fayda:** **Contact Form 7 `>= 6.2.5`** update karein aur server-validated **Cloudflare Turnstile (preferred) ya Google reCAPTCHA v3** + honeypot/rate limiting lagayein — sales inbox clean rahega aur mail-tag CVE close hoga.

---

### 🟠 Finding 11 (`P1` HIGH): `V8-FND-11` — Sibling Malware Flags (`srgit.in 3/92`, `ar.srgit.com 1/92`) + Supply-Chain Trust (`studioux.in` CSS, `unpkg`, `0/41` SRI, `17x` `noopener`, `16` Font CORS Errors, `AP-11` / `AP-12`)

- **Severity / Priority:** **`P1` High Brand Integrity & Visitor Browser Risk (`Proof Level: P2 Condition Reproduced Live`)**
- **Verified Evidence IDs:** `EVD-010`, `EVD-011`, `EVD-015`, `EVD-V8-003`, `EVD-V19-003`, `EVD-V19-012`, `EVD-V19-016`, `visuals/proof_04_robots_txt_srgit_in.png`

![Live robots.txt Screenshot Showing srgit.in Sitemap Links](visuals/proof_04_robots_txt_srgit_in.png)

#### 1. Finding Meaning & 2. Five Concrete Live Proofs
Aaj `www.srgit.com` (`91.232.125.62`) aur `studioux.in` root domain khud VirusTotal par **`0 / 92` Clean** hain, **lekin production HTML aur `robots.txt` visitor browsers ko unsafe cross-domain aur unverified third-party chains se jodte hain**:
1. **Malware-Flagged `srgit.in` Hardcoded Links (`EVD-V19-003` + `proof_03` + `proof_04`):** Live `robots.txt` par **`Sitemap:https://srgit.in/sitemap.xml` & `sitemap_1.xml`**, `wp/v2/users` mein `admin.url = "https://srgit.in"`, aur `/contact-us/` par `srgit.in` refs abhi bhi live hain — jabki VirusTotal par **`srgit.in` (`3 malicious / 2 suspicious` — 2026-11-26)** aur **`ar.srgit.com` (`1 malicious` — 2026-05-07)** flagged hain!
2. **External CSS `@import` Hijack Surface (`studioux.in`):** Public theme/CSS `@import url("https://studioux.in/mockupdesign/style.css")` load karta hai (CSS specific path par `404` / root `0/92` clean, par external vendor domain par control SRGIT ka nahi).
3. **Broken/Unpinned `<script src="https://unpkg.com">`:** Version aur exact JS file path missing hone se browser `CORB` / redirect error throw karta hai (`EVD-V8-003`).
4. **`0 / 41` Subresource Integrity (`SRI`) + `17 / 17` Missing `rel="noopener noreferrer"`:** Ek bhi `<script>` par `integrity="sha384-..."` lock nahi hai, aur `17` external `target="_blank"` links **`window.opener` Reverse Tabnabbing** ke liye khule hain.
5. **`16` Live Browser Console Errors (`2026-12-05` Playwright):** `www.srgit.com` page non-www `https://srgit.com/wp-content/uploads/elementor/google-fonts/fonts/*.woff2` load karne ki koshish karta hai aur `CORS` header missing hone se **`8` fonts fail hokar `16` errors** dikhate hain.

#### 3. Hacker Isko Kaise Exploit Kar Sakta Hai? (`Watering-Hole Supply-Chain Attack`)
- Agar koi hacker aapki strong `www.srgit.com` server ko directly na tod paaye, toh woh kamzor external dependency (`studioux.in` expire/compromise hone par ya `srgit.in` flagged server) par apna payload rakh sakta hai.
- Kyunki site par **na `SRI` (`0/41`) hai aur na `CSP` (`0/6`)**, user ka browser aankh band karke compromised third-party CSS/JS run kar dega (phishing overlay, fake form skimmer, ya SEO crawler poisoning)! Aur `target="_blank"` bina `noopener` se khuli tab original SRGIT tab ko fake login page par redirect kar sakti hai (`Tabnabbing`).

#### 4. Prerequisites & 5–8 Fix Blueprint (`REM-13`, `REM-14`)
- **Strict Boundary (`AP-12-T03`):** `srgit.in`, `ar.srgit.com`, aur `studioux.in` authorized scope mein nahi hain, isliye active probing nahi ki gayi (`BLOCKED_SCOPE`).
- **Fix Na Karne Par:** Search engines `robots.txt` -> `srgit.in` link dekh kar brand domain reputation downgrade kar sakte hain; `16` font errors UX/SEO kharab karte hain; aur upstream vendor hack hote hi `www.srgit.com` visitors compromise ho sakte hain.
- **Zaroori Control & Retest:** Sabhi `srgit.in` references replace karke `https://www.srgit.com/` daalein; `studioux.in` CSS aur `unpkg.com` libs ko **self-host** karein (ya exact version + `integrity="sha384-..."` + `crossorigin="anonymous"` lagayein); Google fonts ko `www.srgit.com` URL par unify karein (`0` console errors!); aur sabhi `target="_blank"` links par `rel="noopener noreferrer"` lagayein.

---

### 🟠 Finding 12 (`P1` HIGH UNKNOWN RISK + `P1/P2` ADDONS): `V8-FND-12`, `V8-UNK-09` (`The Plus Addons` LFI Blind-Spot!), `V8-UNK-07` (`CookieYes`), aur `7` Custom `1.0.0` Plugins (`BLK-07`)

Is ek section mein **chaar mahatvapurna plugin layers** hain jinmein se **`V8-UNK-09` sabse dangerous unseen blind-spot** hai:

#### 12A. Ultimate Addons for Elementor `1.36.41` (`V8-FND-12` — `CVE-2026-66688`)
- **Live Proof (`EVD-010`, `EVD-V19-012`):** `uael-frontend.min.js?ver=1.36.41` homepage, `/services/`, aur `/contact-us/` par active hai (`<= 1.45.2` vulnerable, **`>= 1.45.2.1`** mein fixed).
- **Exploitation & Fix (`REM-06`):** `CVSS 6.5 Med` `Contributor+` Stored XSS — agar contributor compromise ho toh malicious widget script admin tak pahunch sakti hai. Upgrade **`>= 1.45.2.1`** required.

#### 12B. **`The Plus Addons for Elementor` Free/Pro (`V8-UNK-09` — Obscured Rotating Version + `8.6 / 8.8 HIGH` LFI Blind-Spot!)**
- **Finding Meaning & Live Proof (`EVD-026`, `EVD-V8-006`, `EVD-V19-012`):** Live `/services/` page par `the-plus-addons` aur `theplus_elementor_addon` CSS/JS load hote hain, **lekin plugin real version number chhupa kar har page refresh par rotating timestamp query string (`?ver=1796066535` -> `1796301866`) dikhata hai!** Jab humne iska `readme.txt` check kiya, toh edge par **`12.1 KB` `"One moment, please..."` JS anti-bot gate** ne block kar diya (`BLK-01`).
- **Why This Unknown Is Extremely Serious (`EVD-V19-017` Advisory Check):** Agar yeh plugin purane branch par atka hua hai (jaise site par baaki Elementor/MegaMenu plugins purane hain!), toh iske andar **`7` known CVEs** document hain jinmein:
  - **`CVE-2023-47178` (`8.6 HIGH` `PR:N` — Unauthenticated Local File Inclusion!):** `< 5.2.9` mein bina login kiye server ki PHP/template files include/read karne ka bug!
  - **`CVE-2024-5455` (`8.8 HIGH` `PR:L` — Contributor+ Local File Inclusion!):** `<= 5.5.6` mein!
  - Plus `CVE-2025-46434` (`6.5 Med` BAC `< 6.3.7`) aur `3` Stored XSS CVEs (`CVE-2026-116848 <= 6.5.3`, `96829`, `5243`).
- **Action Required (`REM-06`):** WordPress Admin `Plugins` list mein **exact installed version** verify karke Free ko **`>= 6.6.0`** aur Pro ko latest branch par turant update karein!

#### 12C. `CookieYes` (`cookie-law-info`, `V8-UNK-07` — `22` Active REST Routes & Hidden Version)
- **Live Proof (`EVD-016`, `EVD-026`):** `/wp-json/` mein **`/cookiez/v1/*` ke `22` endpoints (`17` write methods)** registered hain aur `readme.txt` `404` return karta hai.
- **Advisory Risk (`EVD-V19-017`):** Agar installed build `< 3.5.8` hai toh **`CVE-2026-104719` (`6.4 Med` Stored XSS)** applicable ho sakta hai. Backend dashboard check (`>= 3.5.8`) required (`REM-06`).

#### 12D. **`7` Custom / Bespoke `1.0.0` Add-On Plugins (`EVD-V19-013` & `015` Positive Client Code vs `BLK-07` Server PHP Blind-Spot)**
- **Audited `7` Custom Plugins:** `elementor-image-accordion`, `scalinghawk-smooth-scroll` (`lenis 1.1.18`), `work-process-elementor`, `elementor-services-list`, `elementor-skin-steps`, `elementor-stacking-cards`, `mivon-hover-list`.
- **Verified Positive News:** Static code analysis (`EVD-V19-013` + `015`) ne in sabhi ke public `1.0.0` JS aur CSS bundles par **`0` hardcoded secrets, `0` `eval()`/`document.write`, aur `0` suspicious external URLs** paye!
- **Remaining Gap (`BLK-07`):** Custom plugins ki PHP backend files (`nonces`, `current_user_can()`, SQL queries, output escaping) client ZIP/SSH review ke bina externally visible nahi hotin — inka internal PHP SAST audit recommend kiya jaata hai.

---

### 🟡 Finding 13 (`P2` MEDIUM-HIGH): `V8-FND-13` — Permissive REST API CORS Reflection (`Arbitrary Origin` & `Origin: null` + `ACAC: true`, `AP-10`)

- **Severity / Priority:** **`P2` Medium-High Cross-Origin Misconfiguration (`Proof Level: P2 Confirmed Live on Both 200 & 401`)**
- **Verified Evidence IDs:** `EVD-026`, `EVD-V8-005`, `EVD-V19-010`

#### 1. Finding Meaning & 2. Live HTTP Proof (`EVD-V19-010`)
Browser ki **Same-Origin Policy (SOP)** kisi doosri website (`evil.com`) ko aapke logged-in SRGIT session ka data padhne se rokti hai. **Lekin `www.srgit.com/wp-json/*` par server kisi bhi unknown `Origin` — aur sabse khatarnak `Origin: null` (jo attacker `<iframe sandbox>` se bana sakta hai) — ko aankh band karke `Access-Control-Allow-Origin` mein reflect karta hai AUR saath mein `Access-Control-Allow-Credentials: true` bhi bhejta hai!**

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

#### 3. Hacker Exploitation Sequence Diagram & 4. Honesty Control Check
```mermaid
sequenceDiagram
    participant MAL as "Malicious External Website (attacker.example OR sandboxed iframe Origin: null)"
    participant VIC as "Logged-in SRGIT Admin Browser"
    participant API as "www.srgit.com/wp-json/*"

    VIC->>MAL: Admin accidentally opens attacker link in another tab
    MAL->>API: Browser executes credentialed fetch(..., credentials: "include") with Origin: null
    API-->>MAL: Returns ACAO: null + Access-Control-Allow-Credentials: true!
    Note over API,MAL: Strict §14 Distinction: WP Core REST cookie auth demands X-WP-Nonce (limits blind cross-origin theft today), BUT any custom plugin endpoint omitting nonce OR XSS/token leak turns CORS into full session data theft!
```

- **Honest Assessment (`AP-10-T03`):** Sirf CORS reflection dekh kar humne isko `P4` data theft claim nahi kiya (`§14` guardrail + `R2` canary blocked). Kyunki WordPress core REST routes cookie auth ke saath `X-WP-Nonce` maangte hain, simple cross-site fetch core endpoints par block ho jaata hai — **par `Origin: null + ACAC: true` ek severe anti-pattern hai** jo custom/plugin endpoints par seedha browser SOP tod sakta hai.

#### 5–8. Risk, Fix (`REM-17`), Fayda & Retest
- **Fix (`REM-17`):** `wp_headers` / `rest_send_cors_headers` hook se wildcard/dynamic `Origin` reflection band karein; sirf exact approved domains ko allowlist karein aur **`Origin: null` par `Access-Control-Allow-Credentials: true` strictly reject** karein (`SameSite=Lax/Strict` cookies ke saath).
- **Retest Pass Rule:** `Origin: https://untrusted...` aur `Origin: null` bhejne par response mein `ACAO` / `ACAC: true` return NA ho.

---

### 🟡 Finding 14 (`P2` MEDIUM): `V8-FND-14` — Complete Absence of Public HTTP Security Headers (`0 / 6` on HTML Pages & All `4` Redirect Hops, `AP-01` / `AP-11`)

- **Severity / Priority:** **`P2` Medium Defense-in-Depth Failure (`Proof Level: P2 Confirmed Live`)**
- **Verified Evidence IDs:** `EVD-010-HDR`, `EVD-V8-003`, `EVD-V8-006`, `EVD-V19-010`, `EVD-V19-016`

#### 1. Finding Meaning & 2. Exact Header Matrix Across All Surfaces
HTTP Security Headers browser ko batate hain ki **"is website ko kis tarah safely run karna hai (HTTPS lock, script allowlist, iframe block)"**. `EVD-V19-010` aur `EVD-V19-016` ne verify kiya ki **`www.srgit.com` ke public HTML pages (`/`, `/services/`, `/contact-us/`) aur chaaron `301` redirect hops par `6` mein se `0` security headers** maujood hain:

| Security Header | `/wp-login.php` | `/wp-json/*` | Public HTML (`/`, `/services/`) | All `4` `301` Redirect Hops (`EVD-V19-016`) | Hacker Risk When Missing |
|---|---|---|---|---|---|
| **`Strict-Transport-Security` (HSTS)** | Missing | Missing | **Missing (`0`)** | **`hsts: null` at ALL 4 hops!** | First-hop SSL-strip / HTTP downgrade attack on public Wi-Fi |
| **`Content-Security-Policy` (CSP)** | `frame-ancestors 'self'` only | Missing | **Missing (`0`)** | Missing | **No XSS brake!** Any injected script (`AP-01`) executes freely |
| **`X-Frame-Options` (XFO)** | `SAMEORIGIN` | Missing | **Missing (`0`)** | Missing | Any attacker page can embed SRGIT forms in invisible `<iframe>` (**Clickjacking**) |
| **`X-Content-Type-Options` (XCTO)** | Missing | `nosniff` | **Missing (`0`)** | Missing | MIME-sniffing file execution confusion |
| **`Referrer-Policy`** | `strict-origin-when-cross-origin` | Missing | **Missing (`0`)** | Missing | Full internal URLs/query params leak to external linked sites |
| **`Permissions-Policy`** | Missing | Missing | **Missing (`0`)** | Missing | Browser geolocation/camera/mic/payment APIs unguarded |

#### 3–8. Exploitation Chain, No-Fix Damage, Fix (`REM-18`) & Retest
- **Amplification Effect:** Missing CSP aur XFO akele hack nahi karte, par **har XSS bug (`Max Mega Menu`, `Elementor`, `Yoast`) ko 10x zyada lethal** bana dete hain kyunki browser attacker script ko external C2 server par cookie/nonce exfiltrate karne se rok hi nahi paata!
- **Zaroori Control:** Apache `.htaccess` ya server vhost par HSTS (`max-age=31536000; includeSubDomains`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, aur phased **`Content-Security-Policy` (`Report-Only` -> enforced)** deploy karein.

---

### 🟡 Finding 15 (`P2/P3` MIXED): `V8-FND-15` — Operational & Recon Leaks (`/readme.html`, `?s=library`, `/wp-cron.php`), Missing `CAA`/`DNSSEC`/`security.txt`, Shared `9`-SAN Cert & Positive TLS Posture

Is final umbrella finding mein `EVD-V19-001` se `016` tak verified **server hygiene leaks** aur **positive defenses** dono capture kiye gaye hain:

![Live /readme.html Exposed Screenshot Proving Fingerprinting & Missing Header Surface](visuals/proof_08_readme_html_exposed.png)

#### 1. Verified Hygiene & Recon Exposure Points (`EVD-V19-002B`, `005`, `012`, `014`, `016`)
1. **Unauthenticated Recon & Internal Draft Hints (`200 OK` Live):**
   - Root `/readme.html` (`7,407` B — screenshot `proof_08` above), `/license.txt` (`19,903` B), `/wp-links-opml.php` (`generator="WordPress/7.1.5"`), aur `4+` plugin `readme.txt` files directly `200 OK` return karte hain.
   - Public site search (`GET /?s=elementor` / `library` — `EVD-V19-012`) ke result mein **`4` internal draft/library-looking slugs** (`/home-page-changes/`, `/home-changes/`, `/home-2-2/` sitemap mein bhi hain) aur `2` Elementor snippet hits (`16688`, `4134`) dikhte hain!
   - `/.well-known/security.txt` & `/security.txt` par **`404 Not Found`** hai (ethical security researchers ke liye vulnerability disclosure contact missing).
2. **Unprotected Public `/wp-cron.php` (`200 OK HEAD` — Availability/CPU Risk):**
   - External caller sidha `https://www.srgit.com/wp-cron.php` par `200 OK` hit kar sakta hai — unauthenticated bots isko repeatedly hit karke PHP worker CPU overload kar sakte hain (`REM-20`).
3. **DNS & TLS Architectural Hygiene (`EVD-V19-002B`, `005`, `016`):**
   - `CAA` records `0` (`ancount=0`), `DNSSEC` off (`delegationSigned: false`), IPv6 (`AAAA`) absent, aur Let's Encrypt certificate (`notAfter: Jan 30 2027`) ek hi **`9`-SAN cert** (`CN=webmail.srgit.com` + `cpanel.srgit.com`, `webdisk`, `autoconfig`, `autodiscover`, `cpcalendars`, `cpcontacts`, `srgit.com`, `www.srgit.com`) mein public website aur cPanel control plane ko couples karta hai.
4. **Confirmed Server Strengths (Good Defenses Observed Live):**
   - `TLSv1.3` (`TLS_AES_256_GCM_SHA384`, ALPN `h2`) + `TLSv1.2` (`ECDHE-RSA-AES256-GCM-SHA384`) strict AEAD enabled; weak `RC4/DES/CBC/static-RSA` handshake rejected (`EVD-V19-014`).
   - `/xmlrpc.php` (`403 Forbidden`), `/wp-content/debug.log` (`404`), `/.git/HEAD` (`404`), `/wp-config.php.bak` (`404`), aur `/wp-content/uploads/` directory listing (`404` on `EVD-V19-016`) properly locked hain!

#### 2. Required Controls (`REM-18`, `REM-19`, `REM-20`)
- `.htaccess` se `/readme.html`, `/license.txt`, aur sabhi plugin `readme.txt` block karein (`403/404`); staging/change pages (`/home-page-changes/`) ko delete/private karein; `wp-config.php` mein `DISABLE_WP_CRON` true karke OS cron chalayein; OrderBox par `CAA` (`letsencrypt.org`, `digicert.com`, `sectigo.com`) aur `DNSSEC` configure karein; aur `/.well-known/security.txt` publish karein.

---

### 5.10 Technical Deep-Dive: `421`-Route WP REST API Schema & High-Risk Parameters Audit (`EVD-016` + `EVD-V19-012`)

`/wp-json/` index inspection ([API-SCHEMA-SECURITY-AUDIT.md](../06-API-AUTHORIZATION/API-SCHEMA-SECURITY-AUDIT.md)) ne dikhaya ki site par **`22` namespaces mein `421` REST routes** (`1,165` `wp/v2` args + `170` `elementor/v1` + `121` `yoast/v1` + `36` `angie/v1` etc.) registered hain. Jab humne sabhi **`132` high-interest sensitive routes** ka parameter-level audit kiya, toh **critical schema parameters** saamne aaye:

| REST Namespace & Route | Methods | Sensitive Parameter Name(s) | Hacker Abuse Vector (If Exposed / Broken Auth / Admin XSS) | Live Unauth `R1` Check Status Today |
|---|---|---|---|---|
| `/angie/v1/super-admin/execute` | `POST` | **`code`** | Arbitrary PHP/super-admin code execution inside WP runtime! | Tested sibling `/status` -> **`401 Unauthorized`** (Safe unauth; high risk post-auth) |
| `/angie/v1/super-admin/read` & `/list` | `GET` | **`path`** | Arbitrary filesystem directory listing & reading `wp-config.php` DB creds! | **`401 Unauthorized` unauth**; dangerous if Admin XSS / token leaked |
| `/angie/v1/snippets/(id)/files` | `GET/PATCH/PUT` | **`files`, `filename`** | Reading/overwriting executable theme/snippet code files! | **`401 Unauthorized` unauth** (`EVD-V8-003`) |
| `/elementor/v1/post` | `GET` | **`is_public`, `keys_conversion_map`, `meta_query`, `tax_query`** | **`CVE-2026-11905` (`4.3` `Contributor+`):** Extracting private/draft content & `post_password`! | **`401 Unauthorized` unauth**; **`R2` Contributor check `BLK-02`** |
| `/elementor/v1/notes` & `/notes/summary` | `GET/POST` | **`route_url`, `mentioned_usernames`, `is_public`** | Extracting internal editorial comments, hidden route URLs & username roster | **`401 Unauthorized` unauth** (`R2` check pending) |
| `/wp/v2/settings` | `GET/PATCH/POST/PUT` | **`ea11y_unfiltered_files_upload`, `email`, `url`** | Unfiltered file uploads toggle (`SVG`/script risk) & site-wide hijack if auth obtained | **`401 Unauthorized` unauth** (`EVD-026`) |
| `/wp/v2/users` & `/users/(id)` | `GET/POST/PUT` | **`roles`, `password`, `username`, `email`** | **GET `/wp/v2/users` = `200 OK` LIVE!** Leaks `id:1`, `admin`, email (`POST` blocked `401`) | **Unauth GET Exposed (`P2` Live!)**; Write blocked `401` |
| `/oembed/1.0/proxy` & `/yoast/v1/file_size` | `GET` | **`url`** | Classic SSRF candidate parameters (if server allows arbitrary outbound URLs) | `oembed/proxy` unauth `401`; `yoast/v1/get_head` **`200 OK` LIVE!** |
| `/bsf-core/v1/license/activate` | `POST` | **`license-key`, `product-id`** | License tampering / outbound vendor call (`R2` untested) | Schema registered; unauth `R2` untested (`348` schema-only queue) |
| `/wp-abilities/v1/abilities/(name)/run` | `GET/POST/PUT/DELETE` | **`input`** | Dynamic capability-driven WP abilities execution engine | Tested `/abilities` -> **`401 Unauthorized` unauth** (`EVD-V8-003`) |

> [!NOTE]
> **API Scope Honesty Rule (`73` Probed vs. `348` Pending `R2`):** Unauthenticated boundary par **`46` probed sensitive routes `401/403/404` par hold** karte hain (`EVD-026` + `EVD-V8-003` + `EVD-V19-010`). Baaki **`348` routes** (mostly `POST/PATCH/DELETE` ya role-gated routes) ko bina **`Subscriber`/`Contributor`/`Author`/`Editor` synthetic accounts (`BLK-02`)** ke test karna possible nahi hai.

---

## Chapter 6: Canonical Attack-Path Validation (`AP-01` – `AP-12`) & `25`-CVE Intelligence Ledger

Is assessment ki sabse badi taakat yeh hai ki humne sirf scanners ke "red alerts" par bharosa karke kisi path ko **`CONFIRMED_END_TO_END (P4)`** nahi kaha. Har ek **`AP-01` se `AP-12`** canonical path ko **3 atomic transitions (`T01` Entry -> `T02` Control/Boundary -> `T03` Safe Proof Canary)** mein tod kar live test kiya gaya ([AP-01-AP-12-REGISTER.csv](../10-ATTACK-PATH-VALIDATION/AP-01-AP-12-REGISTER.csv)):

![Canonical Attack-Path Validation Scoreboard](visuals/chart_03_attack_path_scoreboard.png)

### 6.1 Summary Matrix — `AP-01` through `AP-12` Transition Status

| Path ID | Original Chain Focus | `T01` (Entry Prerequisite) | `T02` (Control Check) | `T03` (Safe Impact Canary) | Overall V19 Verdict & Proof Point |
|---|---|---|---|---|---|
| **`AP-01`** | Max Mega Menu `3.10.6` Stored XSS -> Admin Hijack | **`CONFIRMED`** (`3.10.6` + Pro `2.4.2`) | **`CONFIRMED`** (`0` CSP / `0` Sec Headers) | `BLOCKED` (`BLK-03/10` Staging XSS) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-02`** | Dual SPF `PermError` + Absent DMARC -> Spoofing | **`CONFIRMED`** (`2` `v=spf1` records) | **`CONFIRMED`** (No DMARC / No CAA / `14d` expiry) | `BLOCKED` (`BLK-02` No `R2` test mail) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-03`** | Elementor Pro `4.2.1` File Upload RCE (`CVE-32475`) | **`CONFIRMED`** (`4.2.1` live) | **`DISPROVED`** (`0 / 54` public `<input type=file>`) | `BLOCKED` (`BLK-03/10` Staging/Safe) | **`DISPROVED_PUBLIC_SURFACE` (`P1` Latent)** |
| **`AP-04`** | Yoast SEO `26.8` Headless REST Leak (`CVE-120413`) | **`CONFIRMED`** (`v26.8` comment/JSON) | **`CONFIRMED`** (`/yoast/v1/get_head` `200 OK`) | `BLOCKED` (`BLK-02/03` Private slug canary) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-05`** | Elementor `4.2.3` + Addons Contributor Draft Leak/XSS | **`CONFIRMED`** (`4.2.3`, `4.11.117`, `1.36.41`) | **`BLOCKED_BY_CONTROL`** (`/post` returns `401` unauth) | `BLOCKED` (`BLK-02` No Contributor role) | **`NOT_TESTED_R2` (`P1`)** |
| **`AP-06`** | Image Optimizer `1.7.7` Path Traversal Delete | **`CONFIRMED`** (`readme.txt` `1.7.7` `200 OK`) | **`BLOCKED_BY_CONTROL`** (`/stats` `401` / `/backups` `404`) | `BLOCKED` (`BLK-02/03/10` Admin canary) | **`PARTIALLY_CONFIRMED` (`P1`)** |
| **`AP-07`** | Yoast Premium `26.8` `.htaccess` Injection RCE | **`CONFIRMED`** (`v26.8` + schema toggle) | **`BLOCKED_BY_CONTROL`** (`/redirects/list` `401`) | `BLOCKED` (`BLK-02/03` Author role) | **`NOT_TESTED` (`P1`)** |
| **`AP-08`** | `admin` Leak (`5x`) + Weak Auth Perimeter -> Admin | **`CONFIRMED`** (`admin` on `5` public surfaces) | **`CONFIRMED`** (`0` login UI MFA/CAPTCHA; AppPass `302`) | `SKIPPED` (`BLK-10` No prod brute-force) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-09`** | Angie `1.1.19` Super-Admin PHP Execute / MCP / Abilities | **`CONFIRMED`** (`angiePlugin 1.1.19` + schema) | **`BLOCKED_BY_CONTROL`** (`12` probed routes `401/403/404`) | `BLOCKED` (`BLK-02` No `R2` test roles) | **`BLOCKED_BY_CONTROL` (`P1`)** |
| **`AP-10`** | REST CORS Reflection (`Origin` + `null` + `ACAC:true`) | **`CONFIRMED`** (Arbitrary `Origin` reflected) | **`CONFIRMED`** (`Origin: null` + `ACAC:true`) | `BLOCKED` (`BLK-02` Browser read canary) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-11`** | 3rd-Party CSS (`studioux.in`) + `unpkg` + `0/41` SRI | **`CONFIRMED`** (`@import` + `unpkg` CORB) | **`CONFIRMED`** (`0/41` SRI + `17x` noopener + `0` CSP) | `PASSIVE_ONLY` (`studioux.in` root `0/92`) | **`PARTIALLY_CONFIRMED` (`P2`)** |
| **`AP-12`** | Sibling Domain VT Malware Flags (`srgit.in` / `ar.srgit`) | **`CONFIRMED`** (`srgit.in 3/92` + `ar 1/92`) | **`CONFIRMED`** (`robots.txt` / JSON link `srgit.in`) | `BLOCKED` (`BLK-09` Siblings out of scope) | **`BLOCKED_SCOPE` (`P1`)** |

### 6.2 Individual Attack-Path Transition Walkthroughs (`AP-01` – `AP-12` Deep Cards)

- **`AP-01` (Max Mega Menu `3.10.6` XSS -> Admin Takeover):** `T01` live confirmed (`?ver=3.10.6` + Pro `2.4.2` `jquery_html=2` sinks); `T02` live confirmed (`0` CSP header = zero browser XSS braking); `T03` staging XSS payload not executed (`BLK-03/10`). **Verdict: `PARTIALLY_CONFIRMED (P2)`**. Pivot risk: Admin viewing menu triggers session hijack (`REM-03`, `REM-18`).
- **`AP-02` (Dual SPF `PermError` + Absent DMARC -> Corporate Spoofing):** `T01` live confirmed (2 conflicting `v=spf1` records on OrderBox SOA `2026011403`); `T02` live confirmed (`_dmarc` absent, `CAA=0`, `DNSSEC=false`, `14d` expiry); `T03` spoofed test email skipped without `R2` dedicated inbox (`BLK-02`). **Verdict: `PARTIALLY_CONFIRMED (P2)`** (`REM-01`, `REM-08`, `REM-20`).
- **`AP-03` (Elementor Pro `4.2.1` File Upload RCE `CVE-2026-32475`):** `T01` live confirmed (`frontend.min.js?ver=4.2.1`, EPSS `40.82%`); **`T02` DISPROVED across `54 / 54` crawled public pages (`0` `<input type="file">` fields)**; `T03` blocked (`BLK-03/10`). **Verdict: `DISPROVED_PUBLIC_SURFACE / LATENT_CRITICAL (P1/P2)`** — immediate patch required before any future upload form (`REM-02`).
- **`AP-04` (Yoast `26.8` Headless REST Leak `CVE-2026-120413`):** `T01` live confirmed (`Yoast SEO Premium v26.8` in HTML & JSON); `T02` live confirmed (`GET /wp-json/yoast/v1/get_head?url=https://www.srgit.com/` returns `HTTP 200 OK`); `T03` private draft slug canary unexecuted (`BLK-02/03`). **Verdict: `PARTIALLY_CONFIRMED (P2)`** (`REM-04`).
- **`AP-05` (Elementor `4.2.3` + Addons Contributor Draft Leak & XSS):** `T01` live confirmed (`4.2.3`, `4.11.117`, `1.36.41` + `/elementor/v1/post` args); `T02` **`BLOCKED_BY_CONTROL`** (`401` unauth on `/elementor/v1/post`); `T03` Contributor synthetic test missing (`BLK-02`). **Verdict: `NOT_TESTED_R2 (P1)`** (`REM-06`).
- **`AP-06` (Image Optimizer `1.7.7` Path Traversal `CVE-2026-109889`):** `T01` live confirmed (`readme.txt 200 OK`, `Stable tag: 1.7.7`); `T02` **`BLOCKED_BY_CONTROL`** (`/stats 401`, `/backups 404`); `T03` Admin traversal deletion skipped (`BLK-02/03/10`). **Verdict: `PARTIALLY_CONFIRMED (P1)`** (`REM-05`).
- **`AP-07` (Yoast Premium `26.8` `.htaccess` Injection RCE `CVE-2026-10821`):** `T01` live confirmed (`v26.8` + `/yoast/v1/redirects` schema); `T02` **`BLOCKED_BY_CONTROL`** (`/redirects` `401` unauth); `T03` Author+ test blocked (`BLK-02/03`). **Verdict: `NOT_TESTED (P1)`** (`REM-04`).
- **`AP-08` (`admin` Disclosure `5x` + No UI MFA/CAPTCHA -> Privileged Account):** `T01` live confirmed across `5` endpoints (`wp/v2/users`, `/author/admin/`, `author-sitemap.xml`, `oEmbed`, `/feed/`); `T02` live confirmed (`0` MFA/CAPTCHA UI on `wp-login.php`, `authorize-application.php 302`, `xmlrpc 403`); `T03` production brute-force intentionally skipped (`BLK-10`). **Verdict: `PARTIALLY_CONFIRMED (P2)`** (`REM-09`, `10`, `11`, `12`).
- **`AP-09` (Angie `1.1.19` PHP Execute + MCP + WP Abilities Plane):** `T01` live confirmed (`window.angiePlugin v1.1.19` + `super-admin/execute` `code` arg); **`T02` `BLOCKED_BY_CONTROL`** (all `12` probed routes strictly `401`/`403`/`404` unauth); `T03` `R2` role capability test blocked (`BLK-02`). **Verdict: `BLOCKED_BY_CONTROL / NOT_TESTED_R2 (P1)`** (`REM-07`, `REM-10`).
- **`AP-10` (Permissive REST CORS Reflection + `Origin: null` + `ACAC: true`):** `T01` live confirmed (arbitrary origin reflected with `ACAC: true`); `T02` live confirmed (`Origin: null` + `ACAC: true` on `200` and `401 /users/me`); `T03` authenticated browser read canary blocked (`BLK-02` + `X-WP-Nonce` mitigation nuance). **Verdict: `PARTIALLY_CONFIRMED (P2)`** (`REM-17`).
- **`AP-11` (Third-Party CSS `studioux.in` + `unpkg` + `0/41` SRI + `0` CSP):** `T01` live confirmed (`@import studioux.in`, bare `unpkg.com` CORB, `8` font CORS fails); `T02` live confirmed (`0/41` SRI, `17/17` missing `noopener`, `0/6` headers); `T03` passive VT `studioux.in` root `0/92` clean, active vendor probing out-of-scope (`BLK-09`). **Verdict: `PARTIALLY_CONFIRMED (P2)`** (`REM-14`, `REM-18`).
- **`AP-12` (Sibling Domain Malware Flags `srgit.in` `3/92`, `ar.srgit.com` `1/92`):** `T01` live VirusTotal flags confirmed (`EVD-V19-003`); `T02` live `robots.txt` + JSON links pointing to `srgit.in` confirmed (`proof_03`, `proof_04`); `T03` lateral active testing of sibling domains blocked (`BLK-09` out-of-scope). **Verdict: `BLOCKED_SCOPE (P1)`** (`REM-13`).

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

## Chapter 7: Historical Incident Reconstruction (`BH-01..04`), Auth/Availability Resilience & Detection Telemetry (`DET-01..05`)

### 7.1 Previous Cyber Compromise & Outage — Sach Kya Hai aur Unknown Kya Hai?
Client ne pehle data-theft aur website outage incident report kiya tha. Hamari forensic reconstruction ([INCIDENT-RECONSTRUCTION.md](../11-DETECTION-IR/INCIDENT-RECONSTRUCTION.md) & [HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md](HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md)) strictly **speculation ke bajaye observed artifacts vs log gaps** ko alag karti hai:

```mermaid
flowchart LR
    T1["2025-04-14: megamenu-pro 2.4.2 Installed (Unpatched 19+ Months)"] --> T2["2026-05-07: VT Flag on ar.srgit.com (1/92) & 45.81.23.22/33 Hosting Era"]
    T2 --> T3["2026-11-18: WordPress 7.1.5 Core Patched (20 Security Fixes) + www.srgit.com Rebuilt on 91.232.125.62"]
    T3 --> T4["2026-11-26: VT Flag on Sibling srgit.in (3 Malicious / 2 Suspicious)"]
    T4 --> T5["2026-12-05 Live Audit: Core Clean (0/92 VT), PAR Plugins (4.2.1/3.10.6/26.8), Dual SPF & Angie Remain Unpatched!"]
```

- **Competing Root-Cause Hypotheses (`BH-01..BH-04` — All `LOW_UNVERIFIED` Until Host Logs Provided `BLK-04`):**
  1. **`BH-01` (Vulnerable Plugin Weakness):** Sabse strong technical suspect (`Elementor Pro 4.2.1` pre-rebuild forms, `Yoast 26.8`, `Max Mega Menu 3.10.6`, ya `The Plus Addons`), kyunki core patch hua par plugins unpatched chhute — *unverified without PHP error logs & file mtimes*.
  2. **`BH-02` (Staff Credential / Email Compromise):** Dual SPF `PermError`, missing DMARC, leaked `admin` (`5x`), aur no visible login MFA — *unverified without Google Workspace & WP auth logs*.
  3. **`BH-03` (Hosting / cPanel / Shared Control Plane):** Shared `9`-SAN cert aur legacy flagged IPs `45.81.23.22/33` & `69.167.168.8` — *unverified without cPanel/SSH audit trail*.
  4. **`BH-04` (Sibling Domain / Supplier Cross-Contamination):** `srgit.in` (`3/92` flagged `2026-11-26`) aur `studioux.in` CSS dependency — *unverified without DNS/billing ownership proof*.

### 7.2 Authentication, Availability & Detection Telemetry Posture (`DET-01` – `DET-05`)

| Control / Telemetry Layer | Live Observed Behaviour (`2026-12-03` – `2026-12-05`) | Honest Remaining Gap (`BLK-02..04` / `BLK-10`) |
|---|---|---|
| **`/xmlrpc.php` Abuse Block** | **`HTTP 403 Forbidden`** confirmed (`EVD-V19-010`) — XML-RPC brute-force vector blocked | Legacy attack vector closed cleanly |
| **`/wp-login.php` Brute-Force / MFA** | Zero visible CAPTCHA / Turnstile / pre-auth MFA field (`proof_02`); `Application Passwords` active (`302`) | Actual lockout threshold & server-side MFA status **`NOT_TESTED`** (no staging `BLK-03` & prod brute-force skipped `BLK-10`) |
| **Edge JS Anti-Bot Interstitial** | Sequential sensitive path scans trigger a **`12.1 KB` `"One moment, please..."`** challenge page (`EVD-V8-006`) | Triggers selectively on static sensitive URLs; normal Chrome / slow paced JSON checks (`1.2s`) pass quietly |
| **Availability & Load Resilience** | Live homepage responds fast over `TLSv1.3` HTTP/2, **but `/wp-cron.php` (`200 OK` HEAD) publicly reachable** | Synthetic load/stress tests strictly forbidden on live prod (`R4` isolated environment missing `BLK-03`) |
| **Detection & SIEM Visibility (`DET-01..05`)** | `54` Chrome REST requests (`V8`) + `17` HTTP checks (`V19`) produced **zero visible block/SOC alert response**; no DMARC `rua=` inbox exists | Apache/WAF/WP/Workspace/CrowdStrike logs not supplied by owner (`BLK-04`) |

---


## Chapter 8: Master Strategic Impact Matrix & Non-Invasive Roadmap (`Fix Karne vs Na Karne Ka Asar`)

> [!TIP]
> **Yaad Rahe:** Neeche diya gaya plan sirf aapko decision lene mein madad karne ke liye roadmap hai — abhi website par koi change nahi kiya gaya hai. Jab aap deploy karne ko ready hon, toh in sabhi `22` items ka exact copy-paste DNS, `.htaccess` aur WordPress code pehle se tayyar rakha hai: [HARDENING-IMPLEMENTATION-PACK.md](../13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md) & [REMEDIATION-FIX-PROOF-PACK.md](../13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md).

### 8.1 Side-by-Side Comparison: "Agar Fix NAHI Kiya" vs. "Agar Fix Kiya"

| Priority Tier & Remediations | Agar Fix NAHI Kiya (Unmitigated Business & Hacker Risk) | Agar Fix Kar Diya (Expected Defense & Operational Win) | Verified Retest Criterion (Jab Baad Mein Verify Karenge) |
|---|---|---|---|
| **`P0` Immediate (`REM-08`)**<br>Renew `srgit.com` (`< 14` Days!) + Lock + MFA | **`2026-12-19` ke baad complete site & email shutdown**; drop-catchers domain & catch-all mail hijack kar sakte hain | Guaranteed continuity (`2027–2029+`), zero hijack risk, clean registrar audit | Verisign RDAP `expiration` >= `2027-12-19` & transfer lock confirmed |
| **`P0` Immediate (`REM-01`)**<br>Fix Dual SPF `PermError` + Publish `_dmarc` | `@srgit.com` **BEC phishing / invoice fraud** bina company knowledge ke; Google/Outlook par real mail spam mein jaayegi | Strong email trust (`PASS` SPF + DKIM + DMARC); har fake email sender par `rua=` alert | OrderBox returns exact **`1` merged `v=spf1`** + active `v=DMARC1` TXT |
| **`P0` Immediate (`REM-02, 03, 04`)**<br>Backup + Patch `Elementor Pro`, `Max Mega Menu`, `Yoast` | Automated botnets upload widget add hote hi `CVE-2026-32475` RCE chala sakte hain; Stored XSS se Admin takeover + `.htaccess` RCE risk | `CVE-2026-32475` (`9.0`), `134992` (`7.1`), `120413`, `10821` completely closed | Live DOM/`readme` version `>=4.2.2`, `>=3.10.11`, `>=28.9` / `27.6.1` |
| **`P1` Short-Term (`REM-05, 06, 07, 09, 10, 11, 12`)**<br>Patch Remaining Addons + Check Plus Addons/CookieYes + MFA + Disable Angie/AppPass + Retire `admin` + CF7 Turnstile | `CVE-2026-109883` (`7.1 PR:N`), `131766` (`PR:N`), `109889` (`wp-config` delete), `Plus Addons` LFI unknown, password spray on `admin` -> **`Angie` `super-admin/execute` server takeover**, CF7 lead spam | Attack surface 80%+ shrink; agar password leak ho bhi toh MFA + removed Angie + no AppPass attacker ko rok degi; spam flooding blocked | `Elementor>=4.3.6`, `ImgOpt>=1.7.8`, `Premium>=4.11.120`, `UAE>=1.45.2.1`, `CF7>=6.2.5`, 5 vectors stop leaking `admin`, Turnstile visible |
| **`P1/P2` Infra & Browser (`REM-13..22`)**<br>Clean `srgit.in` Links + Self-Host `studioux`/`unpkg` + Fix CORS & `0/6` Sec Headers + `CAA`/`DNSSEC`/OS Cron/Git Backups | Visitor browser hijacking via upstream dependency; `0` CSP se XSS amplification; untrusted `Origin: null` CORS; public `/wp-cron.php` CPU exhaustion; zero recovery visibility | `0` console CORS font errors, browser SRI + CSP protection, clean `0/92` ecosystem links, fast OS cron, verified immutable backups & SIEM alerting | `curl` shows HSTS + 5 headers on all hops, `OPTIONS` drops untrusted `ACAC`, Playwright console = `0` font errors, `CAA` & `DS` live |

### 8.2 Active Blockers Registry (`Kyun Kuch Tests Aaj Ruk Gaye — BLK-01` – `BLK-10`)

1. `BLK-01`: Edge JS anti-bot interstitial (`"One moment, please..."`) sensitive static paths (`theplus` readme) ko externally block karta hai.
2. `BLK-02 / BLK-03`: Isolated **WordPress Staging Clone** aur **`Subscriber`/`Contributor`/`Editor`/`Admin` synthetic test accounts** missing hone ki wajah se `348` API routes, XSS canaries, upload bypass aur login lockout test run nahi kiye gaye.
3. `BLK-04 / BLK-07`: Historical server/WAF/WP/cPanel logs aur `7` bespoke `1.0.0` PHP plugin source code files unavailable hain.
4. `BLK-05 / BLK-08 / BLK-09 / BLK-10`: Connected Cloudflare (`0` SRGIT zones), GitHub (`0` web repos), aur Postman (SSE error) production assets manage nahi karte; `srgit.in`/`ar.srgit.com`/`cpanel` out-of-scope hain; aur safe policy ke tahat brute-force/exploits skipped rakhe gaye.

---

### Final Closing Word (Aage Badhne Ke Options — Jab Aap Ready Hon)

- **Zero-Change Guarantee Confirmed:** Is report generation tak `srgit.com` / `www.srgit.com` par ek bhi line code ya setting badli nahi gayi hai.
- **Step 1 (Sabse Pehle — Non-Code Urgent Action):** **`2026-12-19`** se pehle registrar portal par **`srgit.com` renewal, payment card aur registrar MFA** check karna sabse urgent operational step hai.
- **Step 2 (Jab Fixes Deploy Karne Ka Decision Lein):** [HARDENING-IMPLEMENTATION-PACK.md](../13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md) ke exact DNS, `.htaccess` aur WordPress snippets implement karke humein `"retest"` boliyega — hum har check ko repeat karke **`PROOF-FIX-0001..0022`** ko `VERIFIED` mark kar denge.
- **Step 3 (Agar Deep Staging `R2/R3/R4` Testing Chahiye):** Ek isolated staging copy + synthetic role accounts (ya incident server logs + plugin source zip) provide kar dijiye, toh hum baaki `348` REST routes, MFA/lockout, aur historical forensics ko bhi 100% close kar denge.

---
*Prepared with strict anti-hallucination verification (`run_v19_qa.py` -> `9/9 PASS`) | Supporting Master Ledger:* [EVIDENCE-LEDGER.csv](../02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv) · [FINDINGS-REGISTER.csv](FINDINGS-REGISTER.csv) · [ADVISORY-APPLICABILITY-MATRIX.csv](../04-VULNERABILITY-INTELLIGENCE/ADVISORY-APPLICABILITY-MATRIX.csv)
