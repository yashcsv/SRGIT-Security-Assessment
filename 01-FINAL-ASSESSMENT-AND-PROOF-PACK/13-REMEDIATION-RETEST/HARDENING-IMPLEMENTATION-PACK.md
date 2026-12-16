# SRGIT Website — Actionable Hardening & Remediation Implementation Pack (`13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md`)

> **Purpose:** Ready-to-apply defensive configurations strictly derived from verified `srgit.com` / `www.srgit.com` findings (`V8-FND-01`..`V8-FND-15`, `REM-01`..`REM-22`) and aligned with `WordPress-Security-Skills-dev` *(external reference outside client package)*.  
> **Deployment Rule:** Test every code/header/plugin change in a backup-snapshotted staging environment before production cutover, then re-verify with the exact `13-REMEDIATION-RETEST/RETEST-PROOF/RETEST-PLAN.md` condition.

---

## 1. Domain & OrderBox DNS Fixes (`REM-08`, `REM-01`, `REM-20` — `P0` Immediate)

### 1.1 Registrar Expiry (`EVD-V19-001`)
- Renew `srgit.com` immediately (expires **`2026-12-19T13:31:56Z`**), enable auto-renew + billing alert, retain `clientTransferProhibited`, and enable hardware/app MFA on the registrar + OrderBox DNS panel.

### 1.2 Fix Conflicting SPF `PermError`, Add DMARC & CAA (`EVD-V19-002`, `EVD-V19-014`)
1. **Remove BOTH conflicting apex `TXT` records** (`"v=spf1 include:spf.titan.email ~all"` and `"v=spf1 include:_spf.google.com -all"`). Note `EVD-V19-014` confirmed **all `7` authoritative `MX` records point exclusively to Google Workspace** (`aspmx.l.google.com`, `alt1/alt2`, `aspmx2..5`), so unless Titan is still used separately for outbound SMTP, dropping `spf.titan.email` cleanly resolves the `PermError`.
2. **Publish ONE consolidated `TXT` record on `@` (`srgit.com`)** matching active verified senders (if Google Workspace only: `v=spf1 include:_spf.google.com -all`; if Titan outbound relay still active: below):
   ```dns
   srgit.com.  3600  IN  TXT  "v=spf1 include:_spf.google.com include:spf.titan.email ~all"
   ```
   *(Once unapproved senders are decommissioned, tighten `~all` to `-all`.)*
3. **Publish `_dmarc.srgit.com` (staged rollout `p=none` -> `quarantine` -> `reject`):**
   ```dns
   _dmarc.srgit.com.  3600  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@srgit.com; adkim=r; aspf=r; fo=1"
   ```
