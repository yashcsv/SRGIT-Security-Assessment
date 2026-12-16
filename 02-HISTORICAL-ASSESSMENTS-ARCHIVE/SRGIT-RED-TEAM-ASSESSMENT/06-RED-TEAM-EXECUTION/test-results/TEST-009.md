# Test Execution Result — `TEST-009` (`ATTACK-006`)

- **Asset:** `https://www.srgit.com/` (`AST-002`)
- **Timestamp:** `2026-12-02T10:07:46Z` / `2026-12-02T15:37:46+05:30`
- **Method:** Passive/read-only DOM audit across all 30 pages/posts in `EVD-022` (plus 15 posts in `EVD-024`) and inspection of draft-named URLs listed in `page-sitemap.xml`. Strictly zero `POST` requests sent to production lead forms per RoE.
- **Observed Results (`EVD-014-page-sitemap.xml`, `EVD-018`, `EVD-022`):**
  1. **Unprotected Contact Form 7 Instances:** CF7 (`wpcf7-f2548`) is embedded across **22 published pages** (including homepage `/`, `/about-us/`, `/services/`, `/portfolio/`, `/contact-us/`, `/home-2-2/`), with `has_captcha_or_honeypot: false` across all 22 instances (no Cloudflare Turnstile, reCAPTCHA, or quiz/honeypot field in markup).
  2. **Published Draft / Alternate Revision Pages:** Three staging/draft-named pages remain publicly accessible (`HTTP 200 OK`) and indexed in `page-sitemap.xml`: `/home-page-changes/`, `/home-changes/`, and `/home-2-2/` (`EVD-022`).
- **Conclusion:** **CONFIRMED GAP (`STRONG` DOM evidence).** Missing bot challenge exposes lead inbox and mail relay to automated form abuse; leftover alternate homepages fragment attack surface and maintain external `studioux.in` CSS imports.
