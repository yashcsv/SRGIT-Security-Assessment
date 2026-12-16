# Detection, Logging & Incident Response Report (`19-DETECTION/DETECTION_AND_RESPONSE_REPORT.md`)

> **SRGIT V8 §19 | Status: External Detection Verified Live (`0/54` Browser REST Friction vs Immediate Sensitive-Path JS Anti-Bot Trigger in `EVD-V8-006`); Internal SIEM / Alerting / IR Verification `BLOCKED`**

---

## 1. Observed External Telemetry & Detection Friction

1. **Differential Detection Behavior (`EVD-026`, `EVD-V8-003` vs `EVD-V8-006`):**
   - **Browser Same-Origin API Sweeps (`EVD-V8-003`) & Mode B (`EVD-026`):** `56` Mode B HTTP checks (`2026-12-02`) and **`54` live Chrome `GET` REST fetches (`2026-12-03`)** including `/angie/v1/super-admin/*`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/*`, `/oembed/1.0/proxy`, `/wp-block-editor/v1/url-details`, and CORS reflection tests completed with **`0` rate-limit `429` or JS challenge responses**.
   - **Sensitive-File Non-Browser Probes (`EVD-V8-006` — Positive Hosting Defense Observed):** Immediately after a Python `urllib` client sequentially queried `/wp-content/debug.log`, `/.git/HEAD`, `/wp-config.php~`, and `/wp-config.php.bak` (each returning `404`), the very next request (`/wp-content/uploads/`) and every subsequent request from that client triggered a **`~12.1 KB` JS nonce/reload anti-bot challenge (`200 OK` soft-gate)**, halting further scripted `readme.txt` and static REST sweeps cleanly under RoE stop conditions.
2. **External Threat Signal Gaps (`EVD-V8-001`, `027`):**
   - Authoritative DNS lacks `DMARC` (`rua=` / `ruf=`) reporting, depriving SRGIT of visibility into external domain spoofing campaigns.
   - `srgit.in` (`3 mal / 2 susp` on `2026-11-26`) and `ar.srgit.com` (`1 mal` on `2026-05-07`) carry active VirusTotal detections without publicly visible `security.txt` contact metadata (`/.well-known/security.txt` returned `404`).

---

## 2. Internal SIEM, Audit Logging & Containment Verification (`BLOCKED`)

Per `SRGIT V8 §19`, evaluating whether alerts fire, whether logs capture identity/IP/action/correlation, and measuring MTTD/MTTR requires access to WAF logs, Apache/Nginx access/error logs, WordPress security audit plugins (e.g., WP Activity Log), SIEM dashboards, or SOC/engineering contacts.
- **Workspace Reality:** Zero log exports, SIEM/Splunk access (`not connected`), hosting access, or SOC verification channels were provided -> **All internal detection, correlation, and alert-firing tests (`V8-DET-01`) are `BLOCKED`.**

---

## 3. Recommended Detection Engineering Rules (To Deploy & Test During Retest)

1. **Critical REST & Super-Admin Alerting:** High-priority real-time alert on ANY HTTP `200`/`401`/`403` hit to `/wp-json/angie/v1/super-admin/*`, `/wp-json/angie/v1/snippets/*/publish`, `/wp-json/mcp/*`, `/wp-json/wp-abilities/v1/*`, `/wp-json/wp/v2/users/*/application-passwords`, and `/wp-json/yoast/v1/redirects*`.
2. **Exploit-Signature WAF / Log Rules:** Alert and block `/wp-json/elementor/v1/post` queries containing `is_public=false` or `keys_conversion_map` (`CVE-2026-11905`), unauthenticated `POST wp-admin/admin-ajax.php` (`action=elementor_pro_forms_send_form` w/ multipart double upload headers `CVE-2026-32475`), and spikes against `/wp-json/yoast/v1/get_head` (`CVE-2026-120413`).
3. **DMARC Telemetry:** Publish `rua=mailto:dmarc@srgit.com` in `_dmarc.srgit.com` to ingest daily spoof/SPF/DKIM failure telemetry.