4. **Publish `CAA` records restricting certificate issuance (e.g., Let's Encrypt only):**
   ```dns
   srgit.com.  3600  IN  CAA  0 issue "letsencrypt.org"
   srgit.com.  3600  IN  CAA  0 iodef "mailto:security@srgit.com"
   ```
5. Enable DNSSEC (`DS` record) via registrar / OrderBox after testing zone signing.

---

## 2. WordPress Core/Plugin Upgrades & Pruning (`REM-02`..`REM-07` — `P0`/`P1`)

Take a full filesystem + database backup first, then apply verified minimum patched builds (`EVD-V19-004`):
- **Elementor Pro:** `4.2.1` -> **`>= 4.2.2`** (`CVE-2026-32475`, CWE-434)
- **Max Mega Menu:** `3.10.6` -> **`>= 3.10.11`** (`CVE-2026-134992`); verify/renew/remove legacy **`megamenu-pro 2.4.2`** (`2025-04-14`)
- **Yoast SEO / Yoast SEO Premium:** `26.8` -> **`>= 28.9`** (Core) / **`>= 27.6.1`** (Premium) (`CVE-2026-120413`, `10821`, `1293`, `3427`)
- **Elementor Core:** `4.2.3` -> **`>= 4.3.6`** (covers `CVE-2026-11905` fixed `4.2.4` + XSS fixes)
- **Image Optimizer by Elementor:** `1.7.7` -> **`>= 1.7.8`** (`CVE-2026-109889`)
- **Premium Addons for Elementor:** `4.11.117` -> **`>= 4.11.120`** (`CVE-2026-131766`, `131743`, `129012`)
- **Ultimate Addons for Elementor:** `1.36.41` -> **`>= 1.45.2.1`** (`CVE-2026-66688`)
- **Contact Form 7:** `6.1.7` -> **`>= 6.2.5`** (`CVE-2026-120406`) + enable **Cloudflare Turnstile / CAPTCHA** on `wpcf7-f2548`
- **Angie AI (`1.1.19`) / MCP:** Deactivate/remove in production unless actively required (`REM-07` — eliminates `/angie/v1/super-admin/execute`, `read`, `list`, and `/mcp/*` post-auth attack surface).

---

## 3. Apache `.htaccess` Security Headers, File Hardening & Uploads Lock (`REM-18`, `REM-19`, `REM-02`)

Add to root `.htaccess` (verify in staging first, especially `CSP` in `Report-Only` mode):
```apache
# Block direct access to info-leak / SCM / backup files
<FilesMatch "^(readme\.html|license\.txt|wp-links-opml\.php|xmlrpc\.php)$">
    Require all denied
</FilesMatch>
<FilesMatch "(readme\.txt|CHANGELOG\.md)$">
    Require all denied
</FilesMatch>

<IfModule mod_headers.c>
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains" "expr=%{HTTPS} == 'on'"
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
    Header always set Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=()"
    # Deploy CSP in Report-Only first so live Elementor/WP assets are inventoried cleanly
    Header always set Content-Security-Policy-Report-Only "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://cdn.jsdelivr.net; font-src 'self' https://fonts.gstatic.com data:; img-src 'self' data: https:; frame-ancestors 'self';"
</IfModule>
```

Inside `wp-content/uploads/.htaccess` (prevents PHP execution if an upload bypass occurs):
```apache
<FilesMatch "\.(?i:php|phtml|php3|php4|php5|php7|phar)$">
    Require all denied
</FilesMatch>
```

---

## 4. WordPress MU-Plugin Hardening (`wp-content/mu-plugins/srgit-security-hardening.php`) (`REM-10`, `REM-11`, `REM-17`)

Restrict unauthenticated user enumeration, disable unused Application Passwords, restrict `wp/v2/search` internal template leak (`elementor_library`), and replace permissive `Origin: null` / wildcard REST CORS:
```php
<?php
/**
 * Plugin Name: SRGIT Security Hardening (MU)
 * Description: Disables public user enumeration, Application Passwords (if unneeded), and enforces strict REST CORS allowlist.
 */
if ( ! defined( 'ABSPATH' ) ) { exit; }

// 1. Disable Application Passwords unless explicitly needed
add_filter( 'wp_is_application_passwords_available', '__return_false' );

// 2. Require authentication for /wp/v2/users and block ?author= / /author/ enumeration
add_filter( 'rest_endpoints', function( $endpoints ) {
    if ( ! is_user_logged_in() ) {
        unset( $endpoints['/wp/v2/users'], $endpoints['/wp/v2/users/(?P<id>[\d]+)'] );
    }
    return $endpoints;
});
add_action( 'template_redirect', function() {
    if ( is_author() && ! is_user_logged_in() ) {
        wp_safe_redirect( home_url( '/' ), 301 );
        exit;
    }
});

// 3. Enforce strict CORS origin allowlist (eliminates untrusted Origin & null reflection with ACAC: true)
add_action( 'rest_api_init', function() {
    remove_filter( 'rest_pre_serve_request', 'rest_send_cors_headers' );
    add_filter( 'rest_pre_serve_request', function( $value ) {
        $origin = get_http_origin();
        $allowed = [ 'https://www.srgit.com', 'https://srgit.com' ];
        if ( $origin && in_array( $origin, $allowed, true ) ) {
            header( 'Access-Control-Allow-Origin: ' . esc_url_raw( $origin ) );
            header( 'Access-Control-Allow-Credentials: true' );
            header( 'Vary: Origin' );
        } else {
            header_remove( 'Access-Control-Allow-Origin' );
            header_remove( 'Access-Control-Allow-Credentials' );
        }
        return $value;
    }, 15 );
}, 15 );
```

## 5. Supply-Chain & Admin Hygiene (`REM-13`, `REM-14`, `REM-09`)
1. **Clean `srgit.in` References:** Update `/robots.txt` Sitemap URL to `https://www.srgit.com/sitemap_index.xml`, update `admin` user profile `Website` URL (`EVD-V8-003`), and replace `/contact-us/` embedded asset reference to `srgit.in`.
2. **Eliminate External CSS / Broken `unpkg.com`:** Self-host verified CSS instead of `@import url("https://studioux.in/mockupdesign/style.css")`, remove `<script src="https://unpkg.com"></script>`, add `rel="noopener noreferrer"` on external `target="_blank"` anchors, and serve fonts from canonical `https://www.srgit.com/` so the `8` font CORS errors disappear.
3. **Identity Perimeter:** Rename login slug from generic `admin` to a unique non-public admin handle, enforce MFA (`Two-Factor` / TOTP / Passkeys) for all administrators, add login rate limiting / Fail2ban, and inspect `wp-content/uploads/` for any unexpected `.php` files.
