# Prioritized Remediation & Architectural Improvement Roadmap (`18-REMEDIATION/REMEDIATION_ROADMAP.md`)

> **SRGIT V8 §23 | Objective D:** Actionable, owner-assigned fixes with exact verification criteria to eliminate current CVEs, close attack chains (`angie 1.1.19` + auth gaps), and prepare for retest.

---

## 1. `P0` — Emergency Actions (0–7 Days)

| Item | Finding(s) | Exact Engineering Fix | Target Owner | Verification / Exit Criteria |
|---|---|---|---|---|
| **REM-01** | `V8-FND-01` (`VULN-001`) | Consolidate duplicate `v=spf1` TXT records on `sunrise.earth.orderbox-dns.com` into **one valid SPF record** covering authorized mailers (Google Workspace / M365 / Titan); publish `_dmarc.srgit.com` initially at `v=DMARC1; p=quarantine; rua=mailto:...` (moving to `p=reject` after 14-day RUA monitoring) + configure DKIM | DNS / Mail Admin | Authoritative `dig +short TXT srgit.com` returns 1 `v=spf1`; `_dmarc.srgit.com` resolves valid DMARC |
| **REM-02** | `V8-FND-02`, `V8-FND-03` (`VULN-002`, `003A`) | Upgrade **`elementor-pro`** from `4.2.1` to **`>= 4.2.2`** (latest 4.x) and **`megamenu`** from `3.10.6` to **`>= 3.10.11`** immediately; verify active `megamenu-pro` license/currency (`2.4.2` Apr 2025); audit `/wp-content/uploads/` for unexpected `.php` files as standard precaution | WordPress Admin / Web Dev | HTML `?ver=` tags confirm updated builds; `0` PHP files in `uploads/` |
| **REM-03** | `V8-FND-05` (`NEW-V8-001`) | Enforce **hardware/TOTP 2FA on all Admin logins**, add Turnstile/rate-limiting on `/wp-login.php`, **disable `Application Passwords`** (`add_filter('wp_is_application_passwords_available', '__return_false')`), and **disable `Angie` Super Admin Mode (`/angie/v1/super-admin/*`), unused MCP servers (`/mcp/*`, `/elementor-mcp-composer/*`), and `wp-abilities` remote execution** in production | WordPress Admin / Security | `wp-login.php` prompts 2FA; `/wp-admin/authorize-application.php` disabled; `/angie/v1/super-admin/execute` & `/mcp/*` removed or gated strictly |

---

## 2. `P1` — Short-Term Remediation (7–30 Days)

| Item | Finding(s) | Exact Engineering Fix | Verification / Exit Criteria |
|---|---|---|---|
| **REM-04** | `V8-FND-04`, `07`, `08`, `09`, `10`, `12`, `V8-UNK-09` | Update all outdated vulnerable plugins in staging first, then production:<br>• **`yoast-seo-premium`**: `26.8` -> **`>= 28.9`** (closes `CVE-2026-120413`, `10821`, `1293`, `3427`)<br>• **`elementor` (core)**: `4.2.3` -> **`>= 4.3.6`** (closes `CVE-2026-11905`, `109883`, `104718`, `120850`)<br>• **`premium-addons-for-elementor`**: `4.11.117` -> **`>= 4.11.120`** (closes `131766`, `131743`, `129012`)<br>• **`image-optimization`**: `1.7.7` -> **`>= 1.7.8`** (closes `CVE-2026-109889`)<br>• **`ultimate-elementor`**: `1.36.41` -> **`>= 1.45.2.1`** (closes `CVE-2026-66688`)<br>• **`contact-form-7`**: `6.1.7` -> **`>= 6.2.5`** (closes `CVE-2026-120406`)<br>• **`theplus_elementor_addon`**: verify exact build & upgrade **`> 6.5.3+`** (`CVE-2026-116848` / `96829` / `2025-46434`) | Plugin inventory + HTML `?ver=` / `readme.txt` checks verify patched versions |
| **REM-05** | `V8-FND-06` (`VULN-004` + `NEW-V2-003`) | Eliminate reliance on exposed username `admin` (create dedicated non-`admin` account with unique display name/nickname, block `/wp-json/wp/v2/users` for unauthenticated callers, disable author archives/author-sitemap or rewrite author slugs, filter `oEmbed` `author_name` & RSS `<dc:creator>`, fix profile `"url": "https://srgit.in"`) | All 5 vectors return `401/403/404` or non-login display names |
| **REM-06** | `V8-FND-10` (`VULN-008`) | Add Cloudflare Turnstile / hCaptcha + server-side submission throttling to Contact Form 7 form `wpcf7-f2548` | Automated unauth form posts fail anti-bot check |
| **REM-07** | `V8-FND-11` (`VULN-005` + `NEW-V8-003`) | Clean/audit sibling domains **`srgit.in`** (`3 mal/2 susp` VT) & **`ar.srgit.com`** (`1/92` VT); update `robots.txt` (`www.srgit.com` pointing to `srgit.in`); remove bare `<script src="https://unpkg.com">` & self-host `studioux.in/mockupdesign/style.css`; enforce `rel="noopener noreferrer"` on `target="_blank"` links | `0` unpinned third-party links; clean VT reviews post-remediation |

---

## 3. `P2` / `P3` — Hardening & Governance (30–60 Days)

| Item | Finding(s) | Exact Engineering Fix |
|---|---|---|
| **REM-08** | `V8-FND-13`, `V8-FND-14` (`VULN-006`, `007`) | Replace default WP REST wildcard `Access-Control-Allow-Origin` reflection (`rest_send_cors_headers`) with strict allowlist (omitting `Origin: null`); deploy `HSTS`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, and phased **Content-Security-Policy** (`Content-Security-Policy-Report-Only` first) + `SRI` |
| **REM-09** | `V8-FND-15`, `V8-UNK-03/04/09` | Block HTTP access to `/readme.html`, `/license.txt`, `readme.txt`, `wp-links-opml.php`, direct external `/wp-cron.php` (move to OS cron); add `/.well-known/security.txt`, DNS `CAA`, `DNSSEC`, MTA-STS, & TLSRPT; split public web TLS cert SANs from cPanel/webmail control planes; audit the `7` custom `1.0.0` plugins & confirm `CookieYes` (`cookiez`) / `theplus_elementor_addon` versions; implement automated WAF/SIEM alerting on auth/REST anomalies |
