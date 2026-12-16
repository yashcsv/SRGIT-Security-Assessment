# Newly Discovered Security Findings & Gaps (`NEWLY_DISCOVERED_SECURITY_FINDINGS.md`)

> **Stage 8 (`main_prompt2.md` §2 Obj. B, §8, §15):** Evidence-backed security weaknesses, expanded vectors, and newly verified component advisories uncovered during V2 that V1 missed or misclassified. Zero duplicate inflation—each item represents distinct, actionable security insight verified in `EVD-016`, `EVD-026`, `EVD-027*`, and `EVD-028`.

---

| New Finding ID | Title | Mode / Evidence Level | Affected Component | CVSS 4.0 Base Score & Vector | Remediation Priority | Link to V1 |
|---|---|---|---|---|---|---|
| **`NEW-V2-001`** | Outdated `Image Optimizer 1.7.7` (`CVE-2026-109889` <= `1.7.7` Admin+ Path Traversal File Deletion) & Stale `Max Mega Menu Pro 2.4.2` (`Apr 2025`) | Mode A/B (`E2`: `EVD-026`, `cve.org`/Patchstack) | `image-optimization` (`1.7.7`) & `megamenu-pro` (`2.4.2`) | **`5.9` Medium** (`CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N`) | **`P1`** *(with plugin patch batch)* | Missed in V1 plugin/CVE audit |
| **`NEW-V2-002`** | Login Surface Lacks Observable Frontend MFA/CAPTCHA Controls While WordPress `Application Passwords` Endpoint Remains Enabled | Mode B (`E2`: `EVD-016`, `EVD-026`) | `/wp-login.php`, `/wp-admin/authorize-application.php`, `wp/v2/.../application-passwords` | **`2.3` Low** (`CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N`) | **`P1`** *(high leverage paired with `admin` leaks)* | Missed completely in V1 |
| **`NEW-V2-003`** | Expanded Username Enumeration via `oEmbed` (`/wp-json/oembed/1.0/embed`) & RSS `/feed/` (`<dc:creator>` + Exact WP Generator Version) | Mode B (`E3`: `EVD-026`) | `/wp-json/oembed/1.0/embed`, `/feed/` | **`6.9` Medium** (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N`) | **`P1`** *(must pair with `VULN-004` fix)* | Missed 2 of 5 vectors in V1 `VULN-004` |
| **`NEW-V2-004`** | Permissive CORS Preflight (`Authorization` Allowed), Sandboxed `Origin: null` Reflection, & Unauthenticated CORS Headers on `401` Routes | Mode B (`E3`: `EVD-026`) | WordPress REST API (`OPTIONS` & `401` responses) | **`2.1` Low** (`CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:L/VI:N/VA:N/SC:L/SI:N/SA:N`) | **`P2`** | Deepens & clarifies V1 `VULN-006` |
| **`NEW-V2-005`** | Confirmed SRGIT Ownership of VT-Flagged `srgit.in` (`EVD-027b`) + Shared VPS Footprint with `studioux.in` (`91.232.125.62`) + Absent Email Transport Policies (`MTA-STS`/`TLSRPT`/`BIMI`) | Mode A (`E1` RDAP / `E3` DNS: `EVD-027*`) | `srgit.in`, `studioux.in`, `_mta-sts.srgit.com`, `_smtp._tls.srgit.com` | **Governance / Posture Gap** *(Tracks under `VULN-001`/`VULN-005`)* | **`P1` (`srgit.in`) / `P3` (`MTA-STS`)** | Clarifies ownership & removes V1 `unpkg.com` overclaim |
| **`NEW-V2-006`** | Exposed Operational Endpoints (`/wp-cron.php`, `/wp-links-opml.php`, `/wp/v2/types`), Unverified `CookieYes` Standalone Version, Missing `SameSite` on `wordpress_test_cookie`, & Missing `/.well-known/security.txt` | Mode B (`E2`: `EVD-026`, `EVD-028`) | Web Root, `wp-login.php` cookie, REST `types` | **`0.0` Informational / Hardening** | **`P3`** | Missed in V1 hygiene audit |

---

## Detailed Summaries of New Findings

### `NEW-V2-001`: `Image Optimizer 1.7.7` (`CVE-2026-109889`) & Stale `Max Mega Menu Pro 2.4.2`
- **Observation (`EVD-026`):** Reading `/wp-content/plugins/image-optimization/readme.txt` established `Stable tag: 1.7.7` (`06 Oct 2026`), which falls inside **`CVE-2026-109889`** (`<= 1.7.7`, fixed `1.7.8`, published `22 Nov 2026`, CWE-22 Path Traversal Arbitrary File Deletion `CVSS 3.1 6.8 Medium`, `PR:H` Admin+). Additionally, `/wp-content/plugins/megamenu-pro/readme.txt` shows `2.4.2` (`Last-Modified: Mon, 14 Apr 2025`, `Tested up to: 6.2`) — lagging >19 months behind WordPress `7.1.5`.
- **Impact & Fix:** If an admin account is compromised, `CVE-2026-109889` permits deleting critical server files (`wp-config.php`, `.htaccess`). Upgrade `image-optimization` to `>= 1.7.8` and renew/update `megamenu-pro`.

### `NEW-V2-002`: Login Surface Lacks Observable MFA/CAPTCHA + `Application Passwords` Active
- **Observation (`EVD-016`, `EVD-026`):** `wp-login.php` renders vanilla WordPress core scripts with zero 2FA/MFA/CAPTCHA DOM hooks (`has_mfa_or_captcha_hint: false`), while `/wp-json/` advertises `application-passwords` active (`wp-admin/authorize-application.php`). Note `uael_login_form_script` (`admin-ajax.php`) is also localized in frontend JS.
- **Risk:** Adding browser-only 2FA to `wp-login.php` does **not** protect REST API endpoints if an attacker uses or tricks a logged-in admin into issuing an Application Password (`MCP`/`Angie` ecosystem makes Application Passwords actively relevant here). Enforce TOTP MFA **and** explicitly disable Application Passwords via filter unless intentionally used by whitelisted admins.

### `NEW-V2-003`: Expanded `oEmbed` & RSS `/feed/` User Enumeration Vectors
- **Observation (`EVD-026`):** Both `GET /wp-json/oembed/1.0/embed?url=https://www.srgit.com/` (`"author_name":"admin"`, `"author_url":".../author/admin/"`) and `GET /feed/` (`<dc:creator><![CDATA[admin]]></dc:creator>`, `<generator>https://wordpress.org/?v=7.1.5</generator>`) publicly expose `admin`.
- **Why Critical to Fix:** Implementing only V1's `/wp/v2/users` + `author-sitemap.xml` block leaves `oEmbed` and `/feed/` still leaking the admin identity. Add `oembed_response_data` sanitization and `<dc:creator>` author-display replacement in the hardening MU-plugin.

### `NEW-V2-004`–`006`: Deep CORS Preflight/`null` Reflection, `srgit.in` RDAP Ownership & Operational Hygiene
- **CORS (`NEW-V2-004`):** `OPTIONS /wp-json/wp/v2/posts` exposes `Authorization, X-WP-Nonce` cross-origin, `Origin: null` reflects `ACAO: null` + `ACAC: true`, and `401` routes still attach untrusted `ACAO` + `ACAC: true`.
- **Ownership & Email Transport (`NEW-V2-005`):** Passive NIXI RDAP (`EVD-027b`) confirmed `srgit.in` belongs to `"SunRise Group of International  Technology"` (hosted alongside `studioux.in` on `91.232.125.62` via `ns1/ns2.studioux.in`), making VirusTotal detections (`3 mal / 2 susp`) an urgent first-party asset-cleanup decision (`§15`), alongside absent `_mta-sts.srgit.com` and `_smtp._tls.srgit.com` (`EVD-027`).
- **Operational Hygiene (`NEW-V2-006`):** `HEAD /wp-cron.php` (`200 OK`), `/wp-links-opml.php` (`200 OK`, WP version comment), `/wp/v2/types` (`200 OK`, internal CPT names), `wordpress_test_cookie` missing explicit `SameSite`, and `/.well-known/security.txt` (`404 Not Found`) complete the application hardening picture. *(Meanwhile, `20` sensitive REST endpoints returned `401/403/404`, non-image media returned `[]`, `TRACE /` returned `405`, and cold front-end pages emitted zero cookies.)*
