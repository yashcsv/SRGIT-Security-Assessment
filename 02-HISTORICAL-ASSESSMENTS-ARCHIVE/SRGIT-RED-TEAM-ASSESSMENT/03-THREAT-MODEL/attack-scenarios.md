# Realistic External Attack Scenarios — SRGIT (`https://srgit.com/`)

> Scenarios follow the mandatory schema in `main_prompt.md` §12 (`ATTACK-001`..`ATTACK-011`). All scenarios are derived strictly from observed assets, technologies, and advisories.

---

**Attack ID:** `ATTACK-001`
**Threat actor:** Phishing / Business Email Compromise (BEC) Threat Actor
**Attacker objective:** Send fraudulent emails impersonating `@srgit.com` (e.g., `contact@srgit.com`, `payment@srgit.com`, or CEO persona) to SRGIT clients, prospects, or partners.
**Initial access:** Unauthenticated internet user.
**Target asset:** `srgit.com` (`AST-003`)
**Entry point:** DNS Email Authentication (`TXT` SPF records and absent `_dmarc.srgit.com`)
**Weakness:** Duplicate `v=spf1` records (`include:spf.titan.email ~all` and `include:_spf.google.com -all`) causing RFC 7208 `PermError`, combined with complete absence of a `_dmarc.srgit.com` DMARC policy.
**Required conditions:** Target recipient mail server enforces standard RFC 7208 / RFC 7489 evaluation.
**Security control expected:** Single consolidated SPF record + enforced DMARC `p=reject` (`pct=100`) + aligned DKIM signing.
**Validation objective:** Confirm via multi-resolver public DNS inspection that two SPF TXT records exist and no DMARC TXT record exists, and evaluate composite spoofability under RFC 7208/7489 without sending spoofed mail.
**Potential impact:** Client invoice fraud, credential phishing, loss of partner trust, and brand/domain blacklisting.
**Evidence:** `EVD-001b`, `EVD-008`
**Confidence:** High
**Status:** Validated

---

**Attack ID:** `ATTACK-002`
**Threat actor:** Opportunistic Cybercriminal / Automated WordPress Exploit Bot
**Attacker objective:** Achieve unauthenticated Remote Code Execution (RCE) on `www.srgit.com` via `CVE-2026-32475` in Elementor Pro `4.2.1`.
**Initial access:** Unauthenticated internet user.
**Target asset:** `https://www.srgit.com/` (`AST-002`)
**Entry point:** Any published page hosting an Elementor Pro Form widget with a File Upload field (`wp-content/uploads/elementor/forms/`).
**Weakness:** Elementor Pro `4.2.1` (`<= 4.2.1`) contains an actively exploited unauthenticated arbitrary file upload flaw (`CVE-2026-32475`, patched in `4.2.2`).
**Required conditions:** Site must run Elementor Pro `<= 4.2.1` (CONFIRMED) AND publish at least one Elementor Pro Form widget containing a non-required File Upload field (TO TEST).
**Security control expected:** Elementor Pro updated to `>= 4.2.2` (latest `4.3.x+`), plus `.htaccess` rule blocking PHP execution in `/wp-content/uploads/`.
**Validation objective:** Audit all 28 sitemap pages and 17 posts (read-only) to determine whether any Elementor Pro Form with an upload field is published externally, and check whether `/wp-content/uploads/elementor/forms/` is reachable/clean.
**Potential impact:** Full web server compromise if preconditions are met; latent high-risk exposure if an editor later adds an upload form before updating.
**Evidence:** `EVD-018` (`frontend.min.js?ver=4.2.1`), sitemap sweep (pending in execution phase).
**Confidence:** High (on vulnerable version `4.2.1`); Medium/Unknown on form precondition prior to full sitemap audit.
**Status:** Planned

---

**Attack ID:** `ATTACK-003`
**Threat actor:** Opportunistic Attacker / Targeted Social Engineer
**Attacker objective:** Execute arbitrary JavaScript in an authenticated SRGIT administrator's browser via Reflected XSS (`CVE-2026-109884` / `CVE-2026-109883`) in Elementor `4.2.3` (`<= 4.3.5`) or WordPress search (`?s=`), hijacking the admin session or creating a rogue administrator.
**Initial access:** Unauthenticated internet user.
**Target asset:** `https://www.srgit.com/` (`AST-002`)
**Entry point:** URL query parameters / WordPress site search (`?s=`) / Elementor widget parameters.
**Weakness:** Elementor `4.2.3` falls inside vulnerable range `<= 4.3.5` for `CVE-2026-109884` & `CVE-2026-109883`; public pages also lack Content Security Policy (`CSP`).
**Required conditions:** Reachable vulnerable parameter/reflection context and an admin clicking a crafted link while logged in.
**Security control expected:** Elementor updated to `>= 4.3.6`, strict output escaping, enforced CSP (`script-src` without `unsafe-inline`).
**Validation objective:** Perform harmless non-executing canary reflection checks on `?s=` and inspected routes, and confirm Elementor version `4.2.3` exposure against vendor advisories.
**Potential impact:** Administrative account takeover via session riding / DOM script execution inside `www.srgit.com` origin (note: `HttpOnly` blocks direct `document.cookie` theft for core auth cookies, but DOM-level XHR to `wp-admin`/`wp-json` with ambient session cookies remains possible).
**Evidence:** `EVD-018` (`Elementor 4.2.3`), `EVD-010`.
**Confidence:** High (on version lag); Medium (on specific unauthenticated route reachability).
**Status:** Planned

