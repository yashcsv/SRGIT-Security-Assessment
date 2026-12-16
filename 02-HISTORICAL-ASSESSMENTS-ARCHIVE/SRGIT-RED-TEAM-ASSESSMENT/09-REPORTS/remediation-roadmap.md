# Security Remediation Roadmap (`09-REPORTS/`)

> Prioritized action plan ordered strictly by business risk reduction (`P0`–`P3`), addressing every confirmed weakness (`VULN-001` through `VULN-010`) with complete implementation, verification, and regression guidance (`main_prompt.md` §20).

## 1. Master Prioritized Roadmap Table

| Priority | Target Timeline | Finding(s) | Root Cause | Recommended Fix | Responsible Area | Verification Check |
|---|---|---|---|---|---|---|
| **P0** | 24–48 Hours | `VULN-001` (SPF/DMARC) | Two `v=spf1` records (`PermError`) + absent `_dmarc` TXT | Consolidate single `v=spf1` TXT (`5` lookups) + publish `_dmarc.srgit.com` | IT / DNS Admin (OrderBox DNS) | Multi-resolver DoH `TXT` check + 1 SPF + valid DMARC |
| **P0** | 24–48 Hours | `VULN-002` (Elementor Pro `4.2.1`) | Pro license/auto-update stalled while free Elementor updated | Renew/upload latest `Elementor Pro` (`>= 4.2.2`, latest `4.3.x+`) + block PHP in `/uploads/` | WordPress Admin | Verify JS `?ver=` >= latest & `.php` blocked in `/uploads/` |
| **P1** | Within 7 Days | `VULN-003` (Outdated Plugins) | Deferred plugin maintenance across 6 plugins | Batch upgrade `Max Mega Menu`, `Elementor`, `Premium Addons`, `Yoast SEO Premium`, `UAE`, `CF7` | WordPress Admin | Confirm plugin `readme.txt` & asset `?ver=` match patched versions |
| **P1** | Within 7 Days | `VULN-005` (`srgit.in` / `studioux.in` / `unpkg.com`) | Production references to staging/external assets & flagged `srgit.in` | Fix `robots.txt` to `www.srgit.com`, self-host CSS, delete `unpkg.com` tag, clean `srgit.in` links, check `srgit.in` | Web Dev & Domain Owner | Zero DOM `unpkg.com`/`studioux.in`/`srgit.in` refs; clean `robots.txt` |
| **P1** | Within 7 Days | `VULN-004` (`admin` Enumeration) | Default WP REST `users`, `?author=N`, Yoast author sitemap, `admin` slug | Block unauth `/wp/v2/users`, `/?author=N`, disable author sitemap, migrate `admin` user + MFA | WordPress Admin | `/wp-json/wp/v2/users` returns `401/403`; `/?author=1` doesn't reveal login |
| **P1** | Within 7–14 Days | `VULN-008` (Unprotected CF7 Forms) | Contact Form 7 `wpcf7-f2548` lacks anti-bot integration | Enable Cloudflare Turnstile / reCAPTCHA v3 + server throttling on CF7 | WordPress Admin / Marketing Ops | Turnstile widget visible on all 22 form pages; rejects empty token |
| **P2** | Within 14–30 Days | `VULN-007` (Front-End Security Headers & HSTS) | Apache/`.htaccess` omits browser defense headers | Deploy `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `CSP` | Web Server / DevOps | Check headers across homepage, subpages, and HTTPS redirects |
| **P2** | Within 14–30 Days | `VULN-006` (REST CORS Reflection) | Default `rest_send_cors_headers()` echoes any `Origin` with `ACAC: true` | Restrict `allowed_http_origins` / `rest_pre_serve_request` filter to trusted domain | WordPress Developer | `GET /wp-json/` with `Origin: https://untrusted.example` omits untrusted ACAO |
| **P3** | Within 30 Days | `VULN-009` (Surface Hygiene & Drafts) | Default core files, open REST index, AI plugins, draft pages live | Unpublish `/home-*` drafts, audit `angie`/`mcp` necessity, block `readme.html`/`readme.txt` | WordPress Admin / SEO | Draft URLs `404`/`301`; `readme.html` `403`/`404` |
| **P3** | Within 30–60 Days | `VULN-010` (DNS `CAA` & `DNSSEC`) | Default registrar DNS zone without CAA or DNSSEC signing | Publish `CAA` record (`letsencrypt.org`) and enable DNSSEC if supported by PDR/OrderBox | IT / DNS Admin | `CAA` query returns `issue "letsencrypt.org"` |

