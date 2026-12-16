# Independent Asset & WordPress Architecture Inventory (`INDEPENDENT_ASSET_INVENTORY.md`)

> **Stages 3 & 6.1–6.3 (`main_prompt2.md`):** Independently rebuilt from primary DNS, RDAP, Certificate Transparency, HTTP/TLS captures (`EVD-001`..`EVD-027`), without blindly trusting V1 summaries.

---

## 1. Strict Scope Classification Register

| Asset ID | Identifier | Classification | Scope Status | IP / Target / Registrar | Ownership Confidence & Evidence |
|---|---|---|---|---|---|
| `AST-001` | `https://srgit.com/` | Primary Apex Entrypoint | `IN_SCOPE_CONFIRMED` | `69.167.168.8` -> `301` to `www.srgit.com` | **High** (`00-ENGAGEMENT/authorization.md`, `EVD-005`, `EVD-024`) |
| `AST-002` | `https://www.srgit.com/` | Canonical Production Website | `IN_SCOPE_CONFIRMED` | `69.167.168.8` (Liquid Web / Apache) | **High** (`EVD-001b`, `EVD-005`, `EVD-010`, `EVD-022`–`024`) |
| `AST-003` | `srgit.com` | Apex DNS Zone & Email Authentication | `IN_SCOPE_CONFIRMED` | PDR Ltd. / OrderBox NS (`sunrise.{earth,mars,mercury,venus}.orderbox-dns.com`) | **High** (`EVD-001b`, `EVD-002`, `EVD-021`, `EVD-027`) |
| `AST-004`..`010` | `cpanel`, `webmail`, `webdisk`, `autoconfig`, `autodiscover`, `cpcalendars`, `cpcontacts.srgit.com` | Hosting Control-Plane Subdomains | `DISCOVERED_UNVERIFIED` *(Out of Active Scope)* | `69.167.168.8` | **Medium** (CT SANs & passive DNS `EVD-003`, `EVD-007`) |
| `AST-011` | `ar.srgit.com` | Unverified Subdomain | `DISCOVERED_UNVERIFIED` *(Out of Active Scope)* | `45.81.23.22` (Alsycon B.V. NL, PTR `server.hostdel.com.`) | **Medium** (`EVD-003`, `EVD-009`, VT 1 mal/1 susp) |
| `AST-012` | `su.srgit.com` | Unverified Subdomain | `DISCOVERED_UNVERIFIED` *(Out of Active Scope)* | `45.81.23.33` (PTR `host0.hiphopc.net.`) | **Medium** (`EVD-003`, `EVD-008`, VT 1 mal/1 susp) |
| `AST-013` | `srgit.in` | Confirmed SRGIT-Owned Sibling Domain Referenced by Production | `DISCOVERED_UNVERIFIED` *(Active Testing Prohibited Without Written Scope Addition)* | `91.232.125.62` (NS `ns1/ns2.studioux.in`) | **High Ownership** via passive NIXI RDAP (`EVD-027b`: Registrant `"SunRise Group of International  Technology"`, reg `2014-02-18`, exp `2027-02-18`); VT `3 mal/2 susp` (`2026-11-26`) |
| `AST-014` | `studioux.in` | External Design / Shared VPS Nameserver Domain Imported by Production | `THIRD_PARTY_EXCLUDED` / `DISCOVERED_UNVERIFIED` | `91.232.125.62` (NS `ns1/ns2.studioux.in`) | **Low-Medium** (`EVD-027c`: Reg `2025-03-26` via Spaceship, Inc., registrant privacy-redacted; imported via CSS `@import`) |
| `AST-015`..`018` | `mail.srgit.com` (`ghs.google.com`), Google Workspace MX, Microsoft 365 Entra Managed Tenant, Titan Email DKIM/SPF, `unpkg.com`, `cdn.jsdelivr.net`, `fonts.googleapis.com` | External SaaS / CDN Providers | `THIRD_PARTY_EXCLUDED` | Third-party cloud platforms | **High** (`EVD-001b`, `EVD-008`, `EVD-018`, `EVD-019`) |
| `AST-019` | Shared cPanel Neighbors on `69.167.168.8` | Co-Hosted Third-Party Infrastructure | `OUT_OF_SCOPE_CONFIRMED` | `69.167.168.8` (`host.creativethemes.co.in.`) | **High** (`EVD-006`) |

---

## 2. Independently Reconciled Application & WordPress Inventory (`§6.1` & `§6.2`)

