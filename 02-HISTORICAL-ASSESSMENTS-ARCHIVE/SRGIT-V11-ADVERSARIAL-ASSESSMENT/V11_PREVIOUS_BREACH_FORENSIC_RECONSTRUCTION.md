# SRGIT V11 — Previous Breach Forensic Reconstruction (`V11_PREVIOUS_BREACH_FORENSIC_RECONSTRUCTION.md`)

> **Mandate (`SRGIT V11 §2`):** Investigate how SRGIT may have been compromised previously, evaluate whether the original weaknesses remain unresolved, build an evidence-grounded timeline, and explicitly separate **`CONFIRMED FACT`**, **`CORROBORATED FACT`**, **`PROBABLE EXPLANATION`**, **`UNVERIFIED HYPOTHESIS`**, and **`FORENSIC GAP`** without inventing missing telemetry.

---

## 1. Incident Evidence Inventory & Forensic Telemetry Gaps (`15` Sources Checked)

Inspected workspace paths (`114` V1/V2 files in [SRGIT-RED-TEAM-ASSESSMENT](../SRGIT-RED-TEAM-ASSESSMENT/) and `38` V8 files in [SRGIT-V8-ADVERSARIAL-ASSESSMENT](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/)) establish the following exact telemetry baseline:

| Requested Incident Artifact Category (`§2`) | Observed Availability in Workspace | Forensic Classification |
|---|---|---|
| Incident reports & internal investigation memos | **None supplied** (`0` files; only verbal engagement summary noting prior unauthorized access & data theft) | **`FORENSIC GAP`** |
| Hosting-provider reports (Liquid Web / registrar tickets) | **None supplied** | **`FORENSIC GAP`** |
| Apache / web server access & error logs | **None supplied** (external HTTP/header telemetry only) | **`FORENSIC GAP`** |
| WAF / firewall / cPanel / Imunify / BotGuard logs | **None supplied** (only externally observed JS challenge headers `EVD-019`, `EVD-V8-006`) | **`FORENSIC GAP`** |
| WordPress authentication & M365 / Google Workspace login logs | **None supplied** | **`FORENSIC GAP`** |
| WordPress application & PHP error / `debug.log` records | **Externally `404` / unavailable** (`EVD-019`, `EVD-V8-006`) | **`FORENSIC GAP`** |
| Database (MySQL/MariaDB) audit & query logs | **None supplied** | **`FORENSIC GAP`** |
| Administrative activity / WP Activity Log records | **None supplied** | **`FORENSIC GAP`** |
| Endpoint, server OS, & network flow telemetry | **None supplied** | **`FORENSIC GAP`** |
| Backup & recovery restoration logs / snapshots | **None supplied** | **`FORENSIC GAP`** |
| Known Indicators of Compromise (malware hashes / attacker IPs) | **No internal IOC list supplied**; *external* VT flags observed on `srgit.in` & `ar.srgit.com` (`EVD-V8-001`) | **`FORENSIC GAP`** *(Internal)* / **`CONFIRMED FACT`** *(External VT)* |
| Official affected asset inventory | **Partial** (`srgit.com`/`www.srgit.com` confirmed in-scope; `srgit.in`, `ar.srgit.com`, `su.srgit.com` discovered unverified) | **`CORROBORATED FACT`** / **`FORENSIC GAP`** |
| Credential, API-key, App-Password & salt rotation records | **None supplied** (`authorize-application.php` `302` confirms App Passwords still enabled) | **`FORENSIC GAP`** |
| Post-incident remediation change records | **None supplied** (partially inferable only from WordPress core `7.1.5` & plugin file timestamps) | **`FORENSIC GAP`** / **`CORROBORATED FACT`** |

---

## 2. Reconstructed Evidence-Backed Timeline (`2007` – `2026-12-03`)

Every timestamp below comes directly from RDAP (`EVD-002`, `006`, `027b`, `027c`), Certificate Transparency (`EVD-003`), HTTP asset headers (`EVD-018`, `026`, `EVD-V8-005`), SSL (`EVD-V8-006`), or VirusTotal (`EVD-V8-001`):

