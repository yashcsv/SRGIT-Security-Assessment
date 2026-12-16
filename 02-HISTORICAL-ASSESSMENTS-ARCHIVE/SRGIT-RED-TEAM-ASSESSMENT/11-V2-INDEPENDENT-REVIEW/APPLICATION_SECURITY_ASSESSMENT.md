# Application, Deployment & Monitoring Security Assessment (`APPLICATION_SECURITY_ASSESSMENT.md`)

> **Stage 7 (`main_prompt2.md` §§8.4–8.8):** Comprehensive review covering File & Media workflows, Admin Governance, Deployment & Dependency Lifecycle, Error Handling, HTTP Methods, and Security Monitoring Telemetry.

---

## 1. File & Media Workflows (`§8.4`)
- **Uploaded File Inventory (`EVD-026`, `EVD-028`):** `/wp-json/wp/v2/media?per_page=20` returns `20` public web images (`.webp`/`.jpg`) authored by `id: 1`, with **`has_camera_meta: false`** (no GPS/EXIF camera metadata leak in checked items). `/wp-json/wp/v2/media?media_type=application&per_page=50` returned **`[]`** (zero leaked PDFs, Word docs, spreadsheets, or ZIP archives).
- **Upload Endpoint Surface (`EVD-022`, `024`, `026`):** Zero public upload forms exist across **54 / 54** audited pages, posts, and category/author archives; `/wp-content/uploads/elementor/forms/` returns `404`; directory indexing on `/wp-content/plugins/` and `/themes/` is disabled (`0B`); `/wp-content/uploads/` returns `404`.
- **Remaining Hardening Gap:** Apache PHP-execution blocking inside `/wp-content/uploads/.htaccess` cannot be verified externally (`Mode B`), making `.htaccess` script-deny rules mandatory alongside `Elementor Pro >= 4.2.2` (`VULN-002`).

## 2. Administrative Security & AI/MCP Governance (`§8.5`)
- **AI / MCP Extension Footprint:** Site runs `angie 1.1.19` (`angie/v1`), `elementor-mcp-composer v1.0.19`, `mcp`, `wp-abilities/v1`, `elementor-ai/v1`, and `elementor-one/v1`. Tested privileged endpoints enforce `401`/`403` externally (`EVD-023`), **but** leaving `angie` active injects `window.angiePlugin` JS configuration on every page—even `404` responses (`EVD-024`, `EVD-026`)—and ties into `Application Passwords` (`EVD-016`) when MCP clients are authorized.
- **Unknowns Requiring Internal Review:** Whether `DISALLOW_FILE_EDIT` is defined in `wp-config.php`, whether unused AI/MCP integrations have residual tokens stored in `wp_options`, and exact administrator MFA/session lifetime settings.

## 3. Dependency & Deployment Security (`§8.6`)
- **Patch Synchronization Drift:** Core (`WordPress 7.1.5`) and free plugins (`Marquee Addons 3.9.93`, `Ally 4.1.4`, `Hello Elementor 3.4.6`) updated through Oct–Nov 2026, while **eight plugins lagged behind**: `Elementor Pro 4.2.1` (`Aug 2026`), `Elementor 4.2.3` (`Aug 2026`), `Max Mega Menu 3.10.5/3.10.6` (`Aug 2026`), `Max Mega Menu Pro 2.4.2` (**`Apr 2025`**, `Tested up to 6.2`), `Yoast SEO Premium 26.8` (`Jan 2026`), `Contact Form 7 6.1.7` (`Aug 2026`), `Premium Addons 4.11.117` (`Nov 2026`), `Ultimate Addons 1.36.41`, and **`Image Optimizer 1.7.7`** (`Oct 2026`, `CVE-2026-109889` <= `1.7.7`).
- **Staging-to-Production Leakage (`EVD-011`, `018`, `022`, `027b`):** Production retains `robots.txt` pointing to `https://srgit.in/...` (SRGIT-owned domain carrying `3` malicious/`2` suspicious VT detections), `@import studioux.in` CSS, bare `<script src="https://unpkg.com">`, and 3 published draft homepages (`/home-changes/`, `/home-2-2/`, `/home-page-changes/`).

## 4. Error Handling, Operational Endpoints & HTTP Methods (`§8.7`)
- **Error Templates (`EVD-024`, `026`):** WordPress `404` HTML pages cleanly suppress PHP stack traces/file paths (`Positive Control`), though they still embed `<script>Object.defineProperty(window,"angiePlugin",...)</script>` and Yoast `v26.8` version comments.
- **Operational Files & HTTP Methods (`EVD-026`):**
  - `GET /wp-links-opml.php`: `200 OK` (`<!-- generator="WordPress/7.1.5" -->`).
  - `HEAD /wp-cron.php`: `200 OK` (publicly triggerable WP-Cron entrypoint; minor DoS/resource vector unless `DISABLE_WP_CRON` is set in `wp-config.php`).
  - `GET /.well-known/security.txt`: `404 Not Found` (no RFC 9116 vulnerability disclosure policy published).
  - `TRACE /`: **`405 Method Not Allowed`** (`Positive Control` blocking Cross-Site Tracing).
  - `OPTIONS /`: `200 OK` returning full `253KB` homepage body rather than minimal `Allow` header.

## 5. Security Monitoring Telemetry (`§8.8`)
- **Observed External Layer:** Hosting edge / anti-bot WAF triggers a JavaScript verification challenge (`"One moment, please..."`, `cf-edge-cache: no-cache`) on suspicious probes (`/wp-config.php.bak`) and high-burst `/wp-json/` traffic (`EVD-019`). Under paced (`>= 1.8s`) traffic mimicking Chrome, `100`+ sequential requests across `EVD-022`–`026` passed with `0` blocks.
- **Internal Gap (`Unknown`):** Admin login failure alerting, SIEM forwarding, file-integrity monitoring (`.htaccess`/`wp-content`), and plugin audit logs are completely invisible externally and require internal operations review (`Mode C / Admin Audit`).