---

## 2. Detailed Six-Point Remediation Breakdown (`main_prompt.md` §20)

### Fix `P0-1`: Email Authentication Consolidation (`VULN-001`)
1. **What should change:** Remove the two separate `v=spf1` DNS `TXT` records on `srgit.com` and replace them with a single consolidated SPF record (or Google-only if Titan Email is retired), plus publish `_dmarc.srgit.com`.
2. **Why is the change necessary:** Dual `v=spf1` records trigger RFC 7208 `PermError`, breaking SPF globally, while absent DMARC enables exact-domain spoofing (`@srgit.com`).
3. **Where should the fix be implemented:** Authoritative DNS Zone Manager at PDR / OrderBox (`sunrise.*.orderbox-dns.com`).
4. **Recommended implementation:**
   - First confirm internally whether Titan Email is still actively used to send `@srgit.com` mail.
   - If **both** Google Workspace and Titan Email send mail: `v=spf1 include:_spf.google.com include:spf.titan.email -all` (verified `5` DNS lookups <= `10` cap). If **only** Google Workspace sends mail: `v=spf1 include:_spf.google.com -all` and remove `titan1._domainkey`.
   - Add `_dmarc.srgit.com` `TXT`: Day 1 `v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@srgit.com; adkim=r; aspf=r; pct=100` -> monitor aggregate reports 2 weeks -> tighten to `p=reject; adkim=s; aspf=s`.
5. **How can the change be verified:** Query `1.1.1.1` & `8.8.8.8` for `srgit.com` (`TXT`) confirming **exactly 1** `v=spf1` record, and `_dmarc.srgit.com` (`TXT`) confirming valid `v=DMARC1`.
6. **Could the fix introduce regressions:** Publishing `p=reject` immediately without auditing CRM/website PHP `mail()`/Contact Form 7 relays could reject legitimate inquiry notifications if WordPress sends via unauthenticated localhost instead of Google Workspace SMTP. **Mitigation:** Start at `p=none` or `p=quarantine`, inspect `rua` reports, and ensure WP SMTP sends via authenticated Google Workspace.

### Fix `P0-2`: Elementor Pro Upgrade & Uploads Hardening (`VULN-002`)
1. **What should change:** Upgrade `Elementor Pro` from `4.2.1` to latest `4.3.x+` (`>= 4.2.2`) and harden `/wp-content/uploads/` against script execution.
2. **Why is the change necessary:** Eliminates `CVE-2026-32475` (critical actively exploited file-upload flaw) before any page editor creates an Elementor Form with File Upload.
3. **Where should the fix be implemented:** WordPress Admin (`Dashboard -> Plugins -> Elementor -> License`) and `/wp-content/uploads/.htaccess` on Liquid Web Apache.
4. **Recommended implementation:** Reconnect active Elementor Pro license (or upload official Pro zip from `my.elementor.com`) and add PHP execution block inside `wp-content/uploads/.htaccess`.
5. **How can the change be verified:** Confirm `elementor-pro` asset `?ver=` matches latest version (`>= 4.2.2`) and verify direct GET to a harmless test `.txt` works while `.php` handling in `/uploads/` is denied.
6. **Could the fix introduce regressions:** Major jump from Elementor Pro `4.2.1` to latest `4.3.x+` alongside `Elementor 4.2.3` -> `4.3.6+` may adjust CSS/widget DOM markup on complex Elementor layouts. **Mitigation:** Take a full cPanel/Updraft snapshot and test layout/menus/Contact Form 7 in staging first.

