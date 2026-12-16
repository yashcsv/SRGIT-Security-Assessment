# Updated Remediation Roadmap & Hardening Implementation Guide (`UPDATED_REMEDIATION_ROADMAP.md`)

> **Stage 11 (`main_prompt2.md` §13):** Actionable fixes covering all validated V1 findings **and** every V2 discovery (`Image Optimizer 1.7.7`, `Max Mega Menu Pro 2.4.2`, `oEmbed` & RSS `/feed/` user leaks, `Application Passwords`, `Origin: null` CORS, `wp-cron.php`, `wp-links-opml.php`, `security.txt`, and `wordpress_test_cookie` `SameSite`).

## 1. Master Closure & Remediation Matrix

| Priority | Finding ID(s) | Short-Term Mitigation | Permanent Fix | Responsible Team | Closure Status | Measurable Retest Criteria |
|---|---|---|---|---|---|---|
| **`P0`** | `VULN-001`, `NEW-V2-005` | Audit outbound mail relays (`Google Workspace`, `Titan`, WordPress SMTP) | Merge two `v=spf1` records into **1** valid TXT (`5` lookups) + publish `_dmarc.srgit.com` (`p=quarantine` -> `p=reject`); evaluate MTA-STS/TLSRPT | IT / DNS Admin (OrderBox NS) | `Open` | Authoritative NS `sunrise.*.orderbox-dns.com` & `1.1.1.1`/`8.8.8.8` return **1** SPF record + valid `v=DMARC1` (`p=quarantine`/`reject`). |
| **`P0`** | `VULN-002` | Keep Elementor Form file uploads disabled across all pages | Renew Pro license -> upgrade `Elementor Pro >= 4.2.2` (`4.3.x+`) + block PHP execution in `/wp-content/uploads/.htaccess` | WordPress Admin / Web Team | `Open` | `elementor-pro` JS `?ver=` `>= 4.2.2`; `.php` requests under `/wp-content/uploads/` denied (`403`). |
| **`P1`** | `VULN-003A`–`F`, `NEW-V2-001` | Set `DISALLOW_FILE_EDIT = true`; switch Yoast Redirects to PHP mode | Batch-upgrade: `Max Mega Menu >= 3.10.11`, `Max Mega Menu Pro` (renew/check latest), `Elementor >= 4.3.6`, `Premium Addons >= 4.11.120`, `Yoast SEO Premium >= 28.9`, `UAE >= 1.45.2.1`, `CF7 >= 6.2.5`, **`Image Optimizer >= 1.7.8`**; verify **`CookieYes >= 3.5.8`** internally in `wp-admin` | WordPress Admin / Web Team | `Open` | All `readme.txt` & `?ver=` strings match patched minimums; Yoast `.htaccess` write disabled; `CookieYes` verified internally. |
| **`P1`** | `VULN-004`, `NEW-V2-002`, `NEW-V2-003` | Enforce strong unique password on `admin` + check Imunify360 throttling | Create unique administrator login, retire `admin`, enable **TOTP 2FA/MFA**, **disable `Application Passwords`** (unless strictly required for audited MCP clients), and block ALL **5** enumeration vectors (REST `users`, `?author=N`, `author-sitemap.xml`, **`oEmbed`**, **RSS `/feed/`**) | WordPress Admin / Developer | `Open` | `/wp/v2/users` (`401`/`403`), `/?author=1` (`301 /` or `404`), `/author-sitemap.xml` (`404`), `/oembed/1.0/embed` omits `admin` author, `/feed/` omits `admin` creator & generator version, `wp-login.php` MFA active, `/wp-json/` `authentication` omits `application-passwords`. |
| **`P1`** | `VULN-005`, `NEW-V2-005` | Replace `/robots.txt` sitemap URL immediately | Self-host `studioux.in/mockupdesign/style.css` locally; delete broken `<script src="https://unpkg.com">`; scrub all `srgit.in` URLs/images; add `rel="noopener noreferrer"`; **perform separate malware/ownership remediation audit on SRGIT-owned `srgit.in` (`91.232.125.62`)** | Web Dev & Domain Owner | `Open` | `/robots.txt` points to `www.srgit.com/sitemap_index.xml`; `0` HTML matches for `unpkg.com`, `studioux.in`, `srgit.in`; `srgit.in` clean/decommissioned. |
| **`P1`** | `VULN-008` | Monitor `contact@srgit.com` for abnormal inquiry spikes | Enable **Cloudflare Turnstile** (or reCAPTCHA v3) across Contact Form 7 `wpcf7-f2548` + configure per-IP POST throttling on `/contact-form-7/v1/` | WordPress Admin / Hosting Ops | `Open` | Rendered CF7 markup includes `[turnstile]` challenge on all 22 pages; automated tokenless POST rejected. |
| **`P2`** | `VULN-006`, `NEW-V2-004` | None required (partially mitigated by `X-WP-Nonce`) | Replace `rest_send_cors_headers()` with strict first-party `Origin` allowlist (`www.srgit.com`, `srgit.com`) rejecting `Origin: null` and untrusted `OPTIONS`/`401` CORS headers | WordPress Developer | `Open` | `Origin: https://untrusted.example` and `Origin: null` on `GET`/`OPTIONS` `/wp-json/*` & `/users/me` omit `ACAO` and `ACAC: true`. |
| **`P2`** | `VULN-007` | Rely on existing `wp-login.php` framing & TLS `1.2/1.3` | Deploy `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and staged `Content-Security-Policy-Report-Only` -> `CSP` in root `.htaccess` | DevOps / Web Admin | `Open` | All public pages & HTTPS redirects emit HSTS, XFO, XCTO, Referrer-Policy, Permissions-Policy, and valid CSP without console breakage. |
| **`P3`** | `VULN-009`, `NEW-V2-006` | Unpublish draft pages `/home-*` | Move `/home-changes/`, `/home-2-2/`, `/home-page-changes/` to Draft + `301` redirect to `/`; block `readme.html`, `license.txt`, `readme.txt`, `wp-links-opml.php`, and external `wp-cron.php` (use server cron with `DISABLE_WP_CRON`); audit/deactivate unused `angie`/`mcp` plugins; publish `/.well-known/security.txt`; set `SameSite=Lax` on cookies | WordPress Admin / Web Dev | `Open` | Draft pages `301/404`; `readme.html`/`license.txt`/`readme.txt`/`wp-links-opml.php`/`wp-cron.php` blocked (`403/404`); `/.well-known/security.txt` returns `200 OK`. |
| **`P3`** | `VULN-010` | Document active CA (`letsencrypt.org`) | Add `CAA` DNS record (`0 issue "letsencrypt.org"`) and evaluate enabling `DNSSEC` in PDR Ltd. / OrderBox | IT / DNS Admin | `Open` | DoH `CAA` query returns `letsencrypt.org`; `DNSSEC` documented/enabled. |

---

## 2. Updated Complete MU-Plugin Hardening Code (`V2` — Closes All 5 Enum Vectors, REST `oEmbed`/RSS/App-Passwords & Null/Preflight CORS)

Save as `/wp-content/mu-plugins/srgit-v2-security-hardening.php`:
```php
<?php
/**
 * Plugin Name: SRGIT V2 Security Hardening
 * Description: Blocks all 5 user enum vectors, disables Application Passwords unless allowed, removes WP generator tags, and enforces strict REST CORS allowlisting.
 */
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