---

**Attack ID:** `ATTACK-004`
**Threat actor:** Opportunistic Attacker / Credential-Abuse Actor
**Attacker objective:** Enumerate valid WordPress accounts and compromise the administrative portal (`/wp-login.php`).
**Initial access:** Unauthenticated internet user.
**Target asset:** `https://www.srgit.com/` (`AST-002`)
**Entry point:** `/wp-json/wp/v2/users`, `/?author=1`, `/author-sitemap.xml`, `/wp-login.php`.
**Weakness:** Unauthenticated user enumeration reveals username `admin` across three separate mechanisms; default `/wp-login.php` is publicly reachable; `readme.html`/`license.txt` expose core status.
**Required conditions:** Weak/reused password on `admin` or absence of login rate limiting / MFA.
**Security control expected:** Disabled REST user listing for unauthenticated users, disabled `?author=N` redirects, removal of `author-sitemap.xml`, MFA + login throttling on `wp-login.php`, restricted `/wp-admin/` access.
**Validation objective:** Confirm user enumeration via `/wp-json/wp/v2/users`, `/?author=1`, and `/author-sitemap.xml`; inspect `/wp-login.php` for MFA/CAPTCHA/lockout indicators without performing brute-force login attempts.
**Potential impact:** Full CMS administrative takeover if weak credentials or absent MFA exist.
**Evidence:** `EVD-014-author-sitemap.xml`, `EVD-019`.
**Confidence:** High
**Status:** Validated (Enumeration) / Planned (Login hardening check)

---

**Attack ID:** `ATTACK-005`
**Threat actor:** Supply-Chain / Client-Side Attacker
**Attacker objective:** Inject malicious CSS/JavaScript or serve malware/phishing content to visitors of `https://www.srgit.com/` by abusing external domain dependencies (`studioux.in`, `unpkg.com`, `srgit.in`).
**Initial access:** Compromise or takeover of an external referenced asset/domain, or MITM on unpinned CDN resources.
**Target asset:** `https://www.srgit.com/` (`AST-002`)
**Entry point:** `<script src="https://unpkg.com"></script>`, `@import url("https://studioux.in/mockupdesign/style.css");`, and `srgit.in` references in `robots.txt`/`og:image`/`sameAs`.
**Weakness:** Public HTML executes/imports unpinned third-party resources without Subresource Integrity (`integrity`) and without `Content-Security-Policy` (`script-src`/`style-src`). Furthermore, `srgit.in` currently shows `3 malicious / 2 suspicious` detections in VirusTotal (`2026-11-26`).
**Required conditions:** Visitor browser loads `www.srgit.com` pages.
**Security control expected:** Self-hosted static assets, removal of broken bare `unpkg.com` tag, SRI hashes on any external CDN assets, enforced CSP, cleanup of stale `srgit.in` references.
**Validation objective:** Inspect exact asset URLs, check `https://unpkg.com` and `https://studioux.in/mockupdesign/style.css` resolution/headers passively or via single benign fetch of `www.srgit.com` assets (do NOT actively test `studioux.in` or `srgit.in` servers), verify missing SRI/CSP on all pages.
**Potential impact:** Client-side UI manipulation/defacement (CSS injection), drive-by malware delivery or browser script compromise, and SEO/reputation damage from referencing a VirusTotal-flagged domain (`srgit.in`).
**Evidence:** `EVD-010`, `EVD-011`, `EVD-015-contact-us.html`, `EVD-018`, VirusTotal `srgit.in` report.
**Confidence:** High
**Status:** Validated

---

