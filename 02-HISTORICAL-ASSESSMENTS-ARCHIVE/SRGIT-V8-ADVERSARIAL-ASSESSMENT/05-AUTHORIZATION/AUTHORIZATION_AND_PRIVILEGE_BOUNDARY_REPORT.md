# Authorization & Privilege-Boundary Report (`05-AUTHORIZATION/AUTHORIZATION_AND_PRIVILEGE_BOUNDARY_REPORT.md`)

> **SRGIT V8 §9 | OWASP:** WSTG-ATHZ-01/02/03/04, API1/API3/API5  
> **ASVS:** V4.1, V4.2, V4.3  
> **Execution Status:** Unauthenticated REST authorization probes verified on `20` routes (`EVD-026`); low-privilege (`Contributor` / `Author`) & CVE-driven broken-access-control surfaces verified via version & REST schema matching (`EVD-016`, `EVD-V8-002`). **Live vertical/horizontal multi-role testing (`R2`) is `BLOCKED`** — zero test accounts across roles (`Subscriber`, `Contributor`, `Author`, `Editor`, `Administrator`) or synthetic tenant records were supplied.

---

## 1. Observed Unauthenticated Boundaries vs. Untested Authenticated Boundaries

### A. Confirmed Unauthenticated Access Enforcement (Read-Only Probes)
Across `20` administrative/sensitive REST endpoints tested in `EVD-026` (including form submissions export, `wp/v2/settings`, `users/me`, Elementor One logs/settings, Image Optimizer stats, Yoast redirects, Site Health, CookieYes consent export, and Ally analytics), unauthenticated requests received `401 Unauthorized` (`rest_forbidden` / `rest_not_logged_in`). Only intended public collections (`/posts`, `/pages`, `/media`, `/types`, `/taxonomies`, `/statuses`, `/oembed/1.0/embed`, `/cookiez/v1/banner/geo`, and `/wp/v2/users`) returned `200 OK` (with `/wp/v2/users` constituting an unintended user-enumeration leak).

### B. Identified Post-Authentication & Unauthenticated Broken-Access-Control Exposures (Code/Version-Matched)

| Surface / Finding | Required Role | Security Boundary Failure Mechanism | Verified Evidence | Runtime Proof Status |
|---|---|---|---|---|
| **Elementor `4.2.3` — `/wp-json/elementor/v1/post`** (`CVE-2026-11905`) | `Contributor+` | Missing authorization checks on exposed `is_public` and `keys_conversion_map` parameters allow reading full `post_content` and plaintext `post_password` of private, draft, pending, and future posts authored by Admins/Editors | Schema args `is_public` & `keys_conversion_map` observed in `EVD-016`; Tavily CVE verified (`<= 4.2.3`, fixed `4.2.4`) | `BLOCKED` (no `Contributor` creds) |
| **Yoast SEO Premium `26.8` — `/yoast/v1/get_head`** (`CVE-2026-120413`) | `Unauthenticated` | Fails to verify post visibility before returning SEO metadata (`title`, `author`, `date`, content excerpt) for known/guessed private post URLs; CrowdSec tracking active exploits since `2026-11-25` | `v26.8` + route in `EVD-016`/`018`; live `200 OK` on `/` (`EVD-V8-003`); Tavily `< 28.9` | `R1` `200` on `/` confirmed; private-post test **`BLOCKED`** (needs synthetic private post URL on `R2`/`R3`) |
| **Yoast SEO Premium `26.8` — `/yoast/v1/redirects*`** (`CVE-2026-10821`) | `Author+` | Redirect creation endpoint accessible to `Author` fails to sanitize newlines into `.htaccess` when `disable_php_redirect` / file mode is enabled -> OS/PHP RCE via `auto_prepend_file` | `/yoast/v1/redirects` & `settings` (`disable_php_redirect`) in `EVD-016`; Tavily `< 27.6.1` | `BLOCKED` (no `Author` creds / staging) |
| **Premium Addons `4.11.117`** (`CVE-2026-131766`, `131743`, `129012`) | `Subscriber/Contributor+` | Broken access control (`131766 <= 4.11.119`) & Stored XSS (`131743`, `129012 <= 4.11.118`) | `?ver=4.11.117` in `EVD-018`; Tavily verified | `BLOCKED` (no `Subscriber`/`Contributor` creds) |
| **Image Optimizer `1.7.7`** (`CVE-2026-109889`) | `Admin+` *(or chained via XSS/MCP)* | Path traversal arbitrary file deletion (`<= 1.7.7`, fixed `1.7.8`) | `Stable tag: 1.7.7` in `EVD-026`; Tavily verified | `BLOCKED` (no `Admin` staging) |
| **Angie `1.1.19` + Abilities API + MCP** | `Admin` *(expected; exact capability per route unverified)* | `/angie/v1/super-admin/{execute,list,read}`, `/angie/v1/snippets/{id}/publish`, `/wp-abilities/v1/abilities/*/run`, `/mcp/mcp-adapter-default-server` centralize PHP RCE and raw filesystem I/O inside REST routes | Routes & `code`/`path` schema observed in `EVD-016`; `window.angiePlugin` `1.1.19` in `EVD-026` | `BLOCKED` (no role accounts to verify lowest permitted role!) |

---

## 2. Role-vs-Resource Authorization Matrix (`SRGIT V8 §9` — Incomplete Due to Missing Credentials)

| Role | Can Access Public Routes? | Observed / CVE-Assessed Boundary Gaps | V8 Live Multi-Role Matrix Status |
|---|---|---|---|
| **Anonymous (`Unauthenticated`)** | Yes | Leaks `admin` user (`5` vectors), `elementor_snippet` metadata, `search` internal template `?elementor_library=testimonials`; schema (`421` routes), `4` plugin readmes, `readme.html`/`license.txt` open; `CVE-2026-134992` (MegaMenu), `CVE-2026-120413` (Yoast `get_head`), dormant `CVE-2026-32475` (Elementor Pro) | **`46` sensitive routes verified `401/403/404`** (`EVD-V8-003`, incl. `angie`/`mcp`/`wp-abilities`/SSRF); remaining `131` static `GET` CLI probes halted politely on `EVD-V8-006` anti-bot trigger |
| **Subscriber** | Not Tested | Untested against `angie`, `mcp`, `wp-abilities`, `elementor-one`, `bsf-core`, `ea11y`, `cookiez` (`R2` blocked) | **`BLOCKED`** — No Subscriber test account |
| **Contributor** | Not Tested | Exposed via component versions to `CVE-2026-11905` (private post password leak), `CVE-2026-104718` / `109883` / `120850` (Elementor XSS), `CVE-2026-1293` / `3427` (Yoast XSS), `CVE-2026-129012` / `131766` (Premium Addons), `CVE-2026-66688` (UAE XSS) -> XSS escalates directly to Admin | **`BLOCKED`** — No Contributor test account |
| **Author** | Not Tested | Exposed to `CVE-2026-10821` (`.htaccess` directive injection -> RCE) if file-based redirects active | **`BLOCKED`** — No Author test account |
| **Editor** | Not Tested | Untested for `wp/v2/elementor_snippet`, `angie/v1/*`, `elementor/v1/*` privilege separation | **`BLOCKED`** — No Editor test account |
| **Administrator** | Not Tested | Single user `id=1` (`admin`) observed in `wp/v2/users`; combined with `angie/v1/super-admin/execute` (`code`), `wp-abilities/v1`, `mcp`, `Application Passwords`, and no observed MFA | **`BLOCKED`** — No Admin test account |
