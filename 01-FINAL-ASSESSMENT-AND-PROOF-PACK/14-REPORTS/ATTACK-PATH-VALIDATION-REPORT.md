# Document 3 — Attack-Path Validation Report (`14-REPORTS/ATTACK-PATH-VALIDATION-REPORT.md`)

> **Preserved Canonical Register (`1.md` §5.4):** Exact `AP-01` through `AP-12` definitions from `SRGIT-V12-Complete-Adversarial-Security-Assessment.md` (§14.2), decomposed into `36` individual YAML test cards inside [TRANSITION-TEST-CARDS/](../10-ATTACK-PATH-VALIDATION/TRANSITION-TEST-CARDS/) and tracked in [AP-01-AP-12-REGISTER.csv](../10-ATTACK-PATH-VALIDATION/AP-01-AP-12-REGISTER.csv) & [ATTACK-PATH-EXECUTION-BOARD.csv](../10-ATTACK-PATH-VALIDATION/ATTACK-PATH-EXECUTION-BOARD.csv).  
> **Overall Result:** **`0 / 12` `CONFIRMED_END_TO_END` (`P4`)** | `7` `PARTIALLY_CONFIRMED` | `1` `DISPROVED_PUBLIC_SURFACE` (Latent Critical `AP-03`) | `1` `BLOCKED_BY_CONTROL` unauth (`AP-09`) | `2` `NOT_TESTED` `R2` (`AP-05`, `07`) | `1` `BLOCKED` scope (`AP-12`).

```mermaid
flowchart LR
  AP01["AP-01 Max Mega Menu 3.10.6 XSS (PARTIAL P2; T03 BLOCKED R3)"]
  AP02["AP-02 Dual SPF PermError & No DMARC (PARTIAL P2; T03 BLOCKED R2 Mail)"]
  AP03["AP-03 Elementor Pro 4.2.1 Upload (T01 CONFIRMED; T02 DISPROVED 0/54; T03 BLOCKED)"]
  AP08["AP-08 Admin Exposed x5 + 0 MFA UI (PARTIAL P2; T03 BLOCKED R2/Safe Skip)"]
  AP09["AP-09 Angie 1.1.19/MCP/Abilities (T01 CONFIRMED; T02 BLOCKED 401; T03 NOT_TESTED R2)"]
```

## Path-by-Path Validation Ledger (`AP-01` to `AP-12`)

### `AP-01` — Max Mega Menu version match & stored-XSS advisory (`V8-FND-03`, `CVE-2026-134992`)
- **Entry & Target:** Unauthenticated/low-priv UI input -> Privileged WP session/admin browser (`AST-003`).
- **Transitions (`AP-01-T01`..`T03`):** `T01 CONFIRMED` (`megamenu 3.10.6 <= 3.10.10` `EVD-010`, `Pro 2.4.2` `EVD-026`, `EVD-V19-004`); `T02 CONFIRMED` (0 public `CSP` `EVD-V8-003`); `T03 BLOCKED` (no `R3` staging, XSS payload testing skipped `BLK-03/10`).
- **Status / Stop / Uncertainty:** `PARTIALLY_CONFIRMED` (`P2`) | **Safe Stop:** Stopped at version + header verification | **Uncertainty:** Actual stored-XSS sink trigger & `/wp-admin/` CSP unverified.

### `AP-02` — Conflicting SPF / absent DMARC (`V8-FND-01`)
- **Entry & Target:** Unauthenticated external mail sender -> Business email trust & staff identities (`AST-002`).
- **Transitions (`AP-02-T01`..`T03`):** `T01 CONFIRMED` (2 `v=spf1` records = `PermError` `EVD-V8-004`, `EVD-V19-002`); `T02 CONFIRMED` (absent `_dmarc`, absent `CAA`, unsigned `DNSSEC`, dual DKIM `EVD-V19-002/002B`, expiry `2026-12-19` `EVD-V19-001`); `T03 BLOCKED` (no `R2` controlled test mailbox).
- **Status / Stop / Uncertainty:** `PARTIALLY_CONFIRMED` (`P2`) | **Safe Stop:** Stopped at DNS verification | **Uncertainty:** Exact receiving-MX quarantine handling without `R2` canary mail.

### `AP-03` — Elementor Pro `4.2.1` and `CVE-2026-32475` (`V8-FND-02`)
- **Entry & Target:** Public Form Upload widget -> Website uploads, runtime, app data (`AST-003`).
- **Transitions (`AP-03-T01`..`T03`):** `T01 CONFIRMED` (`elementor-pro 4.2.1 <= 4.2.1`, CVSS `9.0`, fixed `4.2.2` `EVD-010`, `EVD-V19-004`); **`T02 DISPROVED`** (`0 / 54` crawled sitemap URLs expose `<input type="file">` `EVD-018`, `EVD-026`); `T03 BLOCKED` (no `R3` staging upload test `BLK-03/10`).
- **Status / Stop / Uncertainty:** **`DISPROVED_PUBLIC_SURFACE / LATENT_CRITICAL`** (`P1/P2` version exposure) | **Safe Stop:** Sitemap DOM audit complete | **Uncertainty:** Unlisted/draft pages or future added Upload widgets would restore immediate reachability until patched.

