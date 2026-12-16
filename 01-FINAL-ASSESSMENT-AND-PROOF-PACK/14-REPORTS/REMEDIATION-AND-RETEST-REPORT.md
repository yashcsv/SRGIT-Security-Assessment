# Document 5 — Remediation and Retest Report (`14-REPORTS/REMEDIATION-AND-RETEST-REPORT.md`)

> **Full Action Ledger:** [REMEDIATION-TRACKER.csv](../13-REMEDIATION-RETEST/REMEDIATION-TRACKER.csv) (`REM-01` through `REM-22`) | **Implementation Code/Config Pack:** [HARDENING-IMPLEMENTATION-PACK.md](../13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md) | **Structured `PROOF-FIX-0001..0022` Pack:** [REMEDIATION-FIX-PROOF-PACK.md](../13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md) & [RETEST-PLAN.md](../13-REMEDIATION-RETEST/RETEST-PROOF/RETEST-PLAN.md) (`1.md` §8.5, §9 & §14 compliance).

## 1. Current Fix & Retest Status (`2026-12-05`)
- **Verified Fixed (`0 / 22`):** Live `R1` DNS, RDAP, TLS, redirect-chain, and VT captures (`EVD-V19-001..005`, `014`, `016`) confirm **no remediation changes deployed externally yet**: OrderBox `SOA 2026011403` still serves dual `v=spf1` records (`PermError`), `_dmarc` & `CAA` remain absent, `HSTS` is `null` across all HTTP->HTTPS canonical redirects, `srgit.com` still expires `2026-12-19`, and external plugin version strings remain unchanged (`V8-FND-02..12`). All `22` `PROOF-FIX-0001..0022` proof records hold formal `NOT_VERIFIED` status in [REMEDIATION-FIX-PROOF-PACK.md](../13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md).
- **Strictly Enforced Retest Rule (`1.md` §9):** Every finding moves to `VERIFIED` **only** when the exact original test condition (`DNS`, `RDAP`, `curl`, `Chrome DOM`, or staging `R2`/`R3` canary) is repeated after deployment and a functional regression test passes.

## 2. Prioritized Remediation Roadmap (`REM-01`..`REM-22`)
1. **`P0` Immediate (`0–24 Hours`):**
   - `REM-08`: Renew `srgit.com` past `2026-12-19`, confirm billing & registrar MFA/lock.
   - `REM-01`: Replace dual `v=spf1` records at OrderBox with **one** merged `v=spf1` record + publish `_dmarc` (`p=none; rua=...` -> `quarantine`/`reject`).
   - `REM-02`, `REM-03`, `REM-04`: Backup DB/files, then patch `Elementor Pro >= 4.2.2`, `Max Mega Menu >= 3.10.11` (and audit/retire `Pro 2.4.2`), `Yoast SEO >= 28.9` & `Yoast Premium >= 27.6.1`.
   - `REM-09`: Audit all WordPress/cPanel/OrderBox privileged accounts and enforce phishing-resistant MFA.
2. **`P1` Short-Term (`24–72 Hours`):**
   - `REM-05`, `REM-06`: Upgrade `Image Optimizer >= 1.7.8`, `Elementor Core >= 4.3.6`, `Premium Addons >= 4.11.120`, `Ultimate Addons >= 1.45.2.1`, `CF7 >= 6.2.5`; verify `CookieYes`, `The Plus Addons`, and `7` `1.0.0` custom add-ons.
   - `REM-07`, `REM-10`: Disable/remove `Angie 1.1.19` / `MCP` / `WP Abilities` from prod if unnecessary; revoke unneeded Application Passwords.
   - `REM-11`, `REM-12`: Retire exposed `admin` username slug (`5` vectors), deploy Cloudflare Turnstile/captcha on CF7 forms, add rate limiting on `/wp-login.php`.
   - `REM-13`, `REM-14`: Investigate `srgit.in` (`3/92` VT) & `ar.srgit.com` (`1/92`); remove dead cross-links; remove bare `unpkg.com` & external `studioux.in` CSS `@import`; enforce `SRI` & `rel="noopener noreferrer"`.
   - `REM-15`, `REM-16`: Verify isolated offline backups/restore drill and centralize Apache/WAF/WP/DMARC logging.
3. **`P2/P3` Architectural Hardening (`1–2 Weeks`):**
   - `REM-17`: Replace permissive `Origin` / `null` + `ACAC: true` REST CORS reflection with explicit allowlisting.
   - `REM-18`, `REM-19`, `REM-20`, `REM-21`, `REM-22`: Deploy `HSTS`, `CSP`, `XCTO`, `XFO`, `Referrer-Policy`, `Permissions-Policy`; separate cPanel/webmail cert SANs; restrict `readme.html`/`license.txt`/`wp-links-opml.php`; add `CAA` + `DNSSEC` + `security.txt`; move `wp-cron.php` to OS cron; establish Git SAST/rollback and sign off residual risk.
