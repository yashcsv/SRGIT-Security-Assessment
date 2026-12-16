# SRGIT V11 — Detection, Logging & Incident Response Assessment (`V11_DETECTION_AND_RESPONSE_ASSESSMENT.md`)

> **Mandate (`SRGIT V11 §3 Phase 7 & §10`):** Evaluates external detection telemetry observed across V1/V2/V8/V11 vs unverified internal alerting, SIEM correlation, credential revocation, containment, and recovery readiness.

---

## 1. Empirically Observed Detection Controls (`CONFIRMED` vs `NOT TESTED`)

| Detection Dimension | Observed Result (`EVD-019`, `026`, `EVD-V8-003`, `006`) | Assessment | Classification |
|---|---|---|---|
| **Authentication & Brute-Force Alerting** | `/wp-login.php` shows zero pre-auth CAPTCHA/Turnstile (`EVD-V8-003`); `admin` enumerated across 5 vectors; `/xmlrpc.php` blocked (`403`, `EVD-V8-006`); login lockout threshold & SIEM alerting unseen. | No external brute-force challenge on single GET; internal failed-login alert SLA unknown. | **`CONFIRMED`** (`Surface`) / **`NOT TESTED`** (`Alerts`) |
| **WAF / Anti-Bot Event Friction** | Sensitive-file sequence (`wp-config.php.bak`, `debug.log`, `.git/HEAD`) triggered hosting `"One moment, please..."` `12KB` `200 OK` JS gate (`EVD-019`, `EVD-V8-006`), whereas `54` browser REST fetches (`EVD-V8-003`) & `56` Mode B checks (`EVD-026`) caused **`0` blocks**. | WAF gates naive backup scanners, **but failed to trigger on full AI/MCP/Admin REST enumeration** and returns HTTP `200 OK`. | **`CONFIRMED`** |
| **DMARC Email Spoof Telemetry** | Absent `_dmarc.srgit.com` (`EVD-V8-004`). | **Zero `rua=` / `ruf=` spoofing visibility** across external mailers. | **`CONFIRMED FAILURE`** |
| **WP / API / DB / Endpoint / SOC Containment & Recovery** | Zero WAF access logs, Apache logs, WP Activity Log, DB audit events, EDR, or incident-response contact supplied in workspace. | Alert firing, credential-revocation time, containment playbooks, and SIEM correlation cannot be verified. | **`FORENSIC GAP`** / **`NOT TESTED`** |

---

## 2. Detection Engineering Priorities for Retest

1. Deploy `WP Activity Log` / structured Apache + REST API JSON logging shipping off-host to central syslog/SIEM (capturing User ID, IP, `X-WP-Nonce` / App-Password Auth usage, and HTTP status).
2. Configure immediate high-severity alerts on any request to `/wp-json/angie/v1/super-admin/*`, `/angie/v1/snippets/*/publish`, `/mcp/*`, `/wp-abilities/v1/*`, `/wp/v2/users/*/application-passwords`, `/yoast/v1/redirects*`, and `/wp/v2/settings` (`ea11y_unfiltered_files_upload`).
3. Publish `_dmarc.srgit.com` (`rua=mailto:dmarc@srgit.com`) and verify daily DMARC aggregate report ingestion.
