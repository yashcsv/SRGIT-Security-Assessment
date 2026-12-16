# Independent V8 Retest & Verification Plan (`20-RETEST/INDEPENDENT_RETEST_PLAN.md`)

> **SRGIT V8 §28:** Provides exact, non-destructive verification commands, Postman/REST assertion targets, and prerequisite checklists for both retesting fixes (`REM-01`–`REM-09`) and completing blocked V8 `R1`/`R2`/`R3` validation once environment prerequisites are met.

---

## 1. Pre-Retest Unblocking Checklist

1. **Staging Clone / Whitelisted Retest Window:** Local `run_command`, `bash`, `curl.exe`, Python, and `chrome-devtools` are already restored (`2026-12-03`). To execute remaining automated REST sweeps cleanly without tripping production's hosting JS anti-bot gate (`EVD-V8-006`), obtain either an isolated **`R3` staging clone** or explicit runner IP allowlisting during an approved maintenance window (and install `postman` CLI globally if Postman collections are preferred over `curl`/Python).
2. **Provision Missing Scopes/Environments (For Full `R2`/`R3` Coverage):**
   - Create isolated **`R3` staging clone** (exact replica of production WordPress, plugins, Apache `.htaccess`, and DB with synthetic test data).
   - Provide **5 role-separated staging accounts** (`Subscriber`, `Contributor`, `Author`, `Editor`, `Administrator`) + approved **test mailbox**.
   - Provide written scope approval for **`srgit.in`**, **`ar.srgit.com`**, and **`su.srgit.com`** if they remain in business scope.

---

## 2. Exact Verification Test Cases (`Retest Acceptance Criteria`)

| Test ID | Remediation Item | Verification Method (`R1` / `R2` / `R3`) | Pass Criterion |
|---|---|---|---|
| `RT-01` | `REM-01` (`V8-FND-01`) | Authoritative DNS query (`TXT` `srgit.com`, `_dmarc.srgit.com`, `_mta-sts.srgit.com`, `CAA`, `DS`) | Single valid `v=spf1` record; valid `_dmarc` `p=quarantine/reject`; zero SPF `PermError`; test spoof rejected (`R2`) |
| `RT-02` | `REM-02` & `REM-04` (`V8-FND-02..04, 07..10, 12`) | `curl` / `postman` inspect HTML `?ver=` tags & `readme.txt`; staging CVE regression checks | `elementor-pro >= 4.2.2`, `megamenu >= 3.10.11`, `yoast-seo-premium >= 28.9`, `elementor >= 4.3.6`, `premium-addons >= 4.11.120`, `image-optimization >= 1.7.8`, `ultimate-elementor >= 1.45.2.1`, `cf7 >= 6.2.5`; clean `uploads/` |
| `RT-03` | `REM-03` (`V8-FND-05`) | Inspect `/wp-login.php`, `/wp-admin/authorize-application.php`, and `/wp-json/` (`angie`, `mcp`, `wp-abilities`) | 2FA enforced for Admins; `Application Passwords` disabled (`403/404`); `/angie/v1/super-admin/execute` & MCP endpoints disabled/removed from prod |
| `RT-04` | `REM-05` (`V8-FND-06`) | Probe `/wp-json/wp/v2/users`, `/?author=1`, `/author/admin/`, `/author-sitemap.xml`, `/wp-json/oembed/1.0/embed`, `/feed/` | `admin` username no longer exposed on any of the 5 vectors; `/wp/v2/users` returns `401/403` for unauth |
| `RT-05` | `REM-06` (`V8-FND-10`) | Inspect CF7 `#2548` DOM on `/` and `/contact-us/`; test automated empty-token POST on staging/test form | Turnstile/hCaptcha/rate-limit challenge enforced; unverified bot posts fail |
| `RT-06` | `REM-07` (`V8-FND-11`) | Fetch homepage & `robots.txt`; re-query VirusTotal MCP (`srgit.in`, `ar.srgit.com`, `www.srgit.com`) | Zero `studioux.in` / bare `unpkg.com` script/CSS tags; `robots.txt` references only `www.srgit.com`; `rel="noopener noreferrer"` on `_blank` links; `srgit.in` & `ar.srgit.com` `0/92` clean |
| `RT-07` | `REM-08` & `REM-09` (`V8-FND-13..15`) | `curl` / REST permission sweep (on `R3` staging or allowlisted window) + HTTP `OPTIONS`/`GET` header checks on `/`, `/wp-json/`, `readme.html`, `license.txt`, `readme.txt`, `.well-known/security.txt` | Untrusted CORS `Origin` & `null` NOT reflected with `ACAC: true`; `HSTS`, `XCTO`, `XFO`, `Referrer-Policy`, `CSP` present on public HTML; `readme.html`/`license.txt`/`readme.txt` return `403/404`; valid `security.txt` `200 OK`; all `183` static `GET` routes verified enforced |