**Attack ID:** `ATTACK-006`
**Threat actor:** Automated Scanner / Abuse Actor
**Attacker objective:** Abuse unprotected Contact Form 7 (`wpcf7-f2548`) endpoints for mass lead-inbox flooding, outbound mail-relay exhaustion, or stored payload delivery into admin email/CRM views.
**Initial access:** Unauthenticated internet user.
**Target asset:** `https://www.srgit.com/` (`AST-002`)
**Entry point:** `POST /wp-json/contact-form-7/v1/contact-forms/2548/feedback`
**Weakness:** Contact Form 7 (`6.1.7`) on `/`, `/about-us/`, `/services/`, `/portfolio/`, `/contact-us/` has no visible CAPTCHA, Turnstile, or honeypot protection in DOM; additionally CF7 `< 6.2.5` is subject to `CVE-2026-120406` (special mail-tag non-public post metadata disclosure if special tags are returned to submitter).
**Required conditions:** Endpoint accepts automated submissions without bot verification or per-IP throttling.
**Security control expected:** Cloudflare Turnstile / reCAPTCHA v3 on CF7, strict server-side rate limiting, upgrade CF7 to `>= 6.2.5`.
**Validation objective:** Inspect CF7 REST schema/refill/form DOM safely (read-only GET only — DO NOT flood or submit bogus inquiries to production!).
**Potential impact:** Business disruption via spam/inbox flooding, mail server reputation loss, or limited metadata leak if `CVE-2026-120406` conditions exist.
**Evidence:** `EVD-018`, `EVD-019`.
**Confidence:** High (missing DOM CAPTCHA); Medium (server-side rate limit / mail-tag config unverified without mutating production).
**Status:** Planned

---

**Attack ID:** `ATTACK-007`
**Threat actor:** Reconnaissance / Unauthorized Data-Access Actor
**Attacker objective:** Enumerate unpublished/draft posts, pages, or AI/MCP configuration metadata through exposed REST endpoints (`wp-json`, `yoast/v1/get_head`, `angie/v1`, `elementor-mcp-composer/v1.0.19`, `premium-addons-for-elementor <= 4.11.119`).
**Initial access:** Unauthenticated internet user.
**Target asset:** `https://www.srgit.com/` (`AST-002`)
**Entry point:** `/wp-json/` routes and plugin REST/AJAX endpoints.
**Weakness:** Unauthenticated `/wp-json/` route index reveals 421 routes including `/angie/v1/super-admin/execute`, `/elementor-mcp-composer/v1.0.19/mcp-credentials`, `/wp-abilities/v1/*`; Yoast SEO `26.8` (`< 28.9`) has `CVE-2026-120413`; Premium Addons `4.11.117` (`<= 4.11.119`) has `CVE-2026-131766`.
**Required conditions:** Any sensitive REST route fails to enforce `permission_callback` or leaks private post metadata (`yoast/v1/get_head`).
**Security control expected:** Strict `permission_callback` enforcement on all plugin/AI/MCP routes, upgrade Yoast (`>= 28.9`) & Premium Addons (`>= 4.11.120`), disable unneeded AI/MCP plugins in production.
**Validation objective:** Perform single, paced, read-only GET requests (respecting anti-bot WAF boundaries) on selected REST endpoints (`/yoast/v1/get_head`, `/angie/v1/token`, `/elementor-mcp-composer/v1.0.19/mcp-credentials`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/abilities`) with clean browser-like headers to confirm whether they return `401`/`403` or leak data.
**Potential impact:** Exposure of private draft metadata, AI/MCP configuration/tokens, or unauthorized plugin state modifications.
**Evidence:** `EVD-016`, `EVD-018`.
**Confidence:** Medium
**Status:** Planned

---

**Attack ID:** `ATTACK-008`
**Threat actor:** Client-Side / UI-Redressing Attacker
**Attacker objective:** Frame public pages or exploit missing browser security headers (`HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `CSP`, `Referrer-Policy`) and `target="_blank"` link configuration.
**Initial access:** Unauthenticated internet user.
**Target asset:** `https://srgit.com/` & `https://www.srgit.com/` (`AST-001`, `AST-002`)
**Entry point:** Public HTML responses & `http://` initial redirect chain.
**Weakness:** Public HTML responses omit all modern HTTP security headers; `http://srgit.com/` does not emit `Strict-Transport-Security`.
**Required conditions:** Victim visits attacker-controlled page framing `www.srgit.com` or traverses untrusted network for `http://` initial request.
**Security control expected:** `Strict-Transport-Security`, `X-Frame-Options: SAMEORIGIN`, `Content-Security-Policy` with `frame-ancestors 'self'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`.
**Validation objective:** Verify header absence consistently across homepage, Contact Us, About, Services, Portfolio, Blog, and verify framing behavior in a safe local HTML harness.
**Potential impact:** SSL-stripping downgrade on initial cleartext visit, clickjacking of interactive UI widgets/forms, reduced defense-in-depth against XSS and MIME sniffing.
**Evidence:** `EVD-005`, `EVD-010`, `EVD-015`.
**Confidence:** High
**Status:** Validated (Headers) / Planned (Local framing test)

---

