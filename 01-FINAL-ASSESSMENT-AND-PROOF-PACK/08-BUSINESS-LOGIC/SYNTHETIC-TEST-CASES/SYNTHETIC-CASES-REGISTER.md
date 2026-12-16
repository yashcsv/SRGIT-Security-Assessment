# SRGIT V19 — Synthetic Business-Logic Test Cases (`08-BUSINESS-LOGIC/SYNTHETIC-TEST-CASES/SYNTHETIC-CASES-REGISTER.md`)

> **Constraint:** Zero real customer PII accessed or modified; zero unapproved automated form submissions executed on live production (`BL-01..BL-07`).

| Synthetic Case ID | Linked Flow | Planned Safe Input / Synthetic Canary | Execution Status |
|---|---|---|---|
| `SYN-BL-01` | `BL-01` Public Contact Form `wpcf7-f2548` | Single tagged synthetic enquiry (`email: qa-canary+v19@example.invalid`) verifying validation, server storage, and alert logging | **`DESIGNED_READY` (Awaiting Staging `BLK-03`)** — DOM inspected offline (`EVD-010`, `0` CAPTCHA) |
| `SYN-BL-02` | `BL-02` Form Submissions Export | Synthetic `Subscriber` / `Contributor` requesting `/wp-json/elementor/v1/form-submissions/export` | **`BLOCKED_R2` (`BLK-02`)** — Unauth confirmed `401` (`EVD-026`) |
| `SYN-BL-03` | `BL-03` Content Draft Isolation | Synthetic private post with marker `CANARY-DRAFT-V19` accessed as `Contributor` via `/elementor/v1/post` | **`BLOCKED_R2` (`BLK-02/03`)** |
| `SYN-BL-04` | `BL-04` Media & Form Upload Control | Benign 1-byte `.txt` + harmless MIME-mismatch test inside isolated staging clone | **`BLOCKED_R3` (`BLK-03`)** — `0/54` prod pages render upload fields (`EVD-026`) |
| `SYN-BL-05` | `BL-05` Account Recovery | Synthetic user password reset -> sinkhole mailbox -> verify old session invalidation | **`BLOCKED_R2/R3` (`BLK-02/03`)** |
| `SYN-BL-06` | `BL-06` Admin Plugin/Redirect Setting Change | Non-admin attempt to invoke `/yoast/v1/redirects/settings` in staging | **`BLOCKED_R2/R3` (`BLK-02/03`)** |
| `SYN-BL-07` | `BL-07` Angie / MCP Action Audit | Authorized synthetic integration call + verify audit log attribution | **`BLOCKED_R2/R3` (`BLK-02/03`)** |