### Fix `P1-1`: WordPress Plugin Patch Batch (`VULN-003`)
1. **What should change:** Update `Max Mega Menu` (`>= 3.10.11`), `Elementor` (`>= 4.3.6`), `Premium Addons` (`>= 4.11.120`), `Yoast SEO Premium` (`>= 28.9`), `Ultimate Addons` (`>= 1.45.2.1`), `Contact Form 7` (`>= 6.2.5`), and verify `Max Mega Menu Pro` (`2.4.2`) / custom widgets compatibility.
2. **Why is the change necessary:** Closes unauthenticated Stored/Reflected XSS (`CVE-2026-134992`, `CVE-2026-109884`), missing authorization (`CVE-2026-131766`), metadata IDOR (`CVE-2026-120413`), and post-auth `.htaccess` RCE (`CVE-2026-10821`).
3. **Where should the fix be implemented:** WordPress Dashboard -> Updates (after full backup) + Yoast SEO Premium Redirects settings (set redirect method to PHP rather than `.htaccess`).
4. **Recommended implementation:** Upgrade plugins in lockstep (Elementor Core + Pro + Addons together), then clear page/minification caches.
5. **How can the change be verified:** Inspect plugin `readme.txt` headers and public `?ver=` query parameters matching patched releases.
6. **Could the fix introduce regressions:** Updating Elementor, Max Mega Menu, and Addons simultaneously can alter CSS spacing or JS menu toggles if custom theme overrides exist. **Mitigation:** Backup + visual QA on desktop/mobile menus and all forms.

### Fix `P1-2`: Client-Side Dependencies & `srgit.in` Cleanup (`VULN-005`)
1. **What should change:** Update `robots.txt` sitemap URLs to `https://www.srgit.com/sitemap_index.xml`; replace `srgit.in` references in `og:image`, Yoast `sameAs`, author profile, and posts; remove `<script src="https://unpkg.com"></script>`; copy verified CSS from `studioux.in/mockupdesign/style.css` locally into the child theme; add `rel="noopener noreferrer"` on external `target="_blank"` anchors; investigate `srgit.in` separately.
2. **Why is the change necessary:** Removes dependency on external `studioux.in` hosting and a VirusTotal-flagged (`3 malicious / 2 suspicious`) domain (`srgit.in`), plus fixes broken `unpkg.com` script loading.
3. **Where should the fix be implemented:** Web root `/robots.txt`, Elementor Global/Header-Footer widgets, Yoast SEO -> Site Representation / Social Profiles, WordPress user `admin` profile website field, and media uploads.
4. **Recommended implementation:** Replace `https://srgit.in/...` image/link references with local `https://www.srgit.com/wp-content/uploads/...` media; inspect whether `@import studioux.in` CSS rules are actually needed and host locally inside theme CSS.
5. **How can the change be verified:** `curl` check `robots.txt` and grep HTML of all 45 sitemap pages ensuring zero matches for `unpkg.com`, `studioux.in`, or `srgit.in`.
6. **Could the fix introduce regressions:** Removing `@import https://studioux.in/mockupdesign/style.css` without copying its active CSS rules locally could change typography/button styles on `/` and alternate homepages. **Mitigation:** Save a copy of the CSS stylesheet, audit its rules, and embed needed styles locally before deleting the `@import`.

### Fix `P1-3`: User Enumeration & Admin Account Hardening (`VULN-004`)
1. **What should change:** Replace `admin` login username with a non-obvious username (e.g., create new Administrator, reassign posts, delete `admin`), enforce 2FA/MFA for all backend accounts, block unauthenticated `/wp-json/wp/v2/users`, block `/?author=N`, and disable Yoast `author-sitemap.xml`.
2. **Why is the change necessary:** Prevents trivial credential-targeting and spear-phishing against a publicly known `admin` login account.
3. **Where should the fix be implemented:** WordPress `wp-admin` Users + Yoast SEO Settings -> Content Types -> Author Archives (disable) + theme/MU-plugin PHP filters + login rate-limit / 2FA plugin.
4. **Recommended implementation:** Use `rest_authentication_errors` / `rest_endpoints` filter to deny unauthenticated `wp/v2/users`, redirect `is_author()` / `/?author=`, and activate Authenticator TOTP MFA.
5. **How can the change be verified:** Unauthenticated `GET /wp-json/wp/v2/users` returns `401`/`403`, `GET /?author=1` returns `404`/`301` without username disclosure, and `/author-sitemap.xml` returns `404`.
6. **Could the fix introduce regressions:** Completely blocking all REST API endpoints breaks Gutenberg, Elementor editor, and Contact Form 7 AJAX submissions! **Mitigation:** Block **only** `/wp/v2/users` for unauthenticated requests (`!is_user_logged_in()`), leaving `/contact-form-7/v1/` and authenticated REST intact.

