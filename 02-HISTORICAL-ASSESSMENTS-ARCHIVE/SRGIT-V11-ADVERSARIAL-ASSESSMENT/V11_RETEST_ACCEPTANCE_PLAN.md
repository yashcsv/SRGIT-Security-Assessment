# SRGIT V11 — Retest & Validation Acceptance Plan (`V11_RETEST_ACCEPTANCE_PLAN.md`)

> **Mandate (`SRGIT V11 §1 #15 & §4`):** Defines exact measurable pass/fail acceptance criteria for every remediation (`REM-01`–`REM-10`) across production (`R1`), staging (`R2`/`R3`), and SIEM monitoring.

---

| Retest ID | Remediation | Execution Scope | Concrete Acceptance Criterion (`PASS` Requirement) |
|---|---|---|---|
| **`RT-01`** | `REM-01` | `R1` DNS + `R2` Test Mailbox | Authoritative `TXT srgit.com` shows **1** valid `v=spf1` record; `_dmarc.srgit.com` shows `p=quarantine`/`reject` with valid `rua=`; test spoof email to isolated mailbox is rejected/quarantined. |
| **`RT-02`** | `REM-02`, `REM-04` | `R1` + `R3` Staging | DOM `?ver=` & staging `wp-cli plugin list` confirm `elementor-pro >= 4.2.2`, `megamenu >= 3.10.11`, `yoast >= 28.9`, `elementor >= 4.3.6`, `premium-addons >= 4.11.120`, `image-optimization >= 1.7.8`, `uael >= 1.45.2.1`, `cf7 >= 6.2.5`, `theplus` > `6.5.3+`, `cookiez >= 3.5.8`; custom `1.0.0` PHP reviewed; `0` rogue `.php` files in `uploads/`. |
| **`RT-03`** | `REM-03` | `R1` + `R2` Staging | Admin login requires 2FA challenge (`wp-login.php`); `/wp-admin/authorize-application.php` disabled; `/angie/v1/super-admin/*`, `/mcp/*`, `/wp-abilities/v1/*` return `404` or disabled on production; all salts/DB/cPanel/M365 creds rotated cleanly. |
| **`RT-04`** | `REM-05` | `R1` Production | `/wp-json/wp/v2/users`, `/?author=1`, `/author/admin/`, `/author-sitemap.xml`, `oEmbed`, and `/feed/` expose **0** admin login usernames or `srgit.in` URLs. |
| **`RT-05`** | `REM-06` | `R1` / `R3` Staging | CF7 `#2548` renders Turnstile/hCaptcha challenge in DOM and rejects empty-token automated `POST` submissions cleanly. |
| **`RT-06`** | `REM-07` | `R1` + VT MCP | Homepage HTML has `0` references to `studioux.in`, bare `unpkg.com`, or `srgit.in`; `robots.txt` points to `https://www.srgit.com/sitemap_index.xml`; `srgit.in` & `ar.srgit.com` show `0/92` clean post-cleanup. |
| **`RT-07`** | `REM-08` | `R1` Production | `OPTIONS /wp-json/wp/v2/posts` & `GET /wp-json/` (`Origin: null` & untrusted) **omit** `ACAO`/`ACAC: true`; public HTML returns `HSTS`, `XCTO`, `XFO`, `Referrer-Policy`, & `CSP` with `0` console errors. |
| **`RT-08`** | `REM-09` | `R1` Production | `/readme.html`, `/license.txt`, plugin `readme.txt`, `/wp-links-opml.php`, direct external `/wp-cron.php`, & leftover test pages return `403/404`; `/.well-known/security.txt` `200 OK`; `CAA` & `DNSSEC` valid; web cert SANs isolated from `cpanel.`/`webmail.`. |
| **`RT-09`** | `REM-10` | Staging WAF + SIEM | Staging anti-bot control returns HTTP `429`/`403` (not `200` HTML on APIs); `SCN-08`–`SCN-13` trigger correlated SIEM alerts (`SCN-14`) within agreed SLA. |
| **`RT-10`** | `R2` Role Matrix | `R3` Staging (`Subscriber`–`Admin`) | Full `183` static `GET` + `83` sensitive-arg routes tested cleanly without WAF false-blocking; `Subscriber` / `Contributor` / `Author` denied on `elementor/v1/post` (`CVE-2026-11905`), `yoast/v1/redirects`, `wp/v2/settings`, `form-submissions/export`, and SSRF URL targets. |
