# Evidence Quality, Tool Limitations & Coverage Gaps (`EVIDENCE_QUALITY_AND_GAPS_REPORT.md`)

> **Stages 1, 6, & 16 (`main_prompt2.md` §§4, 10, 14, 16):** Explicit boundary documentation distinguishing demonstrated black-box facts (`E1`–`E3`) from unexecuted post-authentication, staging (`Mode C`), and excluded infrastructure coverage.

---

## 1. Evidence Level Breakdown Across Assessment Claims (`§10`)

- **`E4` (Controlled Practical Exploitation on Production/Staging): `0` Findings.** Strictly omitted per RoE and unavailability of Mode C staging, dedicated test accounts, and test mailboxes (`§3`, `§4`).
- **`E3` (Confirmed Failure of an Intended Security Boundary):** Verified on DNS SPF `PermError`/missing DMARC (`VULN-001`), 5-vector username disclosure (`VULN-004` + `NEW-V2-003`), CORS `Origin`/`null`/`OPTIONS`/`401` reflection (`VULN-006` + `NEW-V2-004`), missing front-end security headers & HSTS (`VULN-007`), and `robots.txt` misconfiguration (`VULN-005`). Also **`E3` Positive Boundary Enforcement** confirmed on `/xmlrpc.php` (`403`), closed registration (`302`), `/?s=` search escaping, TLS `1.2`/`1.3`, `TRACE` (`405`), and **20** authenticated REST routes (`401`/`403`/`404`).
- **`E2` (Reproducible Technical Observation):** Verified on all plugin `readme.txt` & `?ver=` artifacts (`VULN-002`, `VULN-003`, `Image Optimizer 1.7.7`, `Max Mega Menu Pro 2.4.2`, `Hello Elementor 3.4.6`), `54 / 54` sitemap URL Elementor-upload disproof (`EVD-022`, `024`, `026`), `wp-login.php` absent MFA/CAPTCHA hints, `Application Passwords` advertised active (`EVD-016`, `026`), CookieYes active `/cookiez/v1/banner/geo`, `wp-cron.php` (`200`), `wp-links-opml.php`, `security.txt` (`404`), and absent `CAA`/unsigned `DNSSEC`.
- **`E1` (Passive Observation):** RDAP domain ownership (`srgit.in` owned by SRGIT, `studioux.in` Spaceship privacy), IP allocations (`69.167.168.8`, `45.81.23.x`), `crt.sh` CT subdomains, and `2026-12-02` VirusTotal passive reputation (`srgit.in` 3 mal/2 susp; `45.81.23.x` 1 mal/1 susp).

---

## 2. Testing Limitations & Unverified Areas (`§4`, `§8`, `§16`)

| Area Untested / Blocked | Root Cause / Blocker | Security Uncertainty Remaining (`Mode C / Owner Review Required`) |
|---|---|---|
| **Post-Authentication WordPress Roles (`§8.2`)** | No Subscriber / Contributor / Author / Editor / Admin test accounts supplied (`Mode B` = anonymous only). | Cannot prove internal enforcement of `CVE-2026-10821` (`.htaccess` redirects), `CVE-2026-66688`, `CVE-2026-131743`, `CVE-2026-11905`, `CVE-2026-109889`, `CVE-2026-104719`, or broken object-level access between roles. |
| **Live XSS / Plugin Gadget Triggers (`VULN-003`)** | Mode C staging unavailable; intrusive parameter fuzzing on production triggers WAF and risks menu/DB mutation (`CVE-2026-134992` Stored XSS). | While `Max Mega Menu <= 3.10.10` and `Elementor <= 4.3.5` are confirmed vulnerable versions, exact reachable gadget endpoints remain unproven functionally. |
| **Login Brute-Force & Internal MFA (`§8.1`, `VULN-004`)** | Password attacks, login oracle spraying, and WAF challenge bypass prohibited (`§3`). | Hosting Imunify360/cPanel login rate limits and whether server-side 2FA triggers *after* valid password entry cannot be verified externally. |
| **Live DMARC Spoofing Receipt & CF7 Spam Throttling (`VULN-001`, `VULN-008`)** | No approved test mailbox or synthetic test CF7 form; production mailboxes must not be flooded. | Exact downstream spam-folder placement vs inbox delivery and server-side CF7 rate-limit thresholds remain `Mode C / Test Mailbox` pending. |
| **Owned/Related External Infrastructure (`srgit.in`, `ar.srgit.com`, `su.srgit.com`, `cpanel.*`, `studioux.in`)** | Not listed in signed Scope Register (`DISCOVERED_UNVERIFIED` / `THIRD_PARTY_EXCLUDED`); `virustotal` MCP token expired for fresh re-queries. | Actual server compromise status of VT-flagged `srgit.in` (`91.232.125.62` owned by SRGIT!) and `ar.`/`su.srgit.com` (`45.81.23.x`) requires owner scope expansion. |
| **Browser Runtime DOM/Network Execution & Port Scan (`§14`)** | `chrome-devtools` MCP not connected in active session; `nmap`, `wpscan`, `nuclei`, `testssl.sh` absent from environment. | Non-HTTP/HTTPS services on `69.167.168.8` (FTP, SSH, MySQL, cPanel ports) and live browser CSP/script-execution console traces were not directly observed. |
| **Internal WordPress Config & Audit Logging (`§8.8`)** | No wp-admin/SSH/cPanel read access. | Actual `wp-config.php` security flags (`DISALLOW_FILE_EDIT`, `DISABLE_WP_CRON`, `FORCE_SSL_ADMIN`), CookieYes installed version, and WP activity-log retention are **Unknown**. |
