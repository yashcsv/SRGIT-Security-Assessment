# SRGIT V19 — Non-Production Availability & Performance Test Plan (`12-AVAILABILITY-RESILIENCE/PERFORMANCE-TEST-PLAN.md`)

> **RoE Mandate (`1.md` §6.12):** Production is **NOT** a load-test target. Only single-request benign baseline latencies (`EVD-010`, `026`) were observed on production; capacity and fail-over tests await an isolated `R3/R4` staging replica (`BLK-03`).

## 1. Objectives & Pre-Test Readiness Checklist
- Verify `www.srgit.com` staging clone behavior across steady-state, expected peak, burst recovery, `wp-cron.php` CPU spike mitigation, and DB/backup restoration.
- **Required Prerequisites Before Execution:**
  1. Isolated staging clone decoupled from production DB, SMTP, M365/Google mail, and live webhooks.
  2. Synthetic content corpus + monitoring hooks (Apache workers, PHP-FPM queue, MySQL CPU/locks, disk I/O).
  3. Named owner sign-off and maintenance window.

## 2. Planned Staging Workloads (`NOT EXECUTED`)
- `LOAD-01`: Steady-state read mix (`/`, `/services/`, `/about-us/`, `/contact-us/`).
- `LOAD-02`: REST JSON read & cache effectiveness check (`/wp-json/wp/v2/types`, `/wp-json/wp/v2/posts`).
- `LOAD-03`: Graceful degradation with rate limits active on `/wp-login.php` & `/contact-us/` CF7 endpoint.
- `LOAD-04`: Disable dynamic `wp-cron.php` HTTP invocation vs system OS cron (`REM-20`).
