# Document 8 — Authentication and Availability Resilience Report (`14-REPORTS/AUTHENTICATION-AND-AVAILABILITY-RESILIENCE-REPORT.md`)

> **Compliance Notice (`1.md` §§6.11–6.12, §13 Doc 8 & Client Constraint):** Active brute-force / repeated credential guessing and production load testing are **strictly skipped / prohibited**. Results below reflect read-only `R1` observations plus explicit non-production blockers (`BLK-02`, `BLK-03`, `BLK-10`).

---

## 1. Authentication & Brute-Force Resilience (`§6.11` Result Codes)

| Control Dimension | `R1` Observed Behavior (`EVD-026`, `EVD-V8-003`, `EVD-V8-006`) | Formal Result Code (`§6.11`) | Required Prerequisite for Full Validation |
|---|---|---|---|
| **Pre-Auth Login Perimeter (`/wp-login.php`)** | `200 OK`; `has_mfa_or_captcha_hint: false`; `no-cache, no-store, private`; sets `wordpress_test_cookie` (`HttpOnly; Secure`) | `CONTROL_NOT_OBSERVED` (UI MFA/CAPTCHA absent) | Staging synthetic account MFA test (`BLK-02`, `BLK-03`) |
| **Username Non-Enumeration** | Fails — generic `admin` (`id=1`) disclosed via `5` vectors (`wp/v2/users`, `/author/admin/`, `author-sitemap`, `oEmbed`, `/feed/`) | **`FAIL` (`V8-FND-06`)** | Restrict public author/user leaks (`REM-11`) |
| **XML-RPC Brute-Force Surface (`/xmlrpc.php`)** | Blocked at Apache/edge (`HTTP 403 Forbidden`, `239` B `EVD-V8-006`) | **`RATE_LIMIT_OR_BLOCK_CONFIRMED` (GET XML-RPC Blocked)** | Confirm POST blocking & maintain rule |
| **`Application Passwords` (`/wp-admin/authorize-application.php`)** | Active (`302 Found` redirect to reauth); REST `/users/1/application-passwords` `401` unauth | **`ACTIVE_UNAUDITED`** | Owner token inventory & revocation (`REM-10`) |
| **Per-Account / Per-IP Throttling & Lockout** | **`0` invalid attempts executed** (skipped per user safe rule & missing synthetic staging user) | **`NOT_TESTED`** | Bounded `<=10` attempt synthetic staging test (`BLK-02/03/10`) |
| **MFA Enforcement, Password Recovery & SIEM Alerting** | `/wp-login.php?action=lostpassword` `200 OK`; post-password MFA challenge & auth alert pipeline unobservable externally | **`NOT_TESTED` / `BLOCKED_EVIDENCE`** | Synthetic role + sinkhole mail + SIEM telemetry (`BLK-02/04`) |

---

## 2. Availability, Capacity & Recovery Resilience (`§6.12` & `12-AVAILABILITY-RESILIENCE/`)

- **Production Single-Request Baseline Only (`PERF-BASE-01`, `02`):** `https://www.srgit.com/` (`200 OK`, `253,043` B gzip) and `/wp-login.php` (`200 OK`, `7,755` B); `/wp-cron.php` `HEAD` returns `200 OK` (unprotected HTTP cron trigger `REM-20`).
- **Critical Domain Expiry Threat (`EVD-V19-001`):** `srgit.com` expires **`2026-12-19T13:31:56Z` (15 days from `2026-12-04`)** -> immediate non-technical outage risk (`REM-08`).
- **Staging Capacity & Backup Restore Status (`NOT_TESTED` / `BLOCKED_STAGING`):** No isolated performance replica, load test envelope, CPU/DB/memory telemetry, backup inventory, or restore drill exists in workspace (`BLK-03`, `BLK-04`). Planned non-prod abort thresholds and test suites are documented in [PERFORMANCE-TEST-PLAN.md](../12-AVAILABILITY-RESILIENCE/PERFORMANCE-TEST-PLAN.md) & [TEST-ENVELOPE-AND-ABORT-THRESHOLDS.md](../12-AVAILABILITY-RESILIENCE/TEST-ENVELOPE-AND-ABORT-THRESHOLDS.md).
