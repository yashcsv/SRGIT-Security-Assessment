# SRGIT V11 — Initial Access & Application Security (`V11_INITIAL_ACCESS_AND_APPLICATION_SECURITY.md`)

> **Mandate (`SRGIT V11 §3 Phase 2 & §10`):** Maps every realistic external entry-point candidate, exact preconditions, existing mitigations, validation status, and confidence level (`CONFIRMED` / `CORROBORATED` / `UNVERIFIED` / `NOT TESTED`).

---

## 1. Prioritized Initial-Access Candidate Matrix

| ID | Entry-Point Mechanism | Asset | Preconditions & Auth | Existing Mitigations | Validation Status & Confidence | Proof Reference |
|---|---|---|---|---|---|---|
| `IA-01` | **Direct `@srgit.com` Spoofing / Credential-Harvest Phishing** (Duplicate `v=spf1` `PermError` + missing `_dmarc`) | `srgit.com` mail trust | None (`Unauthenticated` external attacker) | Receiver-side heuristic spam filters only; zero DMARC policy rejection | **`CONFIRMED`** (`DNS`) / **`NOT TESTED`** (`Mail Receipt`) \| `High` | `EVD-027`, `EVD-V8-004` |
| `IA-02` | **Unauthenticated Stored XSS** via `Max Mega Menu 3.10.6` (`CVE-2026-134992`, CVSS `7.1`/`7.2`) | `www.srgit.com` menu / frontend-to-admin DOM | Unauthenticated input + authenticated Admin viewing poisoned element (`PR:N/UI:R/S:C`); zero `CSP` fails to restrict inline scripts | Payload exploitability untested on production; no File-specific WAF rule seen | **`CORROBORATED`** (`Version` `E2`; PoC **`NOT TESTED`** in `R3`) \| `High` | `EVD-010-home.html`, `EVD-V8-002` |
| `IA-03` | **Conditional Unauthenticated File Upload -> PHP RCE** via `Elementor Pro 4.2.1` (`CVE-2026-32475`, CVSS `9.0`) | `www.srgit.com` Elementor Forms | **Requires a published File Upload form widget** (`admin-ajax.php`) | **`0 / 54` crawled public URLs contain a File Upload widget** & `/uploads/elementor/forms/` `404` (`EVD-022`, `026`) | **`CORROBORATED`** *(Latent Version Confirmed; Public Upload Vector Currently Absent on Sampled Surface)* \| `High` | `EVD-010`, `022`, `026`, `EVD-V8-002` |
| `IA-04` | **Password / Brute-Force / Stuffing vs Admin & Control Planes** (`/wp-login.php`, M365 `contact@srgit.com`, `cpanel.srgit.com`) | Login perimeters | Leaked `admin` username (`5` vectors), `has_mfa_or_captcha_hint: false` (`EVD-V8-003`) | Hosting/cPanel throttling threshold & post-password MFA unknown (`R2` blocked); `/xmlrpc.php` blocked (`403`) | **`CONFIRMED`** (`No Pre-Auth Barrier` + User Leak) / **`NOT TESTED`** (`Lockout`) \| `High` | `EVD-019`, `026`, `EVD-V8-003`, `006` |
| `IA-05` | **Unauthenticated Metadata / SEO Content Disclosure** via `Yoast SEO Premium 26.8` `/yoast/v1/get_head` (`CVE-2026-120413`, active in wild) | `www.srgit.com` REST API | Known/enumerated private post URL; `/yoast/v1/get_head` returns `200 OK` (`EVD-V8-003`) | Does not grant write/RCE alone; aids reconnaissance/social engineering | **`CORROBORATED`** (`Version + Live Route 200`; Private Draft **`NOT TESTED`**) \| `High` | `EVD-018`, `EVD-V8-002`, `003` |
| `IA-06` | **Unverified *The Plus Addons* (`Free` + `Pro`) Entrypoints** (`?ver=1796066535` on `/services/`) | `www.srgit.com/services/` | Dependent on installed build (`<= 5.2.8` unauth LFI; `<= 6.5.3` XSS; `< 6.3.7` auth bypass) | Build obscured by performance timestamp; `readme.txt` gated (`EVD-V8-006`) | **`UNVERIFIED`** (`Active Dual Plugins Confirmed; Version Missing`) \| `Medium` | `EVD-015-services.html`, `EVD-V8-006` |
| `IA-07` | **Client-Side Supply-Chain Injection & Tabnabbing** (`studioux.in` CSS `@import`, `unpkg.com` tag, `0/41` SRI, `17/17` `_blank` missing `noopener`) | Visitor & Admin browsers | Compromise of `studioux.in` or CDN origin; bare `unpkg.com` currently blocked by Chrome CORB (`EVD-V8-003`) | Chrome CORB blocks bare HTML from `unpkg.com`; modern browsers default `noopener` | **`CONFIRMED`** (`DOM/Header Hygiene Gap`) \| `High` | `EVD-010`, `EVD-V8-001`, `003` |
| `IA-08` | **Lead-Form Spam & Mail Abuse (`CF7 #2548`)** | `/wp-json/contact-form-7/v1/.../feedback` | Unauthenticated HTTP `POST`; zero CAPTCHA/Turnstile in DOM (`EVD-V8-003`) | Server-side spam throttle unverified (`R2` prohibition on polluting prod mail) | **`CONFIRMED`** (`No Client CAPTCHA`) / **`NOT TESTED`** (`Rate Limit`) \| `Medium` | `EVD-018`, `EVD-V8-003` |

---

## 2. Client-Side & HTTP Security Controls Summary

- **Public Pages (`/`, `/contact-us/`, `54`-route crawl):** `0` security headers (`HSTS`, `CSP`, `XFO`, `XCTO`, `Referrer-Policy`, `Permissions-Policy` absent in `EVD-026`, `EVD-V8-003`), `0/41` scripts use SRI, `8` browser font CORS errors (`srgit.com` -> `www.srgit.com`).
- **Search Input Escaping (`EVD-023`):** `/?s=SRGITAUDIT7391%22test%27` confirmed HTML output-encoded cleanly (Reflected XSS negative on main search query).
- **TLS Posture (`EVD-V8-006`):** `TLSv1.3` / `TLSv1.2` enforced cleanly; `TLSv1.0` & `TLSv1.1` rejected (`SSLError: [SSL: NO_CIPHERS_AVAILABLE]`).
