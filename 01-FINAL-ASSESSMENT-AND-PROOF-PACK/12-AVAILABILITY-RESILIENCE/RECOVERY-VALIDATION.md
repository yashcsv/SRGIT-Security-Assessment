# SRGIT V19 — Recovery Validation Plan (`12-AVAILABILITY-RESILIENCE/RECOVERY-VALIDATION.md`)

- **Current State (`BLOCKED_STAGING` / `BLOCKED_EVIDENCE`):** Zero backup inventory, RPO/RTO SLA, restore test logs, or hosting snapshot access have been supplied (`BLK-03`, `BLK-04`, `REM-15`).
- **Urgent Operational Availability Threat (`P0`):** `EVD-V19-001` verifies `srgit.com` RDAP expiration is **`2026-12-19T13:31:56Z` (`15` days away from `2026-12-04`)**. Unrenewed expiration causes total DNS/web/email blackout regardless of server uptime.
- **Required Recovery Validation Tests (Pending Prerequisites):**
  1. **Domain Continuity (`REM-08`):** Confirm auto-renew, billing card validity, multi-year renewal past `2027+`, and registrar MFA.
  2. **Isolated Backup Restore Drill (`REM-15`):** Restore full WP filesystem + MySQL dump into an isolated non-prod container, verify integrity checksums, zero `uploads/*.php` web shells, and full page/form rendering.
  3. **Incident Credential & Secret Rotation Drill:** Rotate WP salts/keys, DB credentials, `admin` password, Application Passwords, Angie token, and cPanel passwords cleanly without breaking site connectivity.
