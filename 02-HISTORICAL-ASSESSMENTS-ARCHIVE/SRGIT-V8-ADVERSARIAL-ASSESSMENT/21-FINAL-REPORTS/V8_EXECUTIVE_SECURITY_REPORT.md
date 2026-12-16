# SRGIT V8 Executive Security Report (`21-FINAL-REPORTS/V8_EXECUTIVE_SECURITY_REPORT.md`)

> **To:** Chief Executive Officer & Executive Leadership, SRGIT  
> **Assessment Date:** `2026-12-03` | **Engagement:** `ENG-SRGIT-V8`  
> **Authorized Scope:** External Read-Only Production Assessment (`https://srgit.com/`, `https://www.srgit.com/`, apex DNS `srgit.com` — `R1` only)  
> **Integrity Notice:** Every statement below reflects verified passive threat intelligence (`VirusTotal`, `Tavily`, `GitHub`), complete schema/surface evidence (`EVD-016`, `018`, `026`, `027`), and live `2026-12-03` `R1` runtime verification (`EVD-V8-001`–`EVD-V8-006`). Scripted probing halted immediately per Rules of Engagement when the hosting anti-bot gate triggered (`EVD-V8-006`). Untested `R2`, `R3`, internal, synthetic-corpus, and SIEM areas are explicitly marked `BLOCKED` or `OUT OF SCOPE` without fabrication.

---

## 1. Executive Objective & Verdict

**Current External Risk Posture: `MEDIUM-HIGH` (`High` Conditional / Chained Business Risk)**

SRGIT engaged this assessment to evaluate real-world security posture across public web/API assets, authentication/authorization boundaries, supply-chain dependencies, email trust, and detection resilience.

**What Is Working Well Today:**
- WordPress core runs **`7.1.5`** (patched against all `20` November 2026 core advisories).
- Web encryption rejects legacy **`TLSv1.0` / `TLSv1.1`** and negotiates **`TLSv1.3`** (`256`-bit) by default.
- Server policy blocks **`/xmlrpc.php`** (`403 Forbidden`), denies anonymous access (`401`/`403`/`404`) across all **`46`** probed administrative, AI, MCP, and form-lead REST endpoints, and activates a hosting-layer **anti-bot JavaScript gate** against automated sensitive-file scanning (`EVD-V8-006`).
- Zero active public File Upload widgets were observed across `54/54` crawled public pages (`EVD-026`), blocking anonymous zero-click exploitation of `Elementor Pro`'s critical upload flaw on those pages.

**Why Overall Risk Remains `MEDIUM-HIGH`:** Four converging weaknesses expose SRGIT to brand impersonation, client phishing, website compromise, and full-server takeover if an administrator session or password is breached or if an upload form is inadvertently published.

---

## 2. Critical Business Risks & Confirmed High-Priority Weaknesses

1. **Immediate Corporate Email Spoofing Vulnerability (`V8-FND-01`, `P0`):** `srgit.com`'s authoritative DNS publishes **two conflicting `v=spf1` records (`PermError`)** and **no DMARC policy** (`_dmarc` absent). External threat actors can spoof `@srgit.com` emails directly against clients and staff today with zero domain-policy rejection or spoofing telemetry.
2. **Critical & High-Severity Outdated Plugins (`V8-FND-02`, `03`, `04`, `07`, `08`, `09`, `10`, `12` + `V8-UNK-09`):**
   - **`Elementor Pro 4.2.1`** (`CVE-2026-32475`, CVSS `9.0 Critical` unauthenticated PHP upload -> RCE, `5` public PoCs / `2` weaponized): currently latent on crawled pages because `0/54` public URLs render a File Upload widget, **but publishing any single upload field creates instant anonymous site takeover until upgraded to `4.2.2+`**.
   - **`Max Mega Menu 3.10.6`** (`CVE-2026-134992`, CVSS `7.1`/`7.2 High` **Unauthenticated Stored XSS**, published `2026-11-27`) and **`Yoast SEO Premium 26.8`** (`CVE-2026-120413`, **active exploitation tracked in the wild by CrowdSec** disclosing private post metadata, plus `.htaccess` RCE `CVE-2026-10821` and XSS `1293`/`3427`).
   - Additional outdated plugins (`Elementor 4.2.3`, `Premium Addons 4.11.117`, `Image Optimizer 1.7.7`, `UAE 1.36.41`, `Contact Form 7 6.1.7`) plus newly discovered **`the-plus-addons-for-elementor-page-builder` (Free) & `theplus_elementor_addon` (Pro)** loaded on `/services/` with version-masking timestamps (`?ver=1796066535`, exact build unverified against `CVE-2026-116848`/`CVE-2025-46434`).
