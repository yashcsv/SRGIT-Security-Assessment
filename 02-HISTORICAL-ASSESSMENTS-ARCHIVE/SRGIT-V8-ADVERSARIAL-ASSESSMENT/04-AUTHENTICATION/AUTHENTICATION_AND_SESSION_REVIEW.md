# Authentication and Session Review (`04-AUTHENTICATION/AUTHENTICATION_AND_SESSION_REVIEW.md`)

> **SRGIT V8 §8 | OWASP:** WSTG-ATHN-01/03/04/06/07/09/10, WSTG-SESS-01/02/06/08  
> **ASVS:** V2.1, V2.2, V2.5, V2.8, V3.2, V3.4  
> **Execution Status:** External authentication surface analyzed via `EVD-016` and `EVD-026`. Real credentialed session tests (cookie lifetimes, post-password 2FA prompts, role lockouts, password-reset token entropy, Application Password generation, invalidation on logout) are **`BLOCKED`** — no designated test accounts or credentials were supplied.

---

## 1. Observed Authentication Surfaces & Weaknesses (`EVD-016`, `EVD-026`)

1. **Exposed Login & Password-Reset Entrypoints without Pre-Auth Anti-Automation or Visible MFA (`NEW-V2-002`):**
   - `GET https://www.srgit.com/wp-login.php` (`200 OK`, `EVD-026` lines 26–79) exposes standard fields `log`, `pwd`, `rememberme`, `wp-submit`, `redirect_to`, `testcookie` with **`has_mfa_or_captcha_hint: false`**.
   - `GET https://www.srgit.com/wp-login.php?action=lostpassword` (`200 OK`, `EVD-026` lines 81–96) exposes unauthenticated password recovery initiation without CAPTCHA/Turnstile hints.
   - Combined with **5-vector `admin` username disclosure** (`VULN-004` + `NEW-V2-003`), password guessing or credential stuffing immediately bypasses username discovery.
   - *Verified Defensive Controls on Login Pages:* `wp-login.php` and `?action=lostpassword` DO return `Cache-Control: no-cache, must-revalidate, max-age=0, no-store, private`, `Content-Security-Policy: frame-ancestors 'self';`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, and set `wordpress_test_cookie` with `Secure; HttpOnly` (`SameSite` flag unverified in cookie string output -> absent in captured header string).
2. **WordPress Application Passwords Enabled (`EVD-016`, `EVD-026` lines 109–118):**
   - `/wp-json/` advertises `"authentication": {"application-passwords": {"endpoints": {"authorization": "https://www.srgit.com/wp-admin/authorize-application.php"}}}` (`EVD-018` lines 3150–3155).
   - `GET /wp-admin/authorize-application.php` returns `302` to `wp-login.php` rather than `404`/disabled, confirming the endpoint is active.
   - **Adversarial Consequence:** Even if an admin uses a second factor at `wp-login.php` *post-password* (unverified), a one-time compromise of `wp-login.php` or XSS-triggered approval on `authorize-application.php` or REST `POST /wp/v2/users/me/application-passwords` mints **persistent `Basic Auth` REST API credentials that bypass browser cookies and `X-WP-Nonce` checks entirely** — granting direct API calls to `/angie/v1/super-admin/execute` (`code`) and `/mcp/mcp-adapter-default-server`.
3. **Additional Auth Surfaces Identified in REST Schema (`EVD-016`):**
   - `/angie/v1/token`, `/elementor/v1/library/connect` (POST `token`), `/elementor-one/v1/connect/authorize`, `/cookiez/v1/connect/authorize`, `/ea11y/v1/connect/authorize`, `/image-optimizer/v1/connect/authorize`.

---

## 2. Blocked Authentication & Session Tests (`SRGIT V8 §8 — BLOCKED`)

The following mandatory `R2` checks could **not** execute because neither test accounts (`Subscriber` through `Administrator`) nor an isolated mailbox were supplied (`EVD-V8-003` & `006` completed all anonymous `R1` login header/cookie/TLS checks):

- Real login throttling / rate-limit threshold measurement (stopped deliberately to prohibit unapproved brute force).
- Post-password MFA/2FA verification during live login flow.
- Issued `wordpress_logged_in_*` session cookie attributes (`Secure`, `HttpOnly`, `SameSite`, domain scoping, expiration).
- Concurrent session limits, password-reset link expiration/replay behavior, logout server-side invalidation, and `redirect_to` open-redirect validation (`wp-login.php`).