### 2.1 Public Surface Breakdown (`www.srgit.com`)
- **CMS Core & Release Verification:** `WordPress 7.1.5` (released `2026-11-18`; still the current stable release as of `2026-12-02`, with `WordPress 7.2 RC4` scheduled for `2026-12-08` per `WordPress.org`).
- **Sitemaps & Content:** `sitemap_index.xml` lists `4` Yoast child sitemaps: `page-sitemap.xml` (`28` URLs incl. `/home-page-changes/`, `/home-changes/`, `/home-2-2/`), `post-sitemap.xml` (`17` blog posts), `category-sitemap.xml` (`8` category archives), and `author-sitemap.xml` (`1` author archive: `/author/admin/`).
- **Forms & Search:** Contact Form 7 (`wpcf7-f2548`) across 22 public pages; Site Search `/?s=` active; **0** Elementor Pro upload forms across 45/45 page/post URLs (category/author archives under Mode B check in `EVD-026`).
- **REST & Auth Architecture (Newly Expanded in V2 via `EVD-016` Inspection):**
  - `421` REST routes across `21` namespaces: `oembed/1.0`, `contact-form-7/v1`, `yoast/v1`, `elementor-mcp-composer/v1.0.19`, `elementor-one/v1`, `image-optimizer/v1`, `angie/v1`, `cookiez/v1`, `elementor/v1` (+ `documents`, `feedback`), `elementor-pro/v1`, `ea11y/v1`, `elementor-hello-elementor/v1`, `elementor-ai/v1`, `bsf-core/v1`, `mcp`, `wp/v2`, `wp-site-health/v1`, `wp-block-editor/v1`, `wp-abilities/v1`.
  - **Application Passwords Enabled (`EVD-016`):** `/wp-json/` advertises `"authentication": {"application-passwords": {"endpoints": {"authorization": "https://www.srgit.com/wp-admin/authorize-application.php"}}}` alongside `/wp/v2/users/(?P<user_id>...)/application-passwords`.
  - **Public Client-Side AJAX Nonces Exposed in HTML (`EVD-018`, `inspect_v1_artifacts.py`):** `ElementorProFrontendConfig.nonce` and `PremiumSettings.nonce` emitted inline for anonymous visitors (`wp-admin/admin-ajax.php`).
  - **CookieYes (`cookiez/v1`) & Ally (`ea11y/v1`) & Image Optimizer (`image-optimizer/v1`) & `uael_login_form_script`:** Registered both client scripts and management REST endpoints (requiring auth/access verification in Stage 6).

---

## 3. Trust Boundaries & Observability Classification (`§6.3`)

| Boundary | Description | Classification |
|---|---|---|
| Browser <-> `https://www.srgit.com/` HTML/CSS/JS | Missing front-end HSTS/CSP/XFO/XCTO; loads `cdn.jsdelivr.net`, `fonts.googleapis.com`, bare `unpkg.com`, `@import studioux.in` | **Directly Observed** (`EVD-010`, `EVD-022`, `EVD-024`) |
| Browser <-> `/wp-json/` & `admin-ajax.php` | Unauthenticated REST discovery (`421` routes), Origin CORS reflection, exposed public nonces | **Directly Observed** (`EVD-016`, `EVD-023`) |
| Edge Anti-Bot Layer <-> Origin Apache | Returns `One moment, please...` (`cf-edge-cache: no-cache`) on `/wp-config.php.bak` and rapid anomaly queries | **Directly Observed** (`EVD-019`) |
| WordPress <-> Authentication / Database / cPanel | PHP backend, MySQL (`wp_users`, `wp_options`), cPanel mail relay / Exim, Google Workspace SMTP | **Inferred** (standard LAMP/WordPress on Liquid Web cPanel); internal MFA/DB schema **Unknown** |
| External Sender <-> Receiving Mail Servers (`srgit.com`) | OrderBox authoritative TXT (`2` SPF records + no DMARC/MTA-STS/TLSRPT/BIMI), Google & Titan DKIM present | **Directly Observed** (`EVD-021`, `EVD-027`); recipient enforcement behavior **Inferred** from RFC 7208/7489 |
| `www.srgit.com` <-> `srgit.in` & `studioux.in` | Cross-domain `robots.txt` sitemap, `og:image`, Yoast `sameAs`, CSS `@import`; shared `91.232.125.62` VPS | **Directly Observed** in DOM & RDAP (`EVD-011`, `EVD-017`, `EVD-027b/c`); server runtime of `91.232.125.62` **Unknown** |