3. **Systemic Admin Concentration & AI Control-Plane Blast Radius (`V8-FND-05`, `06`, `13`, `14`, `P1`):**
   - A single disclosed **`admin`** username (leaked across `5` unauthenticated channels) pairs with `/wp-login.php` showing no visible pre-auth MFA/CAPTCHA, enabled persistent **Application Passwords**, zero browser security headers (`CSP`, `HSTS`, `XFO`, `XCTO`) on public pages, and **`Angie 1.1.19`** exposing REST PHP code execution (`/angie/v1/super-admin/execute`) and MCP tooling.
   - Because missing `CSP` and unauthenticated Stored XSS (`CVE-2026-134992`) expose admin browser sessions to script execution, any hijacked admin session or leaked password translates into **immediate arbitrary PHP execution** and access to stored Contact Form leads.
4. **Sibling Domain Security Flags & Unpinned Third-Party Assets (`V8-FND-11`, `P1`):** Live VirusTotal intelligence shows `www.srgit.com` and `srgit.com` are `0/92` clean, **while SRGIT-referenced `srgit.in` (`3 malicious / 2 suspicious`) and `ar.srgit.com` (`1 malicious`) carry active vendor detections**. Public HTML also loads unpinned external CSS from `studioux.in/mockupdesign/style.css` and a broken `<script src="https://unpkg.com/">` tag blocked by Chrome CORB.

---

## 3. Top 5 Executive Remediation Priorities

| Priority | Action | Business Impact Reduced |
|---|---|---|
| **`1 (Day 1–3)`** | Fix `srgit.com` DNS (**single** `v=spf1` record + `_dmarc` `p=quarantine` -> `p=reject` + DKIM + telemetry `rua=`) | Stops `@srgit.com` email spoofing, invoice fraud, & BEC phishing |
| **`2 (Day 1–7)`** | Upgrade **`elementor-pro >= 4.2.2`** & **`megamenu >= 3.10.11`** (`Pro` check); audit `wp-content/uploads/` for rogue `.php` | Eliminates latent Critical (`9.0`) RCE & High (`7.1`/`7.2`) unauthenticated XSS |
| **`3 (Day 1–7)`** | Enforce **Admin 2FA**, **disable `Application Passwords`**, replace public `admin` username, and **disable `Angie` Super Admin / MCP REST tools** in production | Eliminates single-step API PHP takeover path if admin credentials or browser sessions are compromised |
| **`4 (Day 7–30)`** | Patch **`yoast-seo-premium >= 28.9`**, **`elementor >= 4.3.6`**, **`premium-addons >= 4.11.120`**, **`image-optimization >= 1.7.8`**, **`ultimate-elementor >= 1.45.2.1`**, **`cf7 >= 6.2.5`**; verify/update **The Plus Addons (`Free` & `Pro > 6.5.3`)**; add CF7 Turnstile; clean `srgit.in` & `ar.srgit.com`; remove `studioux.in`/`unpkg.com` | Closes active Yoast exploits (`CVE-2026-120413`), unverified Plus Addons risk, lead-form spam, and external supply-chain drift |
| **`5 (Day 30–60)`** | Harden CORS origin allowlisting, deploy `HSTS`/`XCTO`/`XFO`/phased `CSP` + SRI, restrict `readme.html`/`license.txt`/`readme.txt`/cPanel TLS SAN separation, and enable WAF/SIEM audit alerts | Prevents downgrade/clickjacking/reconnaissance and provides incident visibility |

---

## 4. Assessment Limitations & Management Decisions Required

- **Assessment Boundaries:** Only external unauthenticated read-only production testing (`R1`) was authorized. Authenticated multi-role permission matrices (`R2`), destructive/staging PoCs and backup/restore verification (`R3`), internal networks, hosting OS/cPanel, cloud IAM, synthetic data-corpus exposure counts, and SIEM alert verification remain **untested (`BLOCKED` or `OUT OF SCOPE`)**. Additionally, scripted checking of `131` lower-priority static `GET` endpoints halted politely when the hosting anti-bot gate triggered (`EVD-V8-006`).
- **Executive Decisions Required From SRGIT Leadership:**
  1. **Staging (`R3`) & Multi-Role Test Account Approval:** Authorize an isolated staging replica, `Subscriber`–`Administrator` test accounts, synthetic records, and a test mailbox so `CVE-2026-11905`, `.htaccess` RCE controls, CF7 spam/spoof tests, and backup RTO/RPO can be empirically validated.
  2. **Sibling Domain Scope (`srgit.in`, `ar.srgit.com`, `su.srgit.com`):** Confirm in writing whether `srgit.in` (`3 mal / 2 susp`) and `ar.srgit.com` (`1 mal`) should undergo dedicated incident triage and cleanup under formal scope authorization.
  3. **Production AI Governance Decision:** Decide whether Elementor `Angie` Super Admin / MCP remote management should be permanently disabled on public production websites and restricted solely to isolated staging/admin maintenance windows.
  4. **Allowlisted Retest Window & Telemetry Access:** Provide SIEM/WAF/WordPress audit log access and runner IP allowlisting during a scheduled retest window after `REM-01`–`REM-09` deployment.