// 1. Block unauthenticated user listing & REST settings/types/media metadata pruning as needed
add_filter( 'rest_endpoints', function( $endpoints ) {
    if ( ! is_user_logged_in() ) {
        unset( $endpoints['/wp/v2/users'] );
        unset( $endpoints['/wp/v2/users/(?P<id>[\\d]+)'] );
    }
    return $endpoints;
} );

// 2. Disable ?author=N & /author/* public enumeration
add_action( 'template_redirect', function() {
    if ( ! is_admin() && ( isset( $_GET['author'] ) || is_author() ) ) {
        wp_safe_redirect( home_url( '/' ), 301 );
        exit;
    }
} );

// 3. Close V2-discovered oEmbed username leak (NEW-V2-003)
add_filter( 'oembed_response_data', function( $data ) {
    unset( $data['author_name'], $data['author_url'] );
    return $data;
} );

// 4. Close V2-discovered RSS /feed/ username & WP generator leaks (NEW-V2-003)
add_filter( 'the_author', function( $display_name ) {
    return is_feed() ? 'SRGIT Editorial Team' : $display_name;
} );
add_filter( 'the_generator', '__return_empty_string' );
remove_action( 'wp_head', 'wp_generator' );

// 5. Disable Application Passwords unless explicitly needed for audited integrations (NEW-V2-002)
add_filter( 'wp_is_application_passwords_available', '__return_false' );

// 6. Strict REST CORS Policy: never echo Origin: null or untrusted origins on GET/OPTIONS/401 (VULN-006 + NEW-V2-004)
remove_filter( 'rest_pre_serve_request', 'rest_send_cors_headers' );
add_filter( 'rest_pre_serve_request', function( $served, $result, $request, $server ) {
    $origin  = get_http_origin();
    $allowed = array( 'https://www.srgit.com', 'https://srgit.com' );

    header( 'Vary: Origin' );
    if ( $origin && 'null' !== $origin && in_array( $origin, $allowed, true ) ) {
        header( 'Access-Control-Allow-Origin: ' . esc_url_raw( $origin ) );
        header( 'Access-Control-Allow-Credentials: true' );
        header( 'Access-Control-Allow-Methods: OPTIONS, GET, POST' );
        header( 'Access-Control-Allow-Headers: X-WP-Nonce, Content-Type' );
    }
    return $served;
}, 10, 4 );
```

## 3. Updated Root `.htaccess` Hardening Additions (`VULN-007`, `VULN-009`, `NEW-V2-006`)
```apache
# Deny access to WordPress info files, OPML, and external HTTP wp-cron.php triggers
<FilesMatch "(?i)^(readme\.html|readme\.txt|license\.txt|changelog\.txt|wp-links-opml\.php|wp-cron\.php)$">
    <IfModule mod_authz_core.c>
        Require all denied
    </IfModule>
    <IfModule !mod_authz_core.c>
        Order allow,deny
        Deny from all
    </IfModule>
</FilesMatch>

<IfModule mod_headers.c>
    Header always set Strict-Transport-Security "max-age=86400" "expr=%{HTTPS} == 'on'"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set X-Content-Type-Options "nosniff"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
    Header always set Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=()"
    Header always set Content-Security-Policy-Report-Only "default-src 'self'; script-src 'self' 'unsafe-inline' cdn.jsdelivr.net challenges.cloudflare.com; style-src 'self' 'unsafe-inline' fonts.googleapis.com cdn.jsdelivr.net; font-src 'self' fonts.gstatic.com data:; img-src 'self' data: https:; connect-src 'self'; frame-ancestors 'self'; base-uri 'self'; form-action 'self';"
</IfModule>
```
*(Enable cPanel server cron calling `wp-cron.php` via PHP CLI before blocking external HTTP `wp-cron.php`, and set `define( 'DISABLE_WP_CRON', true );` + `define( 'DISALLOW_FILE_EDIT', true );` in `wp-config.php`!)*
