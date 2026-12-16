# Eliminated False Positives & Verified Security Controls (`07-FINDINGS/`)

> Rigorous false-positive elimination prevents wasting engineering cycles and fulfills `main_prompt.md` §§17 & 23. Every item below was initially flagged as a potential lead during automated reconnaissance and subsequently **ruled out** through direct multi-signal verification.

## 1. False Positives Ruled Out During Validation

| Item / Lead | Initial Signal | Verification Method | Verified Reality & Reason Ruled Out | Evidence |
|---|---|---|---|---|
| **Apparent `/wp-config.php.bak` Exposure (`200 OK`, `12,208B`)** | Sensitive backup probe returned `HTTP 200` (`EVD-019`) instead of `404`. | Inspected exact HTTP response headers and HTML body content. | **False Positive:** Hosting anti-bot JS challenge page (`"One moment, please..."`, `"Please wait while your request is being verified"`, `cf-edge-cache: no-cache`). No `DB_PASSWORD`, keys, or PHP config exist in the response. | `EVD-019` |
| **Active Unauthenticated Exploitation of `CVE-2026-32475` (`Elementor Pro 4.2.1`)** | `Elementor Pro 4.2.1` falls inside critical RCE range `<= 4.2.1`. | Exhaustive paced GET sweep across **100% of all 45 published sitemap URLs** (`EVD-022` + `EVD-024`) + direct check of `/wp-content/uploads/elementor/forms/`. | **Contextually Mitigated / Not Exploitable Publicly Today:** Zero Elementor Pro Form widgets and zero file upload inputs (`type="file"`) exist across all 45 URLs (Contact Form 7 is used instead), and `/uploads/elementor/forms/` returns `404`. Version upgrade remains `P0`, but active RCE claim would be false. | `EVD-022`, `EVD-024` |
| **WordPress Search (`/?s=`) Reflected XSS** | Homepage JSON-LD advertises search endpoint `/?s={search_term_string}` without CSP. | Sent benign canary `/?s=SRGITAUDIT7391%22test%27` and inspected HTML encoding. | **Safe / Negative Finding:** Raw quotes were absent (`raw_canary_present: false`); output was properly escaped as `SRGITAUDIT7391&quot;test&#039;` across `<title>`, meta tags, and search heading DOM. | `EVD-023` |
| **Contact Form 7 Critical File Upload (`CVE-2026-114432`, CVSS 9.8)** | Contact Form 7 present across 22 pages (`EVD-022`). | Corroborated CF7 version via `readme.txt` + `?ver=` (`6.1.7`) against vendor advisory scope. | **Not Applicable:** `CVE-2026-114432` strictly affected CF7 `6.2`–`6.2.3`. Site runs `6.1.7` (subject instead to lower-severity `CVE-2026-120406`/`120407`). | `EVD-018`, `EVD-023` |
| **Ultimate Addons Legacy Flaw (`CVE-2024-37455`)** | `ultimate-elementor` detected on site. | Checked asset version `1.36.41` against fixed range (`1.36.32`). | **Not Applicable (`CVE-2024-37455`):** Site is newer (`1.36.41`), though it remains subject to `CVE-2026-66688` (`<= 1.45.2`). | `EVD-018`, `EVD-024` |
| **Unauthenticated AI/MCP Credential or Admin Endpoint Leakage** | `/wp-json/` index listed `/angie/v1/super-admin/execute`, `/mcp-credentials`, `/wp-abilities/v1/*`. | Direct paced read-only HTTP `GET` checks (`EVD-023`). | **Access Controls Active on Tested Routes:** `/angie/v1/token` (`401`), `/mcp/mcp-adapter-default-server` (`401`), `/wp-abilities/v1/abilities` (`401`), `/mcp-settings` (`403`), `/cf7/v1/contact-forms/2548` (`403`), `/mcp-credentials` (`404`). | `EVD-023` |

---

## 2. Positive Security Controls Confirmed Operating Properly

| Control Area | Verified Behavior | Evidence |
|---|---|---|
| **WordPress Core Currency** | WordPress `7.1.5` (released `2026-11-18`) is up to date at assessment time (`2026-12-02`). | `EVD-018`, `EVD-019` |
| **TLS Protocol & Cipher Hygiene** | Legacy TLS 1.0 and TLS 1.1 rejected (`TLSV1_ALERT_PROTOCOL_VERSION`); only TLS 1.2/1.3 strong AEAD ciphers (`AES-256-GCM`) negotiated; Let's Encrypt cert valid through `Jan 30 2027`. | `EVD-004` |
| **Legacy XML-RPC Surface** | `/xmlrpc.php` returns `403 Forbidden` (`239B`), blocking XML-RPC brute-force amplification and pingback abuse. | `EVD-019` |
| **Public User Registration** | `/wp-login.php?action=register` cleanly redirects (`302`) to `?registration=disabled`. | `EVD-023` |
| **Login Page Framing & Cookie Flags** | `/wp-login.php` enforces `X-Frame-Options: SAMEORIGIN`, `Content-Security-Policy: frame-ancestors 'self';`, `Referrer-Policy: strict-origin-when-cross-origin`, and sets `Secure; HttpOnly` on `wordpress_test_cookie`. | `EVD-023` |
| **Sensitive Files, VCS & Directory Listing** | `/.git/HEAD`, `/.env`, `/wp-content/debug.log` return `404`; `/wp-content/plugins/` & `/themes/` return `200 OK` with `0B` (indexing disabled). | `EVD-019` |
| **Blog Comment Attack Surface** | All 15 checked blog posts in `EVD-024` have comment forms disabled (`has_comment_form: false`). | `EVD-024` |
| **Server Banner Suppression** | `Server: Apache` header omits OS platform and minor Apache version tokens. | `EVD-005`, `EVD-010` |
| **Hosting Anti-Bot Challenge Layer** | Sensitive/high-frequency anomaly probes receive a JavaScript challenge (`One moment, please...`), adding automated scanner friction. | `EVD-019` |
