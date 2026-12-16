# SRGIT V19 — Historical Incident Reconstruction (`11-DETECTION-IR/INCIDENT-RECONSTRUCTION.md`)

> **Forensic Honesty Rule (`1.md` §6.10):** The historical breach/outage cause is **NOT ESTABLISHED (`UNVERIFIED`)** because zero server, WAF, WordPress audit, cPanel, DNS-change, or backup logs from the incident timeframe were provided (`BLK-04`). External present-day weaknesses prove **current exposure / plausibility**, not historical root cause.

## 1. Evidence-Grounded Reconstruction Summary
- **Confirmed Fact Pattern (`2007–2026-12-04`):**
  1. `www.srgit.com` currently runs patched **WordPress `7.1.5`** (released `2026-11-18`) and returns `0/92` malicious detections on VirusTotal (`EVD-V19-003`), suggesting core rebuild/restoration activity occurred around mid-to-late November `2026` (supported by `2026-11-14` `marquee-addons` update and `2026-11-17` media timestamp).
  2. However, critical plugins stayed pinned at vulnerable older builds (`elementor-pro 4.2.1` vulnerable to actively exploited `CVE-2026-32475`, `elementor 4.2.3`, `megamenu 3.10.6`, legacy `megamenu-pro 2.4.2` untouched since `2025-04-14`, `yoast 26.8`, `image-optimization 1.7.7`).
  3. Meanwhile, sibling infrastructure retains live threat intelligence flags: `ar.srgit.com` (`1/92` malicious `2026-05-07`), `45.81.23.22/33` (`1 mal / 1 susp` in `2026-05` & `2026-11-26`), and `srgit.in` (`3 mal / 2 susp` on `2026-11-26`), yet `/robots.txt` and `wp/v2/users` (`admin`) still point to `https://srgit.in`.
  4. Domain registration `srgit.com` expires **`2026-12-19T13:31:56Z` (15 days remaining)** while OrderBox DNS keeps conflicting SPF `PermError` records (`SOA 2026011403`).

## 2. Competing Hypotheses (`BH-01..BH-04`) Status
- `BH-01` (WordPress/Plugin RCE/XSS/Privesc): `UNVERIFIED_HYPOTHESIS` — requires incident PHP/Apache access logs, file mtime timeline, and pre-restore plugin versions.
- `BH-02` (Email Spoofing / Credential Reuse / Un-MFA Admin Compromise): `UNVERIFIED_HYPOTHESIS` — requires M365/Google/WP login telemetry & DMARC/mail relay logs.
- `BH-03` (Hosting / cPanel / Shared Cert Infrastructure): `UNVERIFIED_HYPOTHESIS` — requires cPanel/SSH logs & hosting provider tickets.
- `BH-04` (Sibling Domain `srgit.in` / Supplier `studioux.in` Bleed): `UNVERIFIED_HYPOTHESIS` — requires cross-domain billing, shared cPanel account mapping, & historical DNS.

## 3. Forensic Acquisition Priority List (Owner Action Required)
1. Apache/LiteSpeed raw access & error logs (`2026-04` – `2026-12`).
2. Hosting/cPanel audit, SSH/SFTP, & File Manager modification logs.
3. WordPress database snapshot / `wp_users` / `wp_usermeta` / `wp_options` / cron events / file-mtime manifest (`wp-content/plugins`, `uploads/*.php`, `mu-plugins/`).
4. OrderBox DNS modification audit trail & registrar billing/renewal receipt (`< 2026-12-19`).
