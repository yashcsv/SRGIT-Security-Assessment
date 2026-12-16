# SRGIT V11 — External Attack Surface Report (`V11_EXTERNAL_ATTACK_SURFACE_REPORT.md`)

> **Mandate (`SRGIT V11 §3 Phase 1`):** Consolidates all externally observable domain, DNS, certificate, hosting, web-application, CMS, plugin, API, and third-party surfaces with verified status classifications (`CONFIRMED`, `CORROBORATED`, `UNVERIFIED`).

---

## 1. Domain, DNS & Certificate Infrastructure (`AST-001` – `AST-003` + Related)

| Asset | Observed Infrastructure & Configuration (`EVD-001..009`, `EVD-027`, `EVD-V8-001..006`) | Classification |
|---|---|---|
| `srgit.com` (`AST-002`/`003`) | Registered `2007-12-19` (`EVD-002`); OrderBox NS (`sunrise.{mars,earth,venus,mercury}.orderbox-dns.com`, SOA `payment.srgit.com`, serial `2026011403`); IP `69.167.168.8` (`Liquid Web` shared Apache `host.creativethemes.co.in.`); `http/https` -> `301` -> `https://www.srgit.com/` | **`CONFIRMED`** |
| Email Auth (`srgit.com`) | **2 conflicting `v=spf1` records** (`include:spf.titan.email ~all` + `include:_spf.google.com -all` = `PermError`), absent `_dmarc`, absent `_mta-sts`/`_smtp._tls`, MX `aspmx*.l.google.com`, plus M365 TXT (`MS=B8A0B9F60C510CC730CD9CD921767C01999E6692`) & active M365 `Managed` Entra ID (`contact@srgit.com`, `EVD-019`) | **`CONFIRMED`** |
| DNSSEC & CAA (`srgit.com`) | UDP Type `257` `CAA` `ancount=0` on OrderBox NS & `8.8.8.8` (`EVD-V8-005`); `DNSSEC` unsigned (`NSEC3` `.com` negative DS, `EVD-V8-004`) | **`CONFIRMED`** |
| TLS & `9`-SAN Certificate | `TLSv1.3` (`TLS_AES_256_GCM_SHA384`), `TLSv1.2` (`ECDHE-RSA-AES256-GCM-SHA384`), `TLSv1.0`/`TLSv1.1` rejected; Let's Encrypt cert (`CN=webmail.srgit.com`, `Nov 1 2026–Jan 30 2027`, SHA-256 `7dc7d8b9...`) binds `autoconfig`, `autodiscover`, `cpanel`, `cpcalendars`, `cpcontacts`, `webdisk`, `webmail`, `srgit.com`, `www.srgit.com` (`EVD-V8-006`) | **`CONFIRMED`** |
| `srgit.in` *(Out of Active Scope)* | NIXI RDAP `SunRise Group of International Technology` (`2014-02-18`); NS `ns1/ns2.studioux.in`; IP `91.232.125.62` (`0/92`); **VT `3 mal / 2 susp` (`2026-11-26`)**; actively referenced in `www.srgit.com` `robots.txt` & `wp/v2/users` | **`CONFIRMED`** *(Passive)* |
| `ar.srgit.com`, `su.srgit.com` | Historical CT (`EVD-003` `132` entries); `ar.srgit.com` (`45.81.23.22`) **VT `1 mal` (`2026-05-07`)**; `su.srgit.com` (`45.81.23.33`) `0/92` (`45.81.23.22` & `.33` IPs both `1 mal / 1 susp`, Alsycon BV NL) | **`CONFIRMED`** *(Passive)* |
| `studioux.in`, `unpkg.com`, `jsdelivr` | `studioux.in` (`0/92`, registered `2025-03-26`, `EVD-027c`) serves `@import url("https://studioux.in/mockupdesign/style.css")` (`200` LiteSpeed, VT URL `Unknown`); bare `<script src="https://unpkg.com">` triggers Chrome CORB error (`EVD-V8-003`) | **`CONFIRMED`** |

---

## 2. WordPress Web, File, & API Attack Surface (`www.srgit.com`)

- **Indexed Sitemap Footprint (`EVD-014`, `018`, `022`, `024`):** `54` URLs (`28` pages incl. leftover test pages `/home-page-changes/`, `/home-changes/`, `/home-2-2/`, `17` posts, `8` categories, `1` author archive `/author/admin/`).
- **CMS, Theme & Plugin Inventory (`22+` Active Plugins, `EVD-016`, `018`, `023`, `026`, `EVD-V8-003..006`):**
  - Core `WordPress 7.1.5` | Theme `hello-elementor 3.4.6`
  - Dated/Vulnerable Plugins: `elementor-pro 4.2.1`, `megamenu 3.10.6`, `megamenu-pro 2.4.2`, `yoast-seo-premium 26.8`, `elementor 4.2.3`, `premium-addons-for-elementor 4.11.117`, `image-optimization 1.7.7`, `ultimate-elementor 1.36.41`, `contact-form-7 6.1.7`
  - Agentic / Management / Hygiene / Unknown Builds: `angie 1.1.19` (+ `elementor-mcp-composer/v1.0.19`), `pojo-accessibility 4.1.4`, `marquee-addons-for-elementor 3.9.93`, `cookiez` (`cookie-law-info/readme.txt 404`), **`the-plus-addons-for-elementor-page-builder` (Free) & `theplus_elementor_addon` (Pro)** (`?ver=1796066535` on `/services/`, exact version **`UNVERIFIED`**), plus `7` custom `1.0.0` Elementor add-ons (`elementor-image-accordion`, `elementor-services-list`, `elementor-skin-steps`, `elementor-stacking-cards`, `mivon-hover-list`, `scalinghawk-smooth-scroll` w/ `lenis 1.1.18`, `work-process-elementor`).
- **Exposed Files & Headers:** `/xmlrpc.php` (`403` blocked), `/wp-admin/authorize-application.php` (`302` active), `/readme.html` (`200`, `7,407` B), `/license.txt` (`200`, `19,903` B), `9` plugin `readme.txt` (`200`), `/wp-cron.php` (`HEAD 200`), `/wp-links-opml.php` (`200`), `/.well-known/security.txt` (`404`), `/wp-json/` (`421` routes across `21` prefixes, `356,949` B, permissive CORS reflection), and `0` public HTML security headers.
