# WordPress CMS, Plugins & Supply-Chain Security Review (`08-WORDPRESS-CMS/WORDPRESS_AND_PLUGIN_SECURITY_REVIEW.md`)

> **SRGIT V8 §12 | OWASP:** WSTG-CONF-04/05/06, ASVS V14.2  
> **Execution Status:** Component versions verified via [EVD-018](../../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-018-parsed-surface.json), [EVD-026](../../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-026-v2-mode-b-validation.json), and live `image-optimization/readme.txt` (`EVD-V8-005`), plus `readme.html`/`license.txt` `200` & `xmlrpc.php` `403` (`EVD-V8-006`); advisories verified `2026-12-03` via Tavily MCP ([EVD-V8-002](../14-EVIDENCE/EVD-V8-002-tavily-and-schema-audit.json) + `theplus_elementor_addon` lookup). Further live `readme.txt` / custom JS reads halted cleanly when `EVD-V8-006` triggered the hosting JS anti-bot gate; staging PoCs (`R3`) remain **`BLOCKED`**.

---

## 1. WordPress Core, Theme & Plugin Risk Register (`2026-12-03`)

| Component (`Slug`) | Verified Version (`Evidence`) | Advisory / CVE Match (`2026-12-03` Verified) | Required Role / Conditions | Status & Urgency |
|---|---|---|---|---|
| **WordPress Core** | `7.1.5` (`EVD-018`, `026`) | Current Nov 18, 2026 security release (fixes 20 core issues incl. Template Part block privilege escalation) | N/A | **`CURRENT / POSITIVE`** |
| **`elementor-pro`** | `4.2.1` (`EVD-018`) | **`CVE-2026-32475`** (CVSS `9.0 Critical`, fixed `4.2.2`, 5 PoCs / 2 weaponized): Unauthenticated arbitrary PHP file upload in Forms File Upload widget | Unauth **IF** a Form File Upload field exists (`0/54` crawled public pages contain one per `EVD-026`) | **`P0` Immediate Upgrade** (`>= 4.2.2` / latest) |
| **`megamenu` (+ `megamenu-pro`)** | `3.10.6` (`EVD-018`) + Pro `2.4.2` (`EVD-026`, Apr 2025) | **`CVE-2026-134992`** (CVSS `7.1`/`7.2 High`, fixed `3.10.11`, Nov 25–27, 2026): **Unauthenticated Stored XSS** (`<= 3.10.10`) | Unauthenticated + Victim view (`PR:N/UI:R`) | **`P0/P1` Urgent Upgrade** (`>= 3.10.11` + check Pro license/updates) |
| **`yoast-seo-premium`** | `26.8` (`EVD-018`) | **`CVE-2026-120413`** (`< 28.9`, active exploits CrowdSec Nov 25, unauth private post meta on `/yoast/v1/get_head`); **`CVE-2026-10821`** (`< 27.6.1`, Author+ `.htaccess` RCE); **`CVE-2026-1293`** (`<= 26.8`, `yoast-schema` XSS); **`CVE-2026-3427`** (`<= 27.1.1`, `jsonText` XSS) | Mixed (Unauth `120413`, Contributor+ `1293`/`3427`, Author+ `10821`) | **`P1` Urgent Upgrade** (`>= 28.9+`) |
| **`elementor`** | `4.2.3` (`EVD-018`, note legacy social CSS `?ver=3.24.0`) | **`CVE-2026-11905`** (`<= 4.2.3`, fixed `4.2.4`, Contributor+ private/draft post content & plaintext `post_password` leak via `/elementor/v1/post`); **`CVE-2026-109883`** (`<= 4.3.5`, CVSS `7.1`); **`CVE-2026-104718`** (`< 4.3.6`, CVSS `6.8`); **`CVE-2026-120850`** (`<= 4.3.5`). *False-Positive Excluded:* **`CVE-2026-62062` affects `4.3.0–4.3.1` only** | Contributor+ / XSS | **`P1` Urgent Upgrade** (`>= 4.3.6+`) |
| **`premium-addons-for-elementor`** | `4.11.117` (`EVD-018`) | **`CVE-2026-131766`** (`<= 4.11.119`, Broken Access Control); **`CVE-2026-131743`** (`<= 4.11.119`, Stored XSS); **`CVE-2026-129012`** (`<= 4.11.118`, CVSS `6.5`, fixed `4.11.119/120`) | Low-privilege auth | **`P1` Upgrade** (`>= 4.11.120+`) |
| **`image-optimization`** | `1.7.7` (`EVD-026` readme) | **`CVE-2026-109889`** (CVSS `6.8 Medium`, fixed `1.7.8`): Path traversal arbitrary file deletion (`<= 1.7.7`) | `Admin+` *(or via XSS/API chain)* | **`P1` Upgrade** (`>= 1.7.8+`) |
| **`ultimate-elementor` (`bsf-core`)** | `1.36.41` (`EVD-018`) | **`CVE-2026-66688`** (`<= 1.45.2`, fixed `1.45.2.1`): Contributor+ Stored XSS *(older `CVE-2024-37455` `<=1.36.31` patched in `1.36.41`)* | Contributor+ | **`P1` Upgrade** (`>= 1.45.2.1`) |
| **`contact-form-7`** | `6.1.7` (`EVD-018`) | **`CVE-2026-120406`** (`< 6.2.5`, CVSS `3.7 Low`): Nonpublic post metadata disclosure via mail-tags | Unauthenticated (if post tags echoed to submitter) | **`P2` Upgrade** (`>= 6.2.5+`) |
| **`angie`** | `1.1.19` (`EVD-026`, `2026-10-06`) | No public CVE matched in Tavily; however **Architectural Risk (`NEW-V8-001`)**: enables REST PHP RCE (`/angie/v1/super-admin/execute`) + filesystem read/list + WP Abilities/MCP registration | Admin / MCP token | **`P1` Architectural Hardening** (disable Super Admin in prod!) |
| **`marquee-addons-for-elementor`** | `3.9.93` (`EVD-018`, `026`) | Patched for 2025 CVEs (`<= 3.8.2`); no 2026 CVE identified | N/A | **`LOW / MONITOR`** |
| **`pojo-accessibility`**, **`hello-elementor`** | `4.1.4` (`EVD-026`), `3.4.6` (`EVD-018`) | No active matching CVEs returned in `2026-12-03` Tavily lookups | N/A | **`LOW / MONITOR`** |
| **`the-plus-addons-for-elementor-page-builder` (Lite) & `theplus_elementor_addon` (Pro)** | Timestamp `?ver=1796066535` on `/services/` (`EVD-015-services.html` `heading-title` CSS + Pro JS; exact build unknown) | **Newly Discovered Dual Plugin (`V8-UNK-09`):** Historical/2026 CVEs include `CVE-2026-116848` (`<= 6.5.3`, CVSS `6.4` Stored XSS), `CVE-2026-96829`, `CVE-2026-5243`, `CVE-2025-46434` (`Pro < 6.3.7` Missing Auth `6.5`/`4.3`), `CVE-2024-5341` (`heading-title` XSS `<= 5.5.4`), `CVE-2024-5455` (`<= 5.5.6` LFI), and `CVE-2023-47178` (`Pro <= 5.2.8` Unauth LFI `9.8`) | Unauth / Contributor+ | **`UNVERIFIED / CHECK IMMEDIATELY`** (`> 6.5.3+`; `readme.txt` gated in `EVD-V8-006`) |
| **`cookiez` (`CookieYes`) + 7 Custom `1.0.0` Addons** | `cookiez` version unknown (`readme 404`); `7` bespoke/niche `1.0.0` plugins (`EVD-018`) | Custom `1.0.0` add-ons lack public CVE databases; JS inspection gated by `EVD-V8-006` anti-bot challenge | N/A | **`UNVERIFIED`** (Requires plugin inventory / source audit) |

---

## 2. WordPress Architecture & Hardening Observations

- **`admin` Identity & Single-Point Privilege Exposure:** `wp/v2/users` lists only `id: 1` (`admin`). There is no editorial/non-admin content author separation visible.
- **Publicly Readable WordPress & Plugin Info Files (`EVD-026`, `005`, `006`):** Core `/readme.html` (`7,407` B) and `/license.txt` (`19,903` B) return `200 OK`; `4` plugin `readme.txt` files expose exact versions via unauthenticated `GET`, plus WordPress exposes `?ver=` query parameters across `101` asset tags (`EVD-018`).
- **`/xmlrpc.php` (`403 Forbidden`) vs `/wp-cron.php` (`HEAD 200`) & `/wp-links-opml.php` (`200`):** Apache blocks `/xmlrpc.php` cleanly (`403`, `EVD-V8-006`), whereas `/wp-cron.php` & `/wp-links-opml.php` remain open (`EVD-V8-005`).
- **Sibling Domain Link (`srgit.in`):** `robots.txt` and `wp/v2/users` user #1 `"url"` point to `srgit.in`, which holds `3 mal / 2 susp` on VirusTotal (`EVD-V8-001`), creating reputation/brand contamination even though `www.srgit.com` itself is `0/92`.
