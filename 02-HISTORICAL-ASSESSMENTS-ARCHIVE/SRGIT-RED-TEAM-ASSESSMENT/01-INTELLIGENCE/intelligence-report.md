# Company & Website Intelligence Report — SRGIT (`https://srgit.com/`)

## 1. Executive Intelligence Summary

SRGIT (SunRise Group of International Technology) is an India-based B2B web design, WordPress, mobile app (Flutter), API integration, and AI services agency operating publicly at `https://srgit.com/` (canonicalized via WordPress 301 redirect to `https://www.srgit.com/`).

From an external attacker's perspective, SRGIT's primary digital property (`www.srgit.com`) is a **WordPress 7.1.5 + Elementor 4.2.3 / Elementor Pro 4.2.1** marketing and lead-generation site hosted on a shared/cPanel Apache server (`69.167.168.8`, Liquid Web, reverse DNS `host.creativethemes.co.in.`).

### Key Intelligence Highlights (Observed Before Active Validation)

1. **Email Authentication & Anti-Spoofing Breakdown (High Security Relevance):**
   - `srgit.com` publishes **two conflicting `v=spf1` TXT records** (`include:spf.titan.email ~all` and `include:_spf.google.com -all`) AND **no DMARC record** (`_dmarc.srgit.com` returns empty/NXDOMAIN). Under RFC 7208 §3.2/§4.5, multiple SPF records yield `PermError`, leaving both envelope and visible `From:` headers without enforceable DMARC protection.
2. **Related Domain & Third-Party Asset Contamination (`srgit.in` and `studioux.in`):**
   - `https://www.srgit.com/robots.txt` points crawlers to `https://srgit.in/sitemap.xml` and `https://srgit.in/sitemap_1.xml` instead of `www.srgit.com/sitemap_index.xml`.
   - Live pages on `www.srgit.com` embed an OpenGraph image from `https://srgit.in/wp-content/uploads/2025/03/icon-1.png` (`contact-us`), Yoast `sameAs` referencing `https://srgit.in`, and an `@import url("https://studioux.in/mockupdesign/style.css")` stylesheet on the homepage.
   - Passive DNS shows `srgit.in` hosted on `91.232.125.62` with nameservers `ns1.studioux.in` / `ns2.studioux.in`, and VirusTotal flags `srgit.in` with `3 malicious / 2 suspicious` vendor detections (last analyzed `2026-11-26`). `srgit.in` and `studioux.in` require owner scope clarification and represent immediate third-party / sibling-domain supply-chain trust risk.
3. **Subdomain & Hosting Footprint:**
   - CT logs and passive DNS reveal cPanel service hostnames on `69.167.168.8` (`cpanel`, `webmail`, `webdisk`, `autoconfig`, `autodiscover`, `cpcalendars`, `cpcontacts`), Google Workspace custom URL `mail.srgit.com` (`ghs.google.com`), and two separate infrastructure subdomains (`ar.srgit.com` -> `45.81.23.22` PTR `server.hostdel.com.`, `su.srgit.com` -> `45.81.23.33` PTR `host0.hiphopc.net.`). Both `45.81.23.x` IPs carry minor (1 malicious / 1 suspicious) historical VirusTotal flags and are held `DISCOVERED_UNVERIFIED` pending owner confirmation.
4. **Expanded WordPress Plugin, AI/MCP & Lead-Generation Surface:**
   - 421 REST API routes across 21 namespaces—including WordPress core `wp/v2`, `wp-abilities/v1`, `mcp`, `elementor-mcp-composer/v1.0.19`, `angie/v1`, `elementor-ai/v1`, `cookiez/v1`, `ea11y/v1`, `contact-form-7/v1`, `yoast/v1`, and `bsf-core/v1`.
   - `author-sitemap.xml` exposes `/author/admin/`.
   - Contact Form 7 (`wpcf7-f2548`) is deployed across major pages (`/`, `/about-us/`, `/services/`, `/portfolio/`, `/contact-us/`) without an observable client-side CAPTCHA/Turnstile widget in the form markup.
   - Leftover/staging-named pages (`/home-page-changes/`, `/home-changes/`, `/home-2-2/`) remain published in `page-sitemap.xml`.

