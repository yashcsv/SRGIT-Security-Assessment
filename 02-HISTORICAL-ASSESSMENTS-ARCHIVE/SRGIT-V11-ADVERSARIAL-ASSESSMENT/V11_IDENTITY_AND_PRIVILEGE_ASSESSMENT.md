# SRGIT V11 — Identity & Privilege Boundary Assessment (`V11_IDENTITY_AND_PRIVILEGE_ASSESSMENT.md`)

> **Mandate (`SRGIT V11 §3 Phase 4 & §10`):** Evaluates identity architecture across WordPress (`www.srgit.com`), overlapping cloud/email identity planes (`Google Workspace`, `Microsoft 365 Entra ID`, `Titan Email`, `cPanel`), authentication controls, `Application Passwords`, and multi-role separation boundaries.

---

## 1. Confirmed Identity Architecture & Overlapping Control Planes

| Identity Plane | Empirical Evidence (`EVD-007`, `019`, `026`, `EVD-V8-003..006`) | Observed Weaknesses & Privilege Implications | Status |
|---|---|---|---|
| **WordPress Login (`/wp-login.php`)** | `200 OK`, `has_mfa_or_captcha_hint: false`, inputs `log`, `pwd`, `rememberme`, `wp-submit`, `redirect_to`, `testcookie` (`wordpress_test_cookie` `Secure; HttpOnly`, no explicit `SameSite`) | Publicly exposed without pre-auth MFA or anti-automation CAPTCHA; pairs with `/?action=lostpassword` (`200 OK`, `4,144` B `EVD-023`) | **`CONFIRMED`** |
| **Sole Disclosed Admin Identity (`admin`)** | Leaked across **5** channels: `wp/v2/users`, `/author/admin/` (`/?author=2` `404`), `/author-sitemap.xml`, `oEmbed`, RSS `/feed/` (`user_count=1`, `"url":"https://srgit.in"`, Gravatar SHA-256) | Zero role separation visible in public author metadata (`id: 1` `admin` handles everything); exposes Gravatar email hash for external correlation | **`CONFIRMED`** |
| **Persistent `Application Passwords`** | `/wp-json/` advertises `authorization` endpoint; `GET /wp-admin/authorize-application.php` -> `302` -> `/wp-login.php` (`EVD-026`) | Generates `Basic Auth` REST credentials bypassing browser cookies, `X-WP-Nonce`, and future login-form MFA -> direct access to `angie/v1/super-admin/execute` | **`CONFIRMED`** |
| **Microsoft 365 (`Entra ID` Managed)** | DNS TXT `MS=B8A0B9F60C510CC730CD9CD921767C01999E6692` (`EVD-V8-004`) + `login.microsoftonline.com/getuserrealm.srf?login=contact@srgit.com` -> `{"State":4,"NameSpaceType":"Managed","DomainName":"srgit.com"}` (`EVD-019`) | Active M365 tenant exists alongside Google MX (`aspmx.l.google.com`) and Titan SPF (`spf.titan.email`), increasing identity sprawl & spoofing risk without DMARC | **`CONFIRMED`** *(External)* |
| **Hosting Control Plane (`cpanel.srgit.com` / `webmail.srgit.com`)** | Both resolve to `69.167.168.8` (`EVD-007`) and share the exact X.509 certificate (`9` SANs, `CN=webmail.srgit.com`, `EVD-V8-006`) | Control-plane compromise bypasses all WordPress plugin/theme protections directly at filesystem & MySQL level | **`CONFIRMED`** *(Surface)* / **`NOT TESTED`** *(Auth)* |

---

## 2. Role-vs-Privilege Validation Matrix (`Anonymous` Verified vs `R2` Blocked)

| Role | Live Verification Coverage | Known Privilege / CVE Boundary Gaps | Classification |
|---|---|---|---|
| **Anonymous (`Unauthenticated`)** | **`54` live Chrome REST/path probes (`EVD-V8-003`) + `20` in `EVD-026`:** `46` sensitive routes (`angie/v1/super-admin/*`, `mcp`, `wp-abilities`, `elementor/v1/*`, SSRF routes, `form-submissions/export`, `users/1/application-passwords`) return `401`/`403`/`404`. `/xmlrpc.php` returns `403`. | Leaks `admin` user (`5` vectors), `elementor_snippet` ID `16688`, `search` internal template ID `12915`, `yoast/v1/get_head` (`CVE-2026-120413`), `MegaMenu 3.10.6` XSS (`CVE-2026-134992`), latent `Elementor Pro 4.2.1` RCE (`CVE-2026-32475`). | **`CONFIRMED`** *(Boundaries)* / **`CORROBORATED`** *(CVEs)* |
| **Subscriber** | Zero test credentials supplied (`R2` blocked) | Version-matched `Premium Addons 4.11.117` (`CVE-2026-131766`) & potentially `The Plus Addons Pro` (`CVE-2025-46434 < 6.3.7`); permission callbacks on `angie`, `mcp`, `wp-abilities`, `ea11y`, `cookiez` unverified. | **`NOT TESTED`** *(CVEs `CORROBORATED`/`UNVERIFIED`)* |
| **Contributor** | Zero test credentials supplied (`R2` blocked) | Version-matched `Elementor 4.2.3` (`CVE-2026-11905`: private draft/`post_password` dump via `/elementor/v1/post`), Stored XSS (`109883`, `104718`, `120850`, `Yoast 1293/3427`, `UAE 66688`, `Premium Addons 131743/129012`, `Plus Addons`) -> Admin session hijack. | **`NOT TESTED`** *(CVEs `CORROBORATED`)* |
| **Author** | Zero test credentials supplied (`R2` blocked) | Version-matched `Yoast SEO Premium 26.8` (`CVE-2026-10821`: `.htaccess` RCE via `/yoast/v1/redirects`). | **`NOT TESTED`** *(CVE `CORROBORATED`)* |
| **Editor / Administrator** | Zero test credentials supplied (`R2` blocked); MFA enforcement, lockout thresholds, session TTL, logout server-side invalidation, and `redirect_to` open-redirect unverified | Single `admin` role + `Angie 1.1.19` PHP RCE (`execute` / `read`) + `Image Optimizer 1.7.7` (`CVE-2026-109889` arbitrary file delete) + `ea11y_unfiltered_files_upload` setting -> total takeover blast radius. | **`NOT TESTED`** |
