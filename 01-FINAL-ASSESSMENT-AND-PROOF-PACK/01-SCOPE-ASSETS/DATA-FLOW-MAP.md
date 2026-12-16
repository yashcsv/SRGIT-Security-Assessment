# SRGIT V19 — Crown-Jewel & Data-Flow Map (`01-SCOPE-ASSETS/DATA-FLOW-MAP.md`)

> **Note (`1.md` §6.2 & §14):** Where server-side code/DB logs are unavailable (`BLK-04`, `BLK-07`), backend flows are labeled `INFERRED_STANDARD_WP` while external observable flows are labeled `CONFIRMED_OBSERVED`.

## 1. Provisional Crown Jewels (`AST-001..003`)

| Crown Jewel ID | Data / Asset Class | Business Impact if Compromised | Observed Ingress / Egress Vectors |
|---|---|---|---|
| `CJ-01` | Domain Ownership, Registrar & Authoritative OrderBox DNS (`srgit.com`) | Domain expiration (`2026-12-19`, **15 days left**), DNS hijack, traffic/mail interception | Registrar portal (unverified MFA), OrderBox DNS NS (`EVD-V19-001`, `002`) |
| `CJ-02` | WordPress Super-Admin / `admin` Credentials, Nonces, & `Application Passwords` | Full PHP execution via `Angie 1.1.19` `/angie/v1/super-admin/execute`, file deletion via `Image Optimizer`, `.htaccess` write | `wp-login.php`, `authorize-application.php`, `/wp-json/angie/v1/*`, `/mcp/*` (`EVD-016`, `EVD-V8-003`) |
| `CJ-03` | Corporate Email Identity & Client Trust (`@srgit.com`) | Exact-domain CEO/payment/sales spoofing & BEC | Broken SPF `PermError` + absent `_dmarc` (`EVD-V19-002`) |
| `CJ-04` | Lead / Enquiry PII (`text-406`, `email-187`, `tel-303`, `select-840`, `textarea-794`) | Customer lead leakage, GDPR/privacy exposure, spam overload | Contact Form 7 `wpcf7-f2548` on `/`, `/contact-us/`, `/about-us/`, `/services/`, `/portfolio/` (`EVD-010`, `015`) -> Elementor/CF7 DB storage (`INFERRED`) |
| `CJ-05` | Unpublished / Private / Password-Protected Posts & Site Integrity (`wp-config.php`, theme/CSS) | Confidential IP leak, defacement, Magecart/skimmer injection | Public Elementor CSS -> `studioux.in/mockupdesign/style.css`, `/wp-json/elementor/v1/post`, `/yoast/v1/get_head` (`EVD-016`, `018`, `V8-003`) |

## 2. End-to-End Data Flows (`R1` Observed vs. Internal Gaps)

1. **Public Enquiry Lead Flow (`BL-01` / `CJ-04`):** Visitor browser submits `POST /contact-us/#wpcf7-f2548-p9864-o1` (fields: name, email, tel, select, message; **0 CAPTCHA/Turnstile observed `EVD-V8-003`; 0 `<input type="file">`**) -> Apache + WP 7.1.5 + CF7 `6.1.7` -> mail relay + Elementor Form Submissions DB (`INFERRED` — staff export gated at `/wp-json/elementor/v1/form-submissions/export` returning `401` unauth `EVD-026`).
2. **Browser Page Render & Supply-Chain Flow (`AP-11` / `CJ-05`):** Browser loads `https://www.srgit.com/` (`301` from `https://srgit.com/`) with zero `CSP`/`HSTS`/`XCTO` -> fetches `41` local/CDN scripts (`0` SRI), `studioux.in/mockupdesign/style.css` (`200 LiteSpeed`), bare `https://unpkg.com/` (Chrome CORB alert), and `srgit.com` fonts (Chrome `8` CORS failures).
3. **Admin Control-Plane & Integration Flow (`AP-08` / `AP-09` / `CJ-02`):** Browser authenticates at `/wp-login.php` (`has_mfa_or_captcha_hint: false`) or exchanges credentials via `/wp-admin/authorize-application.php` (`302 Found`) -> unlocks `421` REST routes including `angie/v1/super-admin/{execute,read,list}`, `mcp/mcp-adapter-default-server`, `wp-abilities/v1/*`, `yoast/v1/redirects/settings` (`.htaccess` toggle).
4. **Outbound Mail Authentication Flow (`AP-02` / `CJ-03`):** Receiving MX queries OrderBox DNS for `srgit.com` TXT -> receives **two** `v=spf1` strings -> evaluates **RFC 7208 `PermError`** -> checks `_dmarc.srgit.com` -> receives negative SOA response (no reject/quarantine/aggregate telemetry policy).
