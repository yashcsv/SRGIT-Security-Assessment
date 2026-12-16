# Final V2 Executive Security Report — SRGIT (`FINAL_EXECUTIVE_SECURITY_REPORT.md`)

**Prepared For:** Chief Executive Officer & Senior Leadership, SRGIT  
**Scope Assessed:** `https://srgit.com/`, `https://www.srgit.com/`, and `srgit.com` Domain (`Mode A` Review + `Mode B` Safe Production Validation)  
**Assessment Date:** `2026-12-02` (`22:25`–`22:50 IST` V2 Verification Cycle; preserving V1 baseline)

---

## 1. Executive Bottom Line

This second-pass, adversarial security review challenged every earlier V1 conclusion, tested dozens of previously unexamined WordPress authentication, API, cookie, feed, media, and archive endpoints safely, and stripped away overstated technical scores:

- **Immediate Active Site Compromise Risk Today:** **Low / Not Confirmed (`0` Active Critical Public Exploits).** Expanding inspection across **all `54 / 54` public pages, blog posts, category archives, and author pages** (`EVD-022`, `024`, `026`) verified that `Elementor Pro 4.2.1`'s file-upload exploit (`CVE-2026-32475`) has **no active upload form live today**, and **20 tested sensitive backend API routes properly blocked unauthenticated access (`401`/`403`/`404`)**.
- **However, Business & Operational Exposure Remains Elevated (`2` `P0` Actions & `5` `P1` Workstreams):**
  1. **Client & Brand Impersonation via Broken Email Controls (`VULN-001` — `P0`):** Direct inspection of authoritative OrderBox nameservers (`EVD-027`) confirmed duplicate SPF records (`PermError`) and no DMARC policy, allowing spoofed `@srgit.com` emails to reach external recipients without rejection.
  2. **Stalled Commercial Licensing & Unpatched Plugins (`VULN-002` `P0`, `VULN-003` + `NEW-V2-001` `P1`):** Alongside `Elementor Pro 4.2.1` (`P0` before any future form update), V2 discovered **`Image Optimizer 1.7.7`** (`CVE-2026-109889` Admin+ file deletion <= `1.7.7`, fixed `1.7.8`) and stale **`Max Mega Menu Pro 2.4.2`** (`Apr 2025`), bringing total lagging plugins to **8** (`Max Mega Menu`, `Max Mega Menu Pro`, `Elementor`, `Elementor Pro`, `Premium Addons`, `Yoast SEO Premium`, `Ultimate Addons`, `Contact Form 7`, `Image Optimizer`).
  3. **Confirmed SRGIT Ownership of VirusTotal-Flagged `srgit.in` (`VULN-005` + `NEW-V2-005` — `P1`):** Passive NIXI `.in` registry records (`EVD-027b`) proved **SRGIT itself owns `srgit.in`** (`SunRise Group of International Technology`, exp `2027-02-18`), which currently carries **`3` malicious / `2` suspicious** VirusTotal alerts (`2026-11-26`) and shares VPS IP `91.232.125.62` with `studioux.in` while `www.srgit.com/robots.txt` still directs search engines to `srgit.in`.
  4. **Expanded Admin Account & Login Exposure (`VULN-004` + `NEW-V2-002` + `NEW-V2-003` — `P1`):** Only one public account (`admin`) exists and leaks across **5 channels** (including newly found `oEmbed` and RSS `/feed/`), while `/wp-login.php` shows no client-side MFA/CAPTCHA hooks and WordPress `Application Passwords` remains enabled.

---

## 2. Updated Leadership Priority Action Plan (`P0`–`P3`)

| Priority | Action Needed | Why It Matters to SRGIT | Target Owner |
|---|---|---|---|
| **`P0` (24–48h)** | Merge `srgit.com` DNS SPF into 1 valid record + publish DMARC (`p=quarantine` -> `p=reject`); renew/update **Elementor Pro (`>= 4.2.2` / `4.3.x+`)** & block PHP in `/wp-content/uploads/`. | Stops client/partner invoice spoofing and eliminates critical RCE risk before any future site form edit. | IT/DNS Admin & WP Admin |
| **`P1` (7 Days)** | Update all **8 lagging plugins** (including newly caught `Image Optimizer >= 1.7.8` & `Max Mega Menu Pro`); verify `CookieYes >= 3.5.8` internally; retire `admin` + enable **2FA/MFA** + disable `Application Passwords`; deploy MU-plugin closing all **5** enumeration leaks; clean `robots.txt` / `studioux.in` CSS / `unpkg.com` / `srgit.in` refs & add Turnstile CAPTCHA on CF7 forms; **audit & clean `srgit.in` separately**. | Closes known 2026 XSS/auth gaps, eliminates brute-force & lead spam, and removes enterprise trust alerts caused by VT-flagged `srgit.in`. | WP Admin, Web Dev & Domain Owner |
| **`P2` (14–30 Days)** | Deploy front-end Apache security headers (`HSTS`, `CSP`, `XFO`, `XCTO`, `Referrer-Policy`) and restrict REST CORS allowlisting (blocking `Origin: null` & untrusted `OPTIONS`/`401` headers). | Brings external HTTP posture in line with OWASP ASVS v5.0 & client vendor-security questionnaires. | DevOps / WP Dev |
| **`P3` (30–60 Days)** | Unpublish leftover `/home-*` drafts; deny static `readme.*`/`license.txt`/`wp-links-opml.php`/HTTP `wp-cron.php`; deactivate unused AI/MCP plugins; publish `security.txt` & DNS `CAA`. | Minimizes attack surface and administrative maintenance overhead. | WP Admin & IT |

---

## 3. Scope, Independence & Unverified Boundaries

This engagement adhered strictly to authorized production black-box limits (`Mode A` + read-only `Mode B`). **Post-authentication roles, live XSS/plugin trigger behavior, internal MFA enforcement, real mailbox DMARC delivery, and out-of-scope domains (`srgit.in`, `ar.srgit.com`, `su.srgit.com`, `cpanel.*`) were NOT probed**, and are clearly scoped in [INDEPENDENT_RETEST_PLAN.md](INDEPENDENT_RETEST_PLAN.md) if SRGIT authorizes a follow-up **Mode C** staging & retest verification cycle.
