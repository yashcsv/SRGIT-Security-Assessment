# Document 1 — Executive Penetration Testing Report (`14-REPORTS/EXECUTIVE-PENETRATION-TEST-REPORT.md`)

> **Engagement:** `SRGIT-V19-INCIDENT-REPLAY-VERIFIED-ATTACK-PATH-TESTING` | **Baseline Auth:** `ENG-SRGIT-2026-01` (`V12`)  
> **Assessed Dates:** `2026-12-03` – `2026-12-04` (`Asia/Kolkata`) | **Environments:** Production `R1` Unauthenticated External + Passive OSINT + Offline Audit (**Staging `R2–R5` Absent**)  
> **Client Constraint & Safe Execution Statement:** Per signed V12 RoE and explicit client scope instruction, **zero exploitation, credential-cracking, brute-force, payload generation, or anti-bot bypass tools were executed**. **Zero real customer PII or sensitive records were copied or accessed**; future staging checks require synthetic canaries only.

---

## 1. Executive Risk Verdict

Across **75 verified evidence artifacts** (`57` inherited V1/V2/V8/V12 + `18` fresh V19 live/tool captures `EVD-V19-001..017`), **175 hashed source artifacts**, and **421 enumerated REST API routes (`73` directly probed)**, the public website `https://www.srgit.com/` currently resolves cleanly (`0/92` VirusTotal malicious detections) on patched **WordPress `7.1.5`** with `TLSv1.3`/`TLSv1.2` AEAD ciphers enforced, `/xmlrpc.php` blocked (`403`), `/wp-content/uploads/` returning `404` (`EVD-V19-016`), and `46` sensitive unauthenticated REST endpoints returning `401`/`403`/`404`.

However, **four `P0` immediate risks** remain unresolved as of `2026-12-04`:
1. **Imminent Domain Expiration (`REM-08` / `EVD-V19-001`):** Live Verisign RDAP proves `srgit.com` expires **`2026-12-19T13:31:56Z` (`15` calendar days left)**. Unrenewed expiration causes complete web and corporate email outage.
2. **Broken Email Authentication (`V8-FND-01` / `AP-02` / `EVD-V19-002`):** Authoritative OrderBox DNS (`SOA 2026011403`) still publishes two conflicting `v=spf1` TXT strings (`spf.titan.email ~all` + `_spf.google.com -all` -> RFC 7208 `PermError`) with no `_dmarc` policy, leaving `@srgit.com` exposed to direct spoofing.
3. **Critical & High Unpatched WordPress Plugins (`V8-FND-02`, `03`, `04`, `07`, `08`, `09`, `12`):** `Elementor Pro 4.2.1` (`CVE-2026-32475`, CVSS `9.0`), `Max Mega Menu 3.10.6` (`CVE-2026-134992`) + `Pro 2.4.2`, `Yoast SEO Premium 26.8` (`CVE-2026-120413`, `10821`), `Elementor Core 4.2.3`, and `Image Optimizer 1.7.7` remain in vulnerable version ranges (`EVD-V19-004`). For `Elementor Pro 4.2.1`, live audit of `54/54` crawled sitemap URLs confirmed `0` public `<input type="file">` upload widgets (`AP-03-T02 DISPROVED` on current public pages — reducing immediate unauthenticated reachability while keeping the component critically latent).
4. **Weak Login Perimeter, High-Privilege AI Control Plane, & Supply-Chain Exposure (`V8-FND-05`, `06`, `11`, `13`, `14`):** `admin` (`id=1`) is exposed across `5` vectors, `/wp-login.php` shows zero MFA/CAPTCHA cues, `Application Passwords` (`authorize-application.php` `302`) and `Angie 1.1.19` (`/angie/v1/super-admin/execute`, `/mcp/*`) are installed, REST CORS reflects untrusted/`null` origins with `ACAC: true`, `0` public security headers exist, `studioux.in` CSS is imported without SRI, and sibling domain `srgit.in` (`3/92` VT malicious) is still linked from `/robots.txt` & `admin` profile JSON.

---

## 2. Finding & Attack-Path Validation Summary

| Category | Verified Counts | Exact Details |
|---|---|---|
| **Confirmed Findings (`V8-FND-01..15`)** | **`15`** total (`3` `P0`, `8` `P1`, `2` `P2`, `2` `P3/Info` incl. `2026-12-19` expiry escalated `P0`) | Backed by `E2` version matching + `E3` live DNS/HTTP/Chrome/TLS/VT evidence |
| **Attack Paths (`AP-01..AP-12`)** | **`0` `CONFIRMED_END_TO_END` (`P4`)** / `7` `PARTIALLY_CONFIRMED` / `1` `DISPROVED_PUBLIC_SURFACE` (`AP-03` latent) / `1` `BLOCKED_BY_CONTROL` (`AP-09` unauth) / `2` `NOT_TESTED` (`AP-05`, `07`) / `1` `BLOCKED` (`AP-12` scope) | Strictly prevented P4 over-claiming without `R2` test users, `R3` staging, or safe test mail/browser canaries |
| **Unverified Surface (`V8-UNK-01..09`)** | **`9`** items | `131` halted static routes past JS anti-bot gate, CookieYes version, `theplus_elementor_addon` (`?ver=1796066535`), `7` custom `1.0.0` plugins, internal logs/repos |
| **Historical Incident (`BH-01..04`)** | **`0` Proven Root Causes (`UNVERIFIED_HYPOTHESIS`)** | Zero incident-window server/WAF/WP/cPanel/backup logs supplied (`BLK-04`) |

---

## 3. Management Decisions & Top Priorities

1. **Immediate (`0–24h` — `REM-08`, `REM-01`):** Renew `srgit.com` before `2026-12-19`, verify registrar MFA, merge OrderBox `v=spf1` records into one valid policy, and publish `_dmarc` (`p=none; rua=...` -> `quarantine`/`reject`).
2. **Urgent (`24–72h` — `REM-02`, `03`, `04`, `05`, `06`, `07`, `09`):** Snapshot server/DB, upgrade `Elementor Pro >= 4.2.2`, `Max Mega Menu >= 3.10.11`, `Yoast >= 28.9` (`Prem >= 27.6.1`), `Elementor Core >= 4.3.6`, `Image Optimizer >= 1.7.8`, audit `angie` / `MCP` necessity in production, enforce admin MFA, and clean `srgit.in` / `studioux.in` / bare `unpkg.com` dependencies (`REM-13`, `14`).
3. **Management Sign-Off Needed (`BLK-01..09`):** Provide `R2` synthetic WordPress accounts (`Subscriber`, `Contributor`, `Editor`, `Admin`), an isolated `R3` staging clone, OrderBox/cPanel/backup evidence, and source PHP zips (`7` custom add-ons) to close remaining blocked attack-path transitions and incident forensics.
