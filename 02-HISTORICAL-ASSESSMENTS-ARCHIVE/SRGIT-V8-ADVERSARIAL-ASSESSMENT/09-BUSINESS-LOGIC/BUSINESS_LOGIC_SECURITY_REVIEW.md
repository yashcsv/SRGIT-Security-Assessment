# Business Logic & Workflow Security Review (`09-BUSINESS-LOGIC/BUSINESS_LOGIC_SECURITY_REVIEW.md`)

> **SRGIT V8 §13 | OWASP:** WSTG-BUSL-01..09, ASVS V11.1  
> **Execution Status:** Client-facing workflows parsed from `EVD-018` & `EVD-026`. Live multi-step transaction/spam/rate-limit/mail-delivery validation (`R2`) is **`BLOCKED`** — neither a sandbox Contact Form 7 form nor an approved SRGIT test mailbox was supplied (production lead spam is prohibited by RoE).

---

## 1. Identified Customer-Facing & Operational Workflows

1. **Lead Generation & Client Inquiry Workflow (`Contact Form 7` `wpcf7-f2548` — `VULN-008`):**
   - Rendered across homepage (`action="/#wpcf7-f2548-p4203-o1"`), `/contact-us/` (`action="/contact-us/#wpcf7-f2548-p9864-o1"`), and service pages (`EVD-018` lines 335, 768).
   - Fields inspected: `text-406`, `email-187`, `tel-303`, `select-840`, `textarea-794`, plus hidden CF7 tracking inputs (`_wpcf7`, `_wpcf7_version`, `_wpcf7_locale`, `_wpcf7_unit_tag`, `_wpcf7_container_post`, `_wpcf7_posted_data_hash`).
   - **Verified Weakness:** Zero CAPTCHA, Turnstile, hCaptcha, or honeypot fields exist in rendered form DOM (`EVD-018`), and the corresponding REST submission route `/wp-json/contact-form-7/v1/contact-forms/(?P<id>\d+)/feedback` + `/refill` is public (`EVD-016`).
   - **Assessed Business Impact:** Automated lead-spam flooding to `contact@srgit.com` / sales CRM pipelines, mail-quota exhaustion on shared Liquid Web hosting, and potential nonpublic post metadata leakage if mail-tags are echoed back (`CVE-2026-120406`, `CF7 6.1.7 < 6.2.5`).
   - **Untested (`BLOCKED`):** Server-side IP throttling, duplicate suppression, and actual email header output remain untested (`no test mailbox`).

2. **Outbound Corporate Email Identity & Spoofing Trust (`VULN-001`, `EVD-027`):**
   - Duplicate `v=spf1` records (`PermError`) plus absent `_dmarc` allow unauthenticated spoofed emails impersonating `@srgit.com` (e.g., billing/invoice BEC targeting agency clients or staff). Live spoof delivery to a test inbox (`R2`) is **`BLOCKED`**.

3. **Consent Management & Analytics Tracking (`cookiez/v1` & `ea11y/v1`):**
   - `/wp-json/cookiez/v1/banner/geo` returns `200 OK`, while consent log exports and settings mutations return `401` (`EVD-026`). Webhook integrity (`/cookiez/v1/scan/webhook`) and banner state-tampering remain **`BLOCKED`**.

4. **Internal Editorial & AI Builder Lifecycle (`elementor/v1/*`, `angie/v1/*`, `elementor-one/v1/*`):**
   - Multi-role workflows (`Contributor` draft submission -> `Admin` preview/publish) intersect dangerously with Stored XSS flaws (`CVE-2026-1293`, `3427`, `104718`, `129012`, `66688`) and `CVE-2026-11905` (private draft password extraction).
   - **Untested (`BLOCKED`):** No `Contributor`/`Editor`/`Admin` workflow accounts provided (`R2`).
