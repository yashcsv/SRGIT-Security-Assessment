# SRGIT V19 — Attack Path Evidence Map (`10-ATTACK-PATH-VALIDATION/PATH-EVIDENCE-MAP.md`)

| Path ID | Flow Diagram (`Entry -> Precondition -> Boundary -> Proof Point`) | Direct Proof Citations | Transition Breakdown (`T01 / T02 / T03`) |
|---|---|---|---|
| **`AP-01`** | Unauth input -> `Max Mega Menu 3.10.6` (`CVE-2026-134992`) -> Absent `CSP` -> Admin Browser | `EVD-010`, `026`, `V8-003`, `V19-004` | `T01: CONFIRMED`, `T02: CONFIRMED (public 0 CSP)`, `T03: BLOCKED (BLK-03/10)` |
| **`AP-02`** | Unauth Spoofed Mail -> OrderBox Dual SPF `PermError` -> Absent `_dmarc` -> Staff/Client Inbox | `EVD-V8-004`, `EVD-V19-001/002/002B` | `T01: CONFIRMED`, `T02: CONFIRMED`, `T03: BLOCKED (no R2 test mailbox)` |
| **`AP-03`** | Unauth Form Upload -> `Elementor Pro 4.2.1` (`CVE-2026-32475`) -> `0/54` Public Upload Widgets -> Server | `EVD-010`, `018`, `026`, `V19-004` | `T01: CONFIRMED`, `T02: DISPROVED (0/54 public forms)`, `T03: BLOCKED (BLK-03/10)` |
| **`AP-04`** | Unauth Request -> `/yoast/v1/get_head` (`200 OK`) -> `Yoast 26.8` (`CVE-2026-120413`) -> Private Metadata | `EVD-018`, `V8-003`, `V19-004` | `T01: CONFIRMED`, `T02: CONFIRMED`, `T03: NOT_TESTED (no staging private slug)` |
| **`AP-05`** | Low-Priv Role (`Contributor+`) -> `Elementor 4.2.3` (`is_public`/`keys_conversion_map`) / Addons -> Private Drafts | `EVD-010`, `016`, `018`, `V8-003`, `V19-004` | `T01: CONFIRMED`, `T02: CONFIRMED (401 unauth)`, `T03: NOT_TESTED (BLK-02)` |
| **`AP-06`** | High-Priv Role -> `Image Optimizer 1.7.7` (`CVE-2026-109889`) -> Path Traversal -> Site File Deletion | `EVD-026`, `V8-003`, `V8-005`, `V19-004` | `T01: CONFIRMED`, `T02: CONFIRMED (401/404)`, `T03: BLOCKED (BLK-02/03/10)` |
| **`AP-07`** | `Author+` Role -> `Yoast Premium 26.8` `/redirects/settings` (`disable_php_redirect`) -> `.htaccess` | `EVD-016`, `018`, `026`, `V19-004` | `T01: CONFIRMED`, `T02: CONFIRMED (401)`, `T03: NOT_TESTED (BLK-02/03)` |
| **`AP-08`** | Public `admin` Exposure (5 Vectors) + `0` MFA/CAPTCHA UI + Active `App Passwords` (`302`) -> WP Admin | `EVD-014`, `026`, `V8-003`, `V8-006` | `T01: CONFIRMED`, `T02: CONFIRMED`, `T03: BLOCKED (BLK-02/10)` |
| **`AP-09`** | Auth/Token -> `Angie 1.1.19` (`/super-admin/execute`, `/mcp/*`, `/wp-abilities/v1/*`) -> Super-Admin PHP | `EVD-016`, `EVD-V8-003` | `T01: CONFIRMED`, `T02: BLOCKED (401 unauth)`, `T03: NOT_TESTED (BLK-02)` |
| **`AP-10`** | Untrusted / `null` Browser Origin -> Reflective `ACAO` + `ACAC: true` (`/wp-json/*`) -> Browser Data Read | `EVD-V8-005`, `EVD-026` | `T01: CONFIRMED`, `T02: CONFIRMED`, `T03: BLOCKED (no R2 session canary)` |
| **`AP-11`** | Visitor Browser -> `@import studioux.in` + `unpkg.com` (`CORB`) + `0` SRI + `0` CSP + `0` `noopener` | `EVD-010`, `V8-003`, `V19-003` | `T01: CONFIRMED`, `T02: CONFIRMED`, `T03: DISPROVED_VT_ROOT_CLEAN / OOS` |
| **`AP-12`** | Cross-Domain Refs (`robots.txt`/`users` -> `srgit.in`) + `srgit.in` (`3/92`) & `ar.srgit.com` (`1/92`) -> Shared Trust | `EVD-011`, `015`, `V8-003`, `V19-003` | `T01: CONFIRMED`, `T02: CONFIRMED`, `T03: BLOCKED (BLK-04/09 Out of Scope)` |