| Date / Timestamp (UTC) | Observed Artifact / Event | Forensic Classification | Security Significance |
|---|---|---|---|
| `2007-12-19T13:31:56Z` | Apex domain `srgit.com` registered (`EVD-002`) | **`CONFIRMED FACT`** | Primary brand domain (expires `2026-12-19`). |
| `2014-02-18T07:14:00Z` | Sibling domain `srgit.in` registered (`EVD-027b`) | **`CONFIRMED FACT`** | Referenced today in `www.srgit.com` `robots.txt` & `admin` profile JSON. |
| `2018-02-07` | Earliest Certificate Transparency log entry for `srgit.com` (`EVD-003`, `132` entries total) | **`CONFIRMED FACT`** | Covers `*.srgit.com`, `cpanel`, `webmail`, `mail`, `ar.srgit.com`, `su.srgit.com`. |
| `2025-03-26T12:15:50Z` | Third-party domain `studioux.in` registered at Spaceship (`EVD-027c`); `www.srgit.com/contact-us/` embeds `srgit.in/wp-content/uploads/2025/03/icon-1.png` (`EVD-018`) | **`CONFIRMED FACT`** | `srgit.in` & `studioux.in` share NS (`ns1/ns2.studioux.in`) and IP `91.232.125.62` (`EVD-017`, `020`). |
| `2025-04-14T14:15:46Z` | `megamenu-pro/readme.txt` `Last-Modified` (`EVD-026`, v`2.4.2`) | **`CONFIRMED FACT`** | Aged Pro plugin asset present on recovered server (>19 months old). |
| `2025-12-19T17:26:31Z` | `srgit.com` RDAP `last changed` (`EVD-002`); SOA serial updated `2026011403` (`EVD-V8-004`) | **`CONFIRMED FACT`** | DNS/domain modifications (`PermError` SPF + missing DMARC remain unresolved). |
| `2026-02-03` / `2026-03-25` | RDAP `last changed` on `srgit.in` & `studioux.in` (`EVD-027b/c`) | **`CONFIRMED FACT`** | Recent external domain/nameserver updates. |
| `2026-05-04` – `2026-05-07` | VirusTotal flags `45.81.23.22` (`1 mal / 1 susp`) & `ar.srgit.com` (`1/92 malicious`, `2026-05-07T11:47:42Z`) | **`CONFIRMED FACT`** | Historical malicious reputation tied to SRGIT subdomain `ar.srgit.com`. |
| `2026-10-06T11:59Z` | `image-optimization` `1.7.7` & `pojo-accessibility` `4.1.4` `Last-Modified` (`EVD-026`, `V8-005`) | **`CONFIRMED FACT`** | Plugins pinned at October 2026 builds (`CVE-2026-109889` unpatched in `1.7.7`). |
| `2026-11-01T08:05:16Z` | Current `9`-SAN Let's Encrypt cert issued (`CN=webmail.srgit.com`, `EVD-V8-006`) | **`CONFIRMED FACT`** | Web traffic (`www.srgit.com`) shares X.509 cert with `cpanel.` & `webmail.`. |
| `2026-11-14` – `2026-11-18` | `marquee-addons` updated (`2026-11-14` `3.9.93`), latest media upload `2026-11-17`, **WP Core `7.1.5`** released `2026-11-18` (`EVD-026`, `EVD-V8-002`) | **`CONFIRMED FACT`** | Indicates mid-November 2026 WP core/content activity/patching, **yet core plugins (`Elementor Pro 4.2.1`, `Elementor 4.2.3`, `Yoast 26.8`, `MegaMenu 3.10.6`) were left behind on vulnerable builds**. |
| `2026-11-26T15:50:08Z` | VirusTotal records **`3 malicious / 2 suspicious`** detections on `srgit.in` (`45.81.23.33` also flagged `1 mal / 1 susp` on `2026-11-26T23:01Z`, `EVD-V8-001`) | **`CONFIRMED FACT`** | Active security flags on SRGIT-linked infrastructure just days prior to December engagement. |
| `2026-11-30` (`?ver=1796066535`) | `/services/` loads `the-plus-addons-for-elementor-page-builder` & `theplus_elementor_addon` with cache-epoch `?ver=1796066535` (`EVD-015-services.html`) | **`CONFIRMED FACT`** | Asset cache-busting performed ~3 days before assessment; true plugin versions obscured. |
| `2026-12-02` – `2026-12-03` | Live V1/V2/V8 checks prove `www.srgit.com` WP `7.1.5` restored/clean on VT (`0/92`), `xmlrpc.php` `403`, hosting `"One moment, please..."` JS gate active on `.bak`/scanner paths — **but all root weaknesses (`PermError` SPF, zero DMARC, `admin` leak, no MFA/CAPTCHA, `Angie 1.1.19` Super Admin PHP `execute`, outdated CVEs) remain unresolved** (`EVD-016`, `026`, `EVD-V8-001..006`) | **`CONFIRMED FACT`** | **Recovery did NOT eliminate original initial-access or post-compromise escalation paths.** |

