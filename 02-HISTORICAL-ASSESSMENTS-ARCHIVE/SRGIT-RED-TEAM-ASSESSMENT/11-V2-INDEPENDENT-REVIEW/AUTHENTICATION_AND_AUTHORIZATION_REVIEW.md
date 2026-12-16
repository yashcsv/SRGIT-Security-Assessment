# Authentication & Authorization Security Review (`AUTHENTICATION_AND_AUTHORIZATION_REVIEW.md`)

> **Stage 7 (`main_prompt2.md` §§8.1, 8.2):** Independent black-box review of authentication interfaces, identity exposure, cookies, Application Passwords, and observed vs. untested role-based authorization boundaries.

---

## 1. Authentication Surface Evaluation (`§8.1`)

| Auth Control / Component | Mode B Observation (`EVD-016`, `EVD-019`, `EVD-023`, `EVD-026`) | Security Assessment & Confidence |
|---|---|---|
| **Login Interface (`/wp-login.php`)** | Accessible at default path (`200 OK`, `7,755B`). Loads **only** WordPress core `7.1.5` login scripts/CSS (`jquery`, `zxcvbn`, `password-strength-meter`, `user-profile`, `login.min.css`) and vanilla fields (`log`, `pwd`, `rememberme`, `wp-submit`, `redirect_to`, `testcookie`). `has_mfa_or_captcha_hint: false`. | **Weakness (`NEW-V2-002`):** No visible frontend MFA/TOTP prompt, CAPTCHA, Turnstile, or login-renaming plugin on `wp-login.php`. *(Server-side post-password MFA or host lockout cannot be verified or bypassed under black-box RoE.)* |
| **Account Identity Exposure (`admin`)** | Confirmed **only** `1` active public author (`id: 1`, `name: "admin"`, `slug: "admin"`; `/?author=2` -> `404`). Exposed across **5 distinct vectors**: REST `/wp/v2/users`, `/?author=1`, `/author-sitemap.xml`, PLUS newly discovered **`/wp-json/oembed/1.0/embed`** and **RSS `/feed/` (`<dc:creator>`)**. | **Confirmed Weakness (`E3`):** `VULN-004` expanded by `NEW-V2-003`. Using predictable `admin` alongside `5` enumeration leaks eliminates username entropy. |
| **Application Passwords (`/wp-admin/authorize-application.php`)** | `/wp-json/` advertises `"application-passwords"` authentication enabled (`EVD-016`). Unauthenticated `GET` to `/wp-admin/authorize-application.php` redirects cleanly (`302` -> `/wp-login.php?redirect_to=...&reauth=1`) with `no-store` cache headers (`EVD-026`). | **Confirmed Surface (`NEW-V2-002`):** Enabled post-auth REST/MCP token mechanism that bypasses interactive browser 2FA if an account creates an App Password or if an admin approves a crafted `?app_name=...&success_url=...` consent request while logged in. |
| **Public Registration & Password Recovery** | `?action=register` cleanly redirects (`302`) to `?registration=disabled`. `?action=lostpassword` is open (`200 OK`, standard WordPress flow; no email/reset abuse tested). | **Positive Control (Reg Closed) / Standard Recovery Exposure** |
| **Login Page Response Security & Cookies** | `/wp-login.php` sets `X-Frame-Options: SAMEORIGIN`, `Content-Security-Policy: frame-ancestors 'self';`, `Referrer-Policy: strict-origin-when-cross-origin`, `Cache-Control: no-cache, must-revalidate, max-age=0, no-store, private`, and `Set-Cookie: wordpress_test_cookie=WP%20Cookie%20check; path=/; secure; HttpOnly`. | **Mostly Strong (`E2`):** Framing & caching on auth portal properly protected; minor cookie gap (`SameSite` omitted on `wordpress_test_cookie`; real auth cookie attributes untestable without creds). |
| **Front-End Cookie Hygiene (`/` & Archives)** | Cold unauthenticated `GET` across `/`, `/contact-us/`, `8` categories, and `/author/admin/` returned **`set_cookies: []`** (`EVD-026`). | **Positive Control (`E2`):** Zero tracking/session cookies set prior to consent/auth. |
| **Admin Portal & Redirects (`/wp-admin/`)** | Unauthenticated `GET` returns `302 Found` -> `wp-login.php` (`reauth=1`, `0B` body, `no-store` cache). | **Positive Control (`E2`)** |
| **AJAX Login Handler (`uael_login_form_script`)** | Ultimate Addons `uael_login_form_script` localization object (`ajax_url: admin-ajax.php`) loads on homepage (`EVD-010`), though no public UAEL login widget rendered on audited pages. | **Informational (`E1`):** Alternate hidden AJAX login code path present if UAE plugin active. |
| **External Identity Provider (`Microsoft 365 Entra`)** | `srgit.com` confirmed Managed Microsoft 365 tenant (`EVD-019`) alongside Google Workspace MX. WordPress `/wp-login.php` shows no SSO integration (separate credentials). | **Observation (`E1`):** Separate corporate email & CMS auth planes. |