### Fix `P1-4`: Contact Form 7 Anti-Bot Protection (`VULN-008`)
1. **What should change:** Integrate Cloudflare Turnstile (or Google reCAPTCHA v3) across Contact Form 7 (`wpcf7-f2548`) and confirm backend submission throttling.
2. **Why is the change necessary:** Eliminates unchallenged automated form flooding across all 22 inquiry pages.
3. **Where should the fix be implemented:** WordPress Admin -> Contact -> Integration + Form ID `2548` template + Apache/WAF rate limit on `/wp-json/contact-form-7/`.
4. **Recommended implementation:** Register Turnstile site/secret keys via plugin or official CF7 Turnstile module and place `[turnstile]` tag inside form `2548`.
5. **How can the change be verified:** Inspect rendered HTML on `/` and `/contact-us/` for visible Turnstile widget, and test submitting an inquiry manually in browser.
6. **Could the fix introduce regressions:** Misconfigured API keys or strict CSP can block legitimate customer quote submissions. **Mitigation:** Whitelist `challenges.cloudflare.com` in CSP and verify a real end-to-end test submission after deployment.

### Fix `P2-1` & `P2-2`: HTTP Security Headers & REST CORS Policy (`VULN-007`, `VULN-006`)
1. **What should change:** Emit `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and staged `Content-Security-Policy` (`Report-Only` first) in Apache `.htaccess`; restrict `allowed_http_origins` / `rest_send_cors_headers` in an MU-plugin.
2. **Why is the change necessary:** Restores browser defense-in-depth, enforces HTTPS pinning, stops cross-origin framing on public pages, and eliminates wildcard-like credentialed CORS reflection.
3. **Where should the fix be implemented:** Root `.htaccess` (`mod_headers`) and `/wp-content/mu-plugins/srgit-security-hardening.php`.
4. **Recommended implementation:** Start HSTS at `max-age=300` before increasing to `31536000; includeSubDomains`; deploy CSP in `Content-Security-Policy-Report-Only` first to inventory Elementor/Google Fonts/Turnstile sources cleanly before enforcing.
5. **How can the change be verified:** Inspect response headers via `curl -I` and test REST GET with `Origin: https://untrusted.example` confirming `Access-Control-Allow-Origin` is absent.
6. **Could the fix introduce regressions:** An overly strict immediate CSP (`default-src 'self'` without `'unsafe-inline'` or Elementor/Swiper/Font rules) will break Elementor animations, inline JSON/styles, or Turnstile. Also `includeSubDomains` + `preload` on HSTS could break unencrypted `ar.`/`su.`/`cpanel.` subdomains if any lack valid HTTPS. **Mitigation:** Do NOT add `includeSubDomains` or `preload` until all subdomains are audited; deploy CSP in `Report-Only` first!

### Fix `P3-1` & `P3-2`: Hygiene, Draft Cleanup & DNS CAA/DNSSEC (`VULN-009`, `VULN-010`)
1. **What should change:** Set `/home-page-changes/`, `/home-changes/`, `/home-2-2/` to `Draft`/`Private`; deactivate/uninstall unneeded AI/MCP plugins (`angie`, `elementor-mcp-composer`, `mcp-adapter`); block direct access to `readme.html`, `license.txt`, and `readme.txt` via `.htaccess`; publish `CAA` record (`0 issue "letsencrypt.org"`).
2. **Why is the change necessary:** Minimizes reconnaissance noise and tightens TLS certificate governance.
3. **Where should the fix be implemented:** WordPress Pages/Plugins, `.htaccess`, and OrderBox DNS Zone.
4. **Could the fix introduce regressions:** Deleting `/home-*` pages that receive backlinks could return `404` -> replace with Draft + clean `301` redirect to `/`; deactivating `angie`/`mcp` only affects AI assistant workflows in wp-admin if staff actively use them -> confirm with web team first.
