# Independent Remediation Retest Plan (`INDEPENDENT_RETEST_PLAN.md`)

> **Stage 11 (`main_prompt2.md` §13):** Measurable post-fix retest criteria using authorized closure statuses (`Open`, `In remediation`, `Remediated — pending independent retest`, `Retested — resolved`, `Partially resolved`, `Not resolved`, `Accepted risk`, `Unable to retest`). **Developer assertion alone is never sufficient to close a finding.**

## 1. Mode B Externally Retestable Checks (Public Production Safe Verification)

| Finding ID | Current Closure Status | Exact Mode B Retest Assertion | Expected Secure Pass Result |
|---|---|---|---|
| `VULN-001` | `Open` | Authoritative query to `sunrise.earth.orderbox-dns.com` & `1.1.1.1`/`8.8.8.8` for `srgit.com` (`TXT`) & `_dmarc.srgit.com` (`TXT`) | Single valid `v=spf1` TXT record (`<= 10` lookups); valid `v=DMARC1` (`p=quarantine` or `p=reject`, `pct=100`). |
| `VULN-002` | `Open` | Inspect `?ver=` query string on `elementor-pro` assets across `/`, `/services/`, `/contact-us/`; re-sweep sitemap for forms | `Elementor Pro >= 4.2.2` (`4.3.x+`) served cleanly after cache purge; `0` upload forms. |
| `VULN-003A`–`F`, `NEW-V2-001` | `Open` | Inspect `?ver=` query strings, HTML meta/comments (`Yoast`), & asset headers across `megamenu`, `megamenu-pro`, `elementor`, `premium-addons`, `wordpress-seo-premium`, `ultimate-elementor`, `contact-form-7`, `image-optimization` | All components meet patched baselines (`megamenu >= 3.10.11`, `elementor >= 4.3.6`, `premium-addons >= 4.11.120`, `yoast >= 28.9`, `uae >= 1.45.2.1`, `cf7 >= 6.2.5`, `image-optimization >= 1.7.8`). |
| `VULN-004`, `NEW-V2-003` | `Open` | `GET /wp-json/wp/v2/users`, `GET /?author=1`, `GET /author-sitemap.xml`, `GET /wp-json/oembed/1.0/embed?url=https://www.srgit.com/`, `GET /feed/` | ALL **5** vectors omit `admin` login/slug (`401`/`403`/`404` or neutral display name) & `<generator>` stripped. |
| `NEW-V2-002` | `Open` | `GET /wp-login.php` DOM & `GET /wp-json/` root `authentication` object | `/wp-json/` no longer exposes `application-passwords` (unless scoped allowlist active); `/wp-login.php` shows active MFA/Turnstile protection or internal 2FA attestation provided. |
| `VULN-005`, `NEW-V2-005` | `Open` | `GET /robots.txt` + full 54-URL DOM sweep + VT check (after token sign-in) + passive RDAP check | `robots.txt` points to `https://www.srgit.com/sitemap_index.xml`; `0` matches for `unpkg.com`, `studioux.in`, `srgit.in` on `www.srgit.com`; `srgit.in` clean/retired. |
| `VULN-006`, `NEW-V2-004` | `Open` | `GET` & `OPTIONS` on `/wp-json/`, `/wp/v2/posts`, `/wp/v2/users/me` using `Origin: https://untrusted.example` and `Origin: null` | Zero `Access-Control-Allow-Origin` & `Access-Control-Allow-Credentials: true` emitted for untrusted or `null` origins. |
| `VULN-007` | `Open` | `curl.exe -sI` on `https://www.srgit.com/`, subpages, blog, & `https://srgit.com/` | `HSTS`, `XFO`, `XCTO`, `Referrer-Policy`, `Permissions-Policy`, and valid `CSP` present consistently. |
| `VULN-008` | `Open` | Read-only DOM check on `/`, `/contact-us/`, `/services/`, `/portfolio/` | Cloudflare Turnstile / reCAPTCHA v3 rendered on Contact Form 7 `wpcf7-f2548`. |
| `VULN-009`, `NEW-V2-006` | `Open` | `GET` on `/home-changes/`, `/home-2-2/`, `/home-page-changes/`, `/readme.html`, `/license.txt`, plugin `readme.txt`, `/wp-links-opml.php`, `HEAD /wp-cron.php`, `/.well-known/security.txt` | Draft pages `301`/`404`; docs/`opml`/`wp-cron.php` return `403`/`404`; `/.well-known/security.txt` returns `200 OK`. |
| `VULN-010` | `Open` | DoH `CAA` & `DS` check (`1.1.1.1`) | `CAA` returns `issue "letsencrypt.org"`. |

## 2. Mode C / Admin Attestation Retest Requirements (Cannot Be Proven Black-Box Externally)
For full closure (`Retested — resolved`) on internal/post-auth findings, SRGIT must additionally supply either **Mode C staging access + test roles** (`Contributor`, `Author`, `Admin`) + **test mailbox** or verifiable administrative screenshots/configs confirming:
1. Verified **DMARC quarantine/reject behavior** and legitimate WordPress/CF7 mail SPF/DKIM alignment via a controlled **test mailbox** (`VULN-001`, `VULN-008`).
2. `wp-config.php` (`DISALLOW_FILE_EDIT`, `DISABLE_WP_CRON`) & `/wp-content/uploads/.htaccess` PHP denial rules (`VULN-002`, `VULN-003`).
3. Yoast Redirects set to PHP rather than `.htaccess` (`CVE-2026-10821`), `CookieYes` installed version `>= 3.5.8` (`CVE-2026-104719`), and `admin` user migration + enforced TOTP MFA (`VULN-003`, `VULN-004`, `NEW-V2-002`).
4. Separate cleanup/remediation status of `srgit.in` (`91.232.125.62`) and disposition of `ar.srgit.com` (`45.81.23.22`) / `su.srgit.com` (`45.81.23.33`).
