# Web Application Security Review (`07-WEB-APPLICATION/WEB_APPLICATION_SECURITY_REVIEW.md`)

> **SRGIT V8 §11 | OWASP:** WSTG-CONF-07, WSTG-CLNT-01..13, WSTG-INPV-01/02  
> **ASVS:** V5.3, V14.4, V14.5  
> **Execution Status:** Evaluated from `EVD-018` HTML/DOM audit, `EVD-026` HTTP header checks (`56` checks), **live Chrome DevTools (`EVD-V8-003`)**, **`curl.exe` (`EVD-V8-005`)**, and **live TLS/exposure checks (`EVD-V8-006`)**. Active staging XSS PoCs remain `BLOCKED` (`no R3 staging`).

---

## 1. Public Security Headers & Transport Hygiene (`EVD-026`)

| Security Control / Header | Public Pages (`/`, `/contact-us/`, `9` Archives) | Login Surface (`/wp-login.php`, `lostpassword`) | Assessment Impact |
|---|---|---|---|
| `Strict-Transport-Security` (`HSTS`) | **Absent** (`present_sec_headers: {}`) | **Absent** | Permits initial HTTP downgrade / SSL-stripping before canonical `301` redirect |
| `Content-Security-Policy` (`CSP`) | **Absent** | `frame-ancestors 'self';` only | Zero XSS script-execution containment or external stylesheet/script allowlisting (`studioux.in`, `unpkg.com`) |
| `X-Frame-Options` | **Absent** | `SAMEORIGIN` | Public pages embeddable in cross-origin iframes (clickjacking risk on forms/widgets) |
| `X-Content-Type-Options` | **Absent** | **Absent** | MIME-type sniffing unblocked on static/upload responses |
| `Referrer-Policy` | **Absent** | `strict-origin-when-cross-origin` | Potential full URL leakage to third-party domains on outbound clicks |
| `Permissions-Policy` | **Absent** | **Absent** | Browser feature permissions unrestricted |
| `Cache-Control` (Public HTML) | Empty (`""`) on sampled pages | `no-cache, must-revalidate, max-age=0, no-store, private` | Auth pages properly prevent caching; public pages rely on default caching |
| Subresource Integrity (`SRI`) | **`0 / 41` live DOM scripts have SRI** (`EVD-V8-003`) | Untested | Compromised CDN (`jsdelivr`, `unpkg`, `studioux.in`) executes arbitrary client JS/CSS |
| **TLS Protocol & Cipher Hygiene (`EVD-V8-006`)** | **`TLSv1.3` default + `TLSv1.2` (`256`-bit); `TLSv1.0/1.1` rejected** | Shared (`webmail`/`cpanel`/`www` in `9` SANs) | Legacy TLS downgrade blocked cleanly (`POSITIVE`); however cPanel control-plane hostnames share the web cert (`CN=webmail.srgit.com`) |

---

## 2. Client-Side & DOM Exposure Findings (`EVD-018`)

1. **Unpinned Third-Party CSS (`https://studioux.in/mockupdesign/style.css`):** Loaded on homepage HTML (`EVD-018` line 37) without CSP or SRI. Even though `studioux.in` is `0/92` clean on VT (`EVD-V8-001`), the exact stylesheet URL had no VT report (`404 Unknown`) and represents an external visual/CSS-injection/tracking supply-chain dependency.
2. **Broken Bare `<script src="https://unpkg.com">` (`EVD-018` lines 328, 761, 2526):** Rendered on homepage, `contact-us`, and blog pages without a pinned package path, integrity hash, or `crossorigin` attribute.
3. **`target="_blank"` Without `rel="noopener"` (`EVD-018` lines 488–489, 2616–2617):** Observed on `13/13` blank links on homepage and `4/4` on sampled blog post (minor legacy reverse-tabnabbing hygiene issue).
4. **Search (`/?s=`) & Archive Inputs:** Prior `EVD-023` confirmed WordPress core safely HTML-escapes `/?s=` search queries, and `0/9` archive pages inject Elementor upload forms (`EVD-026` lines 659–759).
5. **Live Browser Runtime Verification (`EVD-V8-003`, `2026-12-03T14:08–13+05:30`):** Chrome DevTools verified `41` active DOM scripts with `0` SRI, `8` browser console CORS errors loading `https://srgit.com/wp-content/uploads/elementor/google-fonts/fonts/*.woff2` from `https://www.srgit.com/`, `1` CORB block against bare `https://unpkg.com/`, `studioux.in/mockupdesign/style.css` returning `200` (`LiteSpeed`), `17 / 17` `_blank` links missing `noopener`, `window.angiePlugin` `1.1.19` live, and `0` console CSP violation events (because `CSP` is absent). Active XSS payload injection remains `BLOCKED` (`R3` staging required).