---

## 2. Role-Based Authorization Matrix (`§8.2`)

> **Important Scope Integrity Note:** Because SRGIT did not supply test accounts (`Subscriber`, `Contributor`, `Author`, `Editor`, `Administrator`) and `Mode C` staging is unavailable, only the **Anonymous / Unauthenticated** column was tested via `Mode B` read-only checks (`EVD-023`, `EVD-026`, `EVD-028`). Authenticated role permissions reflect **Expected WP / CVE Design (`Mode C Untestable`)**.

| Resource / Action | Anonymous (`Tested Mode B` — `EVD-023/026`) | Subscriber / Contributor (`Untested — Mode C Req.`) | Author / Editor (`Untested — Mode C Req.`) | Administrator (`Untested — Mode C Req.`) |
|---|---|---|---|---|
| **Public Pages, Posts, Categories (`/`, `/blog/`, etc.)** | `200 OK` (`Allowed`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **Admin Portal (`/wp-admin/`, `authorize-application.php`)** | `302 -> wp-login.php` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/wp/v2/users` & `oembed/1.0/embed` & `/feed/`** | **`200 OK` (`Leaks admin` — `FAIL`)** | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/wp/v2/users/me` & `/wp/v2/settings`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/wp/v2/types`, `/taxonomies`, `/statuses`, `/media`** | **`200 OK` (`Public Read — CPTs & media author:1`)** | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/elementor/v1/form-submissions` & `/export`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/elementor/v1/notes/users` & `-pro/.../get-license-status`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/elementor-one/v1/logs` & `/settings`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/cookiez/v1/settings/get-settings` & `/export-consent-logs`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/cookiez/v1/banner/geo`** | `200 OK` (`{"countryCode":null}`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/ea11y/v1/settings/*` & `/analytics/statistic`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/image-optimizer/v1/stats`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/angie/v1` Schema / `/angie/v1/token`** | Schema `200 OK` / Token `401 Unauthorized` | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/mcp/mcp-adapter-default-server` & `/wp-abilities/v1/abilities`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/elementor-mcp-composer/v1.0.19/mcp-settings`** | `403 Forbidden` (`invalid_nonce`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/contact-form-7/v1/contact-forms/2548`** | `403 Forbidden` (`wpcf7_forbidden`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **`/wp-json/yoast/v1/redirects/list` & `/wp-site-health/v1/...`** | `401 Unauthorized` (`Enforced`) | `Not Tested` | `Not Tested` | `Not Tested` |
| **Post-Auth CVE Risks (`CVE-2026-10821`, `11905`, `120850`, `66688`, `131743`, `1293`, `109889`)** | N/A | **Risk if Contributor account compromised** | **Risk of `.htaccess` RCE if Author+ & enabled** | **Risk of `CVE-2026-109889` path traversal** |