### `AP-04` — Yoast SEO `26.8`, `CVE-2026-120413` (`V8-FND-04`)
- **Entry & Target:** Unauthenticated `/wp-json/yoast/v1/get_head` -> Private page/post metadata (`AST-003`).
- **Transitions (`AP-04-T01`..`T03`):** `T01 CONFIRMED` (Yoast `26.8 < 28.9` `EVD-018`, `EVD-V19-004`); `T02 CONFIRMED` (`GET /yoast/v1/get_head` `200 OK` `EVD-V8-003`); `T03 NOT_TESTED` (no synthetic unpublished post slug `BLK-03`).
- **Status:** `PARTIALLY_CONFIRMED` (`P2`) | **Safe Stop:** Stopped before guessing private production URLs.

### `AP-05` — Low-priv contributor/editor & Elementor `4.2.3` (`V8-FND-07`, `08`, `12`, `V8-UNK-09`)
- **Transitions (`AP-05-T01`..`T03`):** `T01 CONFIRMED` (`4.2.3`, `4.11.117`, `1.36.41` + `/elementor/v1/post` `is_public`/`keys_conversion_map` `EVD-016`, `EVD-V19-004`); `T02 CONFIRMED` (`401` unauth `EVD-V8-003`); `T03 NOT_TESTED` (zero `R2` `Contributor` account `BLK-02`).
- **Status:** `NOT_TESTED_R2` (`P1` schema/version observed).

### `AP-06` — Image Optimizer `1.7.7` (`CVE-2026-109889`)
- **Transitions (`AP-06-T01`..`T03`):** `T01 CONFIRMED` (`readme.txt 1.7.7` `200 OK` `EVD-026`, `EVD-V8-005`); `T02 CONFIRMED` (`stats 401`, `backups 404` unauth); `T03 BLOCKED` (no `R2`/`R3` + destructive file deletion prohibited).
- **Status:** `PARTIALLY_CONFIRMED` (`P1`).

### `AP-07` — Yoast SEO Premium `26.8` (`CVE-2026-10821`)
- **Transitions (`AP-07-T01`..`T03`):** `T01 CONFIRMED` (`26.8 < 27.6.1` + `/yoast/v1/redirects/settings` `disable_php_redirect` arg `EVD-016`, `EVD-V19-004`); `T02 CONFIRMED` (`/redirects/list 401` unauth `EVD-026`); `T03 NOT_TESTED` (no `R2` `Author` role `BLK-02/03`).
- **Status:** `NOT_TESTED`.

### `AP-08` — Public `admin` username disclosure + uncertain MFA/recovery (`V8-FND-05`, `06`)
- **Transitions (`AP-08-T01`..`T03`):** `T01 CONFIRMED` (`5` unauth `admin` username disclosure paths `EVD-014`, `026`, `V8-003`); `T02 CONFIRMED` (`has_mfa_or_captcha_hint: false` + `authorize-application.php 302`, `/xmlrpc.php 403` `EVD-V8-003/006`); `T03 BLOCKED` (brute-force skipped + no `R2/R4` staging account `BLK-02/10`).
- **Status:** `PARTIALLY_CONFIRMED` (`P2`).

### `AP-09` — Angie / MCP / WP Abilities routes (`V8-FND-13`)
- **Transitions (`AP-09-T01`..`T03`):** `T01 CONFIRMED` (`angie 1.1.19` + `/super-admin/execute` schema `EVD-016`, `V8-003`); `T02 BLOCKED` (`401`/`403`/`404` across `12` unauth probes `EVD-V8-003`); `T03 NOT_TESTED` (role/token matrix blocked `BLK-02`).
- **Status:** `BLOCKED_BY_CONTROL` (unauthenticated) / `NOT_TESTED` (`R2`).

### `AP-10` — CORS reflection & credentialed CORS headers
- **Transitions (`AP-10-T01`..`T03`):** `T01 CONFIRMED` (arbitrary `Origin` reflected with `ACAC: true` `EVD-V8-005`); `T02 CONFIRMED` (`Origin: null` reflected with `ACAC: true` on `200`/`401`); `T03 BLOCKED` (no `R2` authenticated browser-read canary; §14 rejects calling header alone data disclosure).
- **Status:** `PARTIALLY_CONFIRMED` (`P2`).

### `AP-11` — Third-party CSS/script references & missing SRI/CSP (`V8-FND-11`, `14`)
- **Transitions (`AP-11-T01`..`T03`):** `T01 CONFIRMED` (`@import studioux.in` + bare `unpkg.com` `1` CORB + `8` font CORS errors `EVD-010`, `V8-003`); `T02 CONFIRMED` (`0/41` SRI, `17/17` missing `noopener`, `0` CSP); `T03 DISPROVED_VT_ROOT_CLEAN / OOS` (`studioux.in` root `0/92` clean `EVD-V19-003`, active third-party testing out of scope).
- **Status:** `PARTIALLY_CONFIRMED` (`P2`).

### `AP-12` — Related-domain reputation flags & cross-site references (`srgit.in`, `ar.srgit.com`)
- **Transitions (`AP-12-T01`..`T03`):** `T01 CONFIRMED` (`srgit.in 3/92`, `ar.srgit.com 1/92`, `45.81.23.22/33 1 mal/1 susp`, `www.srgit.com 0/92` `EVD-V19-003`); `T02 CONFIRMED` (`robots.txt`, `/contact-us/`, `wp/v2/users` link `srgit.in`); `T03 BLOCKED` (`BLK-04/09` out of scope).
- **Status:** `BLOCKED` (`SCP-OOS-01`).
