# Test Execution Result — `TEST-004` (`ATTACK-008`)

- **Asset:** `https://srgit.com/` (`AST-001`) & `https://www.srgit.com/` (`AST-002`)
- **Timestamp:** `2026-12-02T10:07:46Z` through `2026-12-02T10:13:18Z`
- **Method:** OpenSSL TLS handshake probe (`EVD-004`), single-hop HTTP/HTTPS redirect header audit (`EVD-005`, `EVD-024`), and response security header inspection across all 45 sitemap URLs (`EVD-022`, `EVD-024`) vs `/wp-login.php` (`EVD-023`).
- **Observed Results:**
  1. **TLS Controls Verified (`EVD-004`):** TLS 1.0 and TLS 1.1 rejected with `TLSV1_ALERT_PROTOCOL_VERSION`; TLS 1.2 (`ECDHE-RSA-AES256-GCM-SHA384`) and TLS 1.3 (`TLS_AES_256_GCM_SHA384`) negotiated cleanly with Let's Encrypt `YR1` certificate valid through `Jan 30 08:05:15 2027 GMT`.
  2. **Redirect & HSTS Gap (`EVD-005`, `EVD-024`):** `http://srgit.com/`, `http://www.srgit.com/`, and `https://srgit.com/` all issue `301 Moved Permanently` to `https://www.srgit.com/`, with **no** `Strict-Transport-Security` header emitted on HTTPS responses.
  3. **Public Security Headers Missing (`EVD-022`, `EVD-024`):** On **45 / 45** audited public HTML pages, none of `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `COOP`, `COEP`, or `CORP` are returned.
  4. **Login Framing Control Active (`EVD-023`):** `/wp-login.php` explicitly enforces `X-Frame-Options: SAMEORIGIN`, `Content-Security-Policy: frame-ancestors 'self';`, and `Referrer-Policy: strict-origin-when-cross-origin`.
- **Conclusion:** **CONFIRMED WEAKNESS on Front-End Headers & HSTS (`STRONG` evidence); TLS 1.2/1.3 & `wp-login.php` Framing Controls Confirmed Effective.** Public marketing/form pages remain frameable cross-origin and lack CSP/HSTS/XCTO defense-in-depth.