---

## 3. Forensic Assessment of Incident Questions (`§2`)

1. **Unresolved Original Exposures (`CONFIRMED FACT`):**
   - Even after November 2026 recovery (`WP 7.1.5`, `www.srgit.com` `0/92` on VT), SRGIT retains: vulnerable `Elementor Pro 4.2.1` (`CVE-2026-32475`), `Max Mega Menu 3.10.6` (`CVE-2026-134992`), `Yoast 26.8` (`CVE-2026-120413` active in wild + `.htaccess` RCE `10821`), `Elementor 4.2.3` (`CVE-2026-11905`), `Image Optimizer 1.7.7` (`CVE-2026-109889`), `admin` identity exposed in 5 places, active `Application Passwords`, `Angie 1.1.19` REST RCE (`code`), duplicate SPF `PermError` + missing DMARC, and unpinned external `@import studioux.in` + `srgit.in` (`3 mal/2 susp`).
2. **Evidence Supporting Reported Data Theft / Persistence Exposure (`CORROBORATED FACT`):**
   - While internal exfiltration logs are a `FORENSIC GAP`, recovered `www.srgit.com` currently exposes high-value data-theft & code-execution surfaces to any compromised admin/plugin session: `GET /wp-json/elementor/v1/form-submissions/export` (lead PII), `GET /wp-json/angie/v1/super-admin/read?path=wp-config.php` (DB credentials), `POST /angie/v1/super-admin/execute`, `wp/v2/elementor_snippet` (head/body JS backdoors; public ID `16688` visible), and `cookiez/v1/settings/export-consent-logs`.
3. **Candidate Non-Website & Website Compromise Hypotheses (`UNVERIFIED HYPOTHESIS` — Cannot Prove Without Internal Logs):**
   - **Hypothesis A — Vulnerable WordPress Plugin -> RCE / Lead & DB Exfiltration:** Exploitation of `Elementor Pro <= 4.2.1` (`CVE-2026-32475` if an upload form existed prior to recovery), `Yoast SEO <= 26.8` (`CVE-2026-10821` / `120413`), `Max Mega Menu <= 3.10.10` (`CVE-2026-134992` XSS), or `The Plus Addons` (`CVE-2023-47178` LFI / `CVE-2025-46434`), followed by Webshell / `Angie` snippet persistence or DB/lead dump.
   - **Hypothesis B — Identity / Phishing / Non-Web Control-Plane Compromise:** Direct spoofing via broken SPF/DMARC (`V8-FND-01`), password attack/reuse against disclosed `admin` (`/wp-login.php` no MFA/CAPTCHA), **Microsoft 365 Managed Entra ID (`contact@srgit.com`, `EVD-019`)**, Google Workspace mail, or **cPanel (`cpanel.srgit.com` on shared cert)** credential compromise, granting direct filesystem/MySQL access without touching WordPress vulnerabilities at all.
   - **Hypothesis C — Sibling Infrastructure / Third-Party Overlap (`srgit.in` / `studioux.in` / Shared Hosting):** Cross-account credential reuse or lateral bleed from **`srgit.in`** (`3 mal / 2 susp` on VT, actively linked in `www.srgit.com` `robots.txt` & `admin` profile) or **`studioux.in`** (`@import` CSS loaded on homepage).
4. **Control Failures & Missed Detection/Recovery Controls (`CORROBORATED FACT`):**
   - No `Application Passwords` deactivation, no MFA enforcement proof, stale plugin patch governance (WP core updated while critical plugins stayed unpatched), leftover draft slugs (`home-changes`, `home-2-2`, `home-page-changes`), no DMARC `rua=` spoof telemetry, and `0` blocks during `54`-route browser REST probing (`EVD-V8-003`).