## 2. Website Component & Functionality Map (Phase 1 Inventory)

| Component | Observed URL(s) | Purpose | Inputs | Outputs | Auth Required | Security Relevance |
|---|---|---|---|---|---|---|
| **Apex Redirector** | `http://srgit.com/`, `https://srgit.com/`, `http://www.srgit.com/` | Redirects to canonical `https://www.srgit.com/` | HTTP Host/URL | 301 Redirect (`X-Redirect-By: WordPress`) | None | Missing HSTS (`Strict-Transport-Security`) means initial HTTP visits rely on server 301 without browser pre-enforcement |
| **Homepage** | `https://www.srgit.com/` | Corporate showcase, services summary, portfolio highlights, embedded quote form | URL query strings, CF7 form (`wpcf7-f2548-p4203-o1`) | HTML (252 KB), Yoast JSON-LD schema, third-party scripts/styles (`unpkg.com`, `studioux.in`, `jsdelivr`) | None | Missing security headers, unpinned `unpkg.com` `<script>`, external CSS `@import` from `studioux.in`, `target="_blank"` links missing `noopener` (legacy mitigation note) |
| **Contact / Quote Forms** | `/`, `/about-us/`, `/services/`, `/portfolio/`, `/contact-us/` | Lead capture (`Name`, `Email`, `Phone`, `Service` select, `Message`) via CF7 ID `2548` | `POST` to `/wp-json/contact-form-7/v1/contact-forms/2548/feedback` or form action | JSON validation/status response + outbound email notification to SRGIT | None | No visible CAPTCHA/Turnstile in DOM -> spam/mail-relay/resource abuse vector if rate limiting is absent |
| **Site Search** | `https://www.srgit.com/?s={search_term_string}` (declared in Yoast JSON-LD) | WordPress search functionality | `s` query parameter | Rendered search HTML | None | Potential reflected XSS / query manipulation if theme or search widgets fail output escaping (to verify safely) |
| **Blog & Author Archives** | `/blog/`, `/author/admin/`, `/category/*`, `/feed/`, `/comments/feed/` | Content marketing & RSS feeds | URL path/query | HTML posts, XML feeds, Yoast author schema | None | Exposes WordPress username/slug `admin` and `sameAs: https://srgit.in` |
| **Draft / Alternate Homepages** | `/home-page-changes/`, `/home-changes/`, `/home-2-2/` | Likely staging/revision homepages left published | URL | Published HTML pages | None | Leftover pages increase attack surface / outdated widget exposure |
| **WordPress REST API** | `/wp-json/` (21 namespaces, 421 routes) | Headless/block/plugin/AI/MCP/CF7 backend APIs | HTTP `GET`/`POST`, JSON, `Origin` header | JSON responses | Varies by route | High-value API surface (`wp/v2/users`, `angie/v1`, `elementor-mcp-composer/v1.0.19`, `mcp`, `wp-abilities/v1`, `cookiez/v1`, CORS) |
| **WordPress Auth & RPC** | `/wp-login.php`, `/wp-admin/`, `/xmlrpc.php` | Admin authentication & legacy XML-RPC interface | Credentials, XML-RPC payloads | Login UI, auth cookies, XML responses | Auth required for admin | Brute-force/username-enumeration/clickjacking/pingback attack surface |
| **Crawler & SEO Controls** | `/robots.txt`, `/sitemap_index.xml`, `/*-sitemap.xml` | Crawler directives & indexed URLs | HTTP GET | Text/XML | None | `robots.txt` misconfigured to `srgit.in`; `author-sitemap.xml` exposes `admin` |