**Attack ID:** `ATTACK-009`
**Threat actor:** Browser / Cross-Origin Attacker
**Attacker objective:** Read sensitive API responses cross-origin if WordPress REST API (`Vary: Origin`) reflects untrusted origins with credentials.
**Initial access:** Unauthenticated internet user.
**Target asset:** `https://www.srgit.com/wp-json/` (`AST-002`)
**Entry point:** REST API CORS headers (`Access-Control-Allow-Origin` / `Access-Control-Allow-Credentials`).
**Weakness:** Default WordPress `rest_send_cors_headers()` echoes `Origin` with `Access-Control-Allow-Credentials: true` unless restricted via `http_origin`/`allowed_http_origins` filters (flagged in `security-headers-csp` skill).
**Required conditions:** Victim has an active authenticated session on `www.srgit.com` and visits a malicious site making credentialed `fetch()` requests to `/wp-json/`.
**Security control expected:** Restrict `http_origin` allowlist so arbitrary third-party origins do not receive `Access-Control-Allow-Origin` + `Access-Control-Allow-Credentials: true`.
**Validation objective:** Send one clean GET request with `Origin: https://untrusted-audit-check.example` to a non-challenged public REST endpoint (e.g. `/wp-json/wp/v2/posts?per_page=1`) and inspect exact `Access-Control-*` headers.
**Potential impact:** Cross-origin leakage of authenticated user data if an admin visits an untrusted site while logged in.
**Evidence:** `EVD-016-wpjson-headers.txt` (`Vary: Origin`), `EVD-019`.
**Confidence:** Medium
**Status:** Planned

---

**Attack ID:** `ATTACK-010`
**Threat actor:** Opportunistic Attacker / XSS Attacker
**Attacker objective:** Exploit Max Mega Menu `3.10.6` (`<= 3.10.10`) `CVE-2026-134992` (CVSS 7.1 High — Unauthenticated Stored XSS) to persist arbitrary JavaScript across site navigation menus.
**Initial access:** Unauthenticated internet user (`PR:N` per Patchstack CNA).
**Target asset:** `https://www.srgit.com/` (`AST-002`)
**Entry point:** Max Mega Menu (`megamenu` `3.10.6`) menu/widget rendering or AJAX path.
**Weakness:** Max Mega Menu versions `<= 3.10.10` are vulnerable to Stored XSS (`CVE-2026-134992`, fixed in `3.10.11`, published Nov 25–27, 2026).
**Required conditions:** Plugin version `<= 3.10.10` (CONFIRMED: `3.10.6`) and site configuration exposes the affected vector.
**Security control expected:** Upgrade `megamenu` to `>= 3.10.11` (and verify `megamenu-pro` `2.4.2` updates).
**Validation objective:** Verify plugin version (`3.10.6`), assess whether `megamenu` AJAX/endpoints are reachable without modifying production navigation menus (strictly non-destructive!).
**Potential impact:** Site-wide stored JavaScript execution affecting every visitor and administrator (`Scope: Changed`).
**Evidence:** `EVD-018` (`megamenu/js/maxmegamenu.js?ver=3.10.6`).
**Confidence:** High (on vulnerable version `3.10.6`); Low/Unknown (on unauthenticated trigger reachability without source code).
**Status:** Planned

---

**Attack ID:** `ATTACK-011`
**Threat actor:** Malicious Insider / Post-Auth Escalation Attacker
**Attacker objective:** Chain a Contributor/Author compromise (or Admin Reflected XSS click) into full server RCE or Administrator takeover using multiple outdated plugins (`Yoast SEO Premium 26.8` `CVE-2026-10821`, `Ultimate Addons 1.36.41` `CVE-2026-66688`, `Premium Addons 4.11.117` `CVE-2026-131743`).
**Initial access:** Authenticated Contributor/Author (or Admin click on Reflected XSS).
**Target asset:** `https://www.srgit.com/` (`AST-002`)
**Entry point:** WordPress backend redirect/editor/widget endpoints.
**Weakness:** Multiple installed plugins allow Contributor+ Stored XSS or Author+ `.htaccess` directive injection (`CVE-2026-10821` in Yoast SEO Premium `< 27.6.1`).
**Required conditions:** Initial foothold at Contributor/Author level OR phishing an Admin.
**Security control expected:** Upgrade Yoast SEO Premium (`>= 28.9`), Elementor (`>= 4.3.6`), Elementor Pro (`>= 4.2.2`), Premium Addons (`>= 4.11.120`), Ultimate Addons (`>= 1.45.2.1`); disable file-based `.htaccess` redirects; enforce `DISALLOW_FILE_EDIT`.
**Validation objective:** Confirm whether public user registration (`wp-login.php?action=register`) is enabled or disabled, and verify plugin version applicability from advisories.
**Potential impact:** Full website and hosting account compromise.
**Evidence:** `EVD-018`.
**Confidence:** High (on plugin version exposure); Not Testable (post-auth code paths in black-box without credentials).
**Status:** Planned
