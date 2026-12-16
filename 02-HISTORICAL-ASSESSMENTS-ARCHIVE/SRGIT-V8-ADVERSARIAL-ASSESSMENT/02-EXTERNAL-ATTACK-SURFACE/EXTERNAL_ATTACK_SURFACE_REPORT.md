# External Attack Surface Report (`02-EXTERNAL-ATTACK-SURFACE/EXTERNAL_ATTACK_SURFACE_REPORT.md`)

> **OWASP References:** WSTG-INFO-01/02/04/05/06/08, WSTG-CONF-04/05/07 | **ASVS:** V1.2, V14.4, V14.5  
> **Scope & Status:** Verified via preserved baseline (`EVD-016`, `018`, `026`, `027`) plus complete live `2026-12-03` `R1` execution across VirusTotal/Tavily/GitHub (`EVD-V8-001`/`002`), Chrome DevTools (`EVD-V8-003`), authoritative OrderBox DNS (`EVD-V8-004`), `curl.exe`/UDP CAA (`EVD-V8-005`), and TLS/exposure checks (`EVD-V8-006`). Live Python `readme.txt`/JS sweeps halted politely per RoE after the hosting JS anti-bot gate triggered on sensitive scanner paths.

---

## 1. Mapped External Attack Surface Summary

1. **Web Entrypoints (`https://srgit.com/` -> `https://www.srgit.com/`):**
   - `srgit.com` (`http://` and `https://`) canonicalizes via HTTP `301` to `www.srgit.com` over TLS on shared Apache (`69.167.168.8`), negotiating **`TLSv1.3` (`TLS_AES_256_GCM_SHA384`) / `TLSv1.2`** and rejecting `TLSv1.0`/`TLSv1.1` (`EVD-V8-006`). Let's Encrypt certificate (`CN=webmail.srgit.com`, `Nov 1 2026–Jan 30 2027`) bundles **`9` SANs including cPanel/mail control planes (`cpanel.`, `webmail.`, `webdisk.`, `autoconfig.`, `autodiscover.`, `cpcalendars.`, `cpcontacts.`)**.
   - Crawled sitemap corpus (`EVD-018`) comprises **54 URLs**: `28` pages (incl. legacy/test slugs `home-page-changes`, `home-changes`, `home-2-2`), `17` blog posts, `8` category archives, and `1` author archive (`/author/admin/`).
2. **WordPress Core, Theme & Plugin Footprint (`EVD-018`, `026`, `V8-002/006`):**
   - **WordPress Core:** `7.1.5` (current November 2026 security branch).
   - **Active Theme:** `hello-elementor` `3.4.6`.
   - **`22+` Observed Plugin Slugs / Namespaces (`EVD-016`, `EVD-018`):** `elementor` (`4.2.3`), `elementor-pro` (`4.2.1`), `yoast-seo-premium` (`26.8`), `megamenu` (`3.10.6`) + `megamenu-pro` (`2.4.2`), `premium-addons-for-elementor` (`4.11.117`), `ultimate-elementor` (`1.36.41`), `contact-form-7` (`6.1.7`), `image-optimization` (`1.7.7`), `pojo-accessibility` (`4.1.4`), `angie` (`1.1.19`), `marquee-addons-for-elementor` (`3.9.93`), `cookiez` (`cookiez/v1`, version unknown), **`the-plus-addons-for-elementor-page-builder` (Free) & `theplus_elementor_addon` (Pro)** *(both discovered specifically on `/services/` in `EVD-018` HTML assets using epoch cache-buster `?ver=1796066535`, masking exact build versions)*, plus 7 `1.0.0` custom/niche Elementor add-ons (`elementor-image-accordion`, `elementor-services-list`, `elementor-skin-steps`, `elementor-stacking-cards`, `mivon-hover-list`, `scalinghawk-smooth-scroll` w/ `lenis 1.1.18`, `work-process-elementor`).
3. **Exposed Programmatic / Management Endpoints:**
   - **WP REST API (`/wp-json/`):** `421` routes across `21` namespaces (including `/angie/v1/super-admin/*`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/*`, `/elementor-mcp-composer/v1.0.19/*`, `/elementor-one/v1/*`, `/wp/v2/*`); live `54`-route unauthenticated browser checks (`EVD-V8-003`) confirmed `46` sensitive/admin/AI routes return `401/403/404`.
   - **Legacy / Operational Files (`EVD-026`, `EVD-V8-005/006`):** `/wp-login.php` (`200 OK`), `/wp-admin/` (`302`), `/wp-admin/authorize-application.php` (`302`, proving Application Passwords active), `/xmlrpc.php` (**`403 Forbidden`** at Apache — positive control!), `/wp-cron.php` (`HEAD 200`), `/wp-links-opml.php` (`200 OK`), `/readme.html` (**`200 OK`**, `7,407` B), `/license.txt` (**`200 OK`**, `19,903` B), `/wp-admin/admin-ajax.php` (`400`), `debug.log`/`.git/HEAD`/`wp-config.php{~,.bak}` (`404`), plus readable `readme.txt` files on `megamenu-pro`, `marquee-addons-for-elementor`, `pojo-accessibility`, and `image-optimization`. Missing `/.well-known/security.txt` & `/security.txt` (`404`).
4. **External Supply-Chain & Trust Links:**
   - Homepage loads unpinned CSS from `https://studioux.in/mockupdesign/style.css` (`EVD-018`).
   - All sampled HTML pages include bare `<script src="https://unpkg.com">` (`sri: false`).
   - `robots.txt` references `srgit.in`, which carries **`3` malicious / `2` suspicious** VirusTotal detections (`EVD-V8-001`), alongside `ar.srgit.com` (`1` malicious).
5. **DNS & Email Security Surface (`EVD-027`):**
   - Authoritative NS (`sunrise.earth.orderbox-dns.com`) publishes **two separate `v=spf1` records** (RFC 7208 `PermError`), omits `_dmarc`, omits MTA-STS/TLSRPT/BIMI, omits DNS `CAA`, and runs unsigned DNS (`DNSSEC` absent).

---

## 2. Attack-Surface Prioritization for Risk Chaining

- **Primary Foothold Surface:** Authentication (`/wp-login.php`, Application Passwords, `admin` username disclosure across `5` vectors, absent visible MFA/CAPTCHA), Unauthenticated Plugin Flaws (`Max Mega Menu 3.10.6` `CVE-2026-134992`; dormant `Elementor Pro 4.2.1` `CVE-2026-32475`; `Yoast 26.8` `CVE-2026-120413`), Client-Side Third-Party/CSP Absence (`studioux.in` CSS, `unpkg.com`, zero HTML security headers), and Email Spoofing (`PermError` SPF + missing DMARC).
- **Post-Foothold Force Multiplier:** Exposed REST/MCP/AI management API (`angie 1.1.19` Super Admin PHP `execute`/`read`/`list`, `wp-abilities/v1`, `mcp-adapter`, `elementor-one`, `yoast/v1/redirects` `CVE-2026-10821`).
