# Executive Red Team Security Assessment Report — SRGIT (`https://srgit.com/`)

**Prepared For:** Chief Executive Officer & Leadership Team, SRGIT (SunRise Group of International Technology)  
**Target Assessed:** `https://srgit.com/` (canonical `https://www.srgit.com/`) and `srgit.com` DNS/Email Domain  
**Assessment Date:** `2026-12-02` (`14:50`–`15:55 IST` / `09:20`–`10:25 UTC`)  
**Assessment Perspective:** External Unauthenticated Black-Box Red Team Assessment  

---

## 1. Executive Summary

At the direct authorization of SRGIT's Chief Executive Officer, an independent external black-box Red Team assessment was conducted against SRGIT's primary corporate website (`https://srgit.com/`) and public domain infrastructure (`srgit.com`).

**Overall Risk Posture: ELEVATED (High Priority Actions Required Within 24–48 Hours).**  
While no active critical remote code execution exploit is exposed on public pages today—and SRGIT has maintained a current WordPress core (`7.1.5`), strong TLS `1.2`/`1.3` encryption, disabled XML-RPC, and disabled public registration—**two high-risk exposures and multiple outdated plugins create immediate business and operational risk:**

1. **Anyone on the internet can forge official emails appearing to come from `@srgit.com` (`VULN-001`, High — CVSS 4.0 `7.8`):** `srgit.com` publishes two conflicting SPF records (causing automatic `PermError` validation failures under internet standards) and has **no DMARC policy**. Fraudsters can impersonate `contact@srgit.com`, `payment@srgit.com`, or SRGIT executives in client invoicing scams and staff phishing.
2. **Critical-rated plugin `Elementor Pro 4.2.1` is frozen behind a known actively exploited vulnerability (`VULN-002`, Effective High — CVSS 4.0 `7.5`, Upstream `9.3` Critical):** Free Elementor updated to `4.2.3`, while commercial `Elementor Pro` remained stuck on `4.2.1` (`CVE-2026-32475`, fixed `4.2.2`). Auditing **100% of all 45 published website pages and blog posts** proved no Elementor File Upload form is active today, preventing immediate unauthenticated server compromise—yet adding one upload form before updating would immediately expose the server.
3. **Six additional installed WordPress plugins carry known 2026 vulnerabilities (`VULN-003`, `P1` High Remediation Priority):** Including `Max Mega Menu 3.10.5/3.10.6` (`CVE-2026-134992` Unauthenticated Stored XSS), `Elementor 4.2.3` (`CVE-2026-109884` Reflected XSS reported exploited), `Premium Addons 4.11.117`, `Yoast SEO Premium 26.8`, `Ultimate Addons 1.36.41`, and `Contact Form 7 6.1.7`.
4. **Client-side external dependencies and a VirusTotal-flagged sibling domain reference (`VULN-005`, Medium — `5.1`):** All 45 pages embed an unpinned `<script src="https://unpkg.com">` tag; three homepage variants load CSS from external domain `studioux.in`; and `robots.txt` and live pages still reference `https://srgit.in`, which is currently flagged by **3 security vendors as malicious and 2 as suspicious** in VirusTotal (`2026-11-26`).

Resolving the top `P0`/`P1` items requires **configuration and plugin updates** rather than major engineering rewrites and will immediately strengthen both SRGIT's resilience and client trust.

---

## 2. Engagement Objective

The objective of this assessment was to evaluate SRGIT's external digital footprint from the perspective of a real-world unauthenticated internet attacker—identifying exposed entry points, verifying technical weaknesses safely without disrupting production operations, modeling realistic business-harm scenarios, and providing developer-ready fixes and verification steps.

---

## 3. Authorization Context

This assessment was **explicitly authorized and initiated by the CEO of SRGIT** (`00-ENGAGEMENT/authorization.md`) strictly for external black-box testing within non-destructive Rules of Engagement (`00-ENGAGEMENT/rules-of-engagement.md`): zero Denial-of-Service floods, zero password brute-forcing, zero production contact-form spam/CRM pollution, zero testing of third-party SaaS/CDN infrastructure or co-hosted shared server neighbors, and zero circumvention of anti-bot gates.

---

## 4. Assessment Scope

- **Confirmed In-Scope Targets (`IN_SCOPE_CONFIRMED`):**
  - `https://srgit.com/` (`AST-001`) and canonical `https://www.srgit.com/` (`AST-002`)
  - `srgit.com` DNS zone & email authentication posture (`AST-003`)
- **Related Assets Requiring Owner Scope Confirmation (`DISCOVERED_UNVERIFIED` — passive OSINT only, no active probing):**
  - Shared/cPanel service hosts (`cpanel.srgit.com`, `webmail.srgit.com`, `webdisk.srgit.com`, `autoconfig.srgit.com`, `autodiscover.srgit.com`, `cpcalendars.srgit.com`, `cpcontacts.srgit.com`)
  - Separate server subdomains `ar.srgit.com` (`45.81.23.22`) and `su.srgit.com` (`45.81.23.33`)
  - Sibling/legacy domain `srgit.in` (`91.232.125.62`) referenced in `www.srgit.com` metadata
- **Third-Party Providers & Co-Hosted Tenants (`THIRD_PARTY_EXCLUDED` / `OUT_OF_SCOPE_CONFIRMED`):**
  - Google Workspace, Microsoft 365 Entra Tenant, Titan Email, `studioux.in`, `unpkg.com`, `cdn.jsdelivr.net`, `fonts.googleapis.com`, and neighbor sites co-hosted on `69.167.168.8`.

---

## 5. Black-Box Testing Methodology

The assessment followed a structured 10-layer red-team methodology aligned with **OWASP Top 10:2025**, **OWASP ASVS v5.0.0**, **OWASP WSTG v4.2**, **OWASP API Security 2023**, **NIST SP 800-115**, **MITRE ATT&CK / CWE**, and **FIRST CVSS v4.0**:
1. Passive OSINT (RDAP, Certificate Transparency `crt.sh`, Cloudflare/Google DoH DNS, GitHub public code search, VirusTotal reputation lookups, public web OSINT).
2. Non-intrusive external attack-surface discovery across `robots.txt`, XML sitemaps (all 45 published pages/posts), REST API schema (`/wp-json/`), and TLS handshake verification.
3. Independent CVE research and prioritization against verified plugin versions (`readme.txt` and DOM assets).
4. Paced, low-impact read-only HTTP/DNS/header/DOM validation (`EVD-001` through `EVD-025`, SHA-256 checksummed).
5. Rigorous false-positive elimination and 10-question independent audit review.

---

## 6. External Attack Surface Overview

SRGIT operates `www.srgit.com` on **WordPress `7.1.5`** (`hello-elementor 3.4.6`) atop Apache HTTP Server (`69.167.168.8`, Liquid Web cPanel hosting, `host.creativethemes.co.in.`). Externally visible features include:
- **45 public indexed web pages and blog posts**, including **22 pages embedding Contact Form 7 (`wpcf7-f2548`)** quote/inquiry forms and **3 leftover draft homepages** (`/home-changes/`, `/home-2-2/`, `/home-page-changes/`).
- **421 WordPress REST API routes across 21 namespaces**, including AI/MCP integrations (`angie/v1`, `elementor-mcp-composer/v1.0.19`, `mcp`, `wp-abilities/v1`, `elementor-ai/v1`), Yoast SEO Premium (`yoast/v1`), and Elementor addons.
- **Public login portal** (`/wp-login.php`) protected by hosting anti-bot JS challenges against anomalous probes, while `/xmlrpc.php` returns `403 Forbidden`.
- **Multi-provider DNS/email footprint** spanning Google Workspace MX, Microsoft 365 Entra Managed Tenant verification, Titan Email DKIM/SPF, and OrderBox authoritative DNS.

---

## 7. Threat Actor Considerations

As a B2B software, WordPress, mobile, and AI solutions agency, SRGIT faces three primary external adversary profiles:
- **Business Email Compromise (BEC) / Phishing Actors (`T1566`, `T1656`):** Seek financial invoice fraud or credential theft by impersonating `@srgit.com` to SRGIT's B2B customers and staff.
- **Automated WordPress Exploit Bots (`T1190`, `T1595.002`):** Continuously scan for high-volume plugin CVEs (`Elementor Pro <= 4.2.1`, `Elementor <= 4.3.5`, `Max Mega Menu <= 3.10.10`) to deploy web shells, SEO spam, or ransomware.
- **Opportunistic Reconnaissance & Abuse Actors (`T1589`, `T1195.002`):** Harvest administrator usernames (`admin`), flood unprotected quote forms, or abuse third-party CSS/script dependencies.

---

## 8. Confirmed Vulnerabilities & Weaknesses

| ID | Summary | Verification Status | CVSS 4.0 Score | Priority |
|---|---|---|---:|---|
| `VULN-001` | Duplicate SPF (`PermError`) & Missing DMARC Anti-Spoofing Policy | Confirmed Vulnerability | `7.8` (High) | `P0` |
| `VULN-002` | Outdated `Elementor Pro 4.2.1` (`CVE-2026-32475` Upload RCE Advisory) | Confirmed Outdated *(0 upload forms live across 45/45 URLs)* | `7.5` Effective *(Adv `9.3`)* | `P0` |
| `VULN-003` | Six Additional Outdated Plugins with 2026 CVEs (`Max Mega Menu`, `Elementor`, `Premium Addons`, `Yoast SEO Premium`, `UAE`, `CF7`) | Confirmed Outdated Versions | `6.4` Medium *(Post-Auth `7.7`)* | `P1` |
| `VULN-004` | Unauthenticated Administrator Username Enumeration (`admin` via 3 Vectors) | Confirmed Weakness | `6.9` (Medium) | `P1` |
| `VULN-008` | Lead Forms (`Contact Form 7`) Lacking CAPTCHA/Anti-Bot Widget Across 22 Pages | Confirmed Control Gap | `6.9` (Medium) | `P1` |
| `VULN-005` | External Dependencies (`unpkg.com` Bare Tag, `studioux.in` CSS, VT-Flagged `srgit.in` Refs, `target=_blank`) | Confirmed Weakness | `5.1` (Medium) | `P1` |
| `VULN-006` | Permissive REST API CORS `Origin` Reflection with Credentials (`/wp-json/`) | Confirmed Policy Weakness | `2.1` (Low) | `P2` |
| `VULN-007` | Missing Front-End HTTP Security Headers & HSTS Across All 45 Public URLs | Confirmed Hardening Gap | `2.1` (Low) | `P2` |
| `VULN-009` | Excessive Route Schema (`/wp-json/`), Version Files (`readme.html`), & Draft Homepages | Confirmed Hygiene Exposure | `0.0` (Info) | `P3` |
| `VULN-010` | DNS Zone Hardening Gaps (Absent `CAA` & Unsigned `DNSSEC`) | Confirmed Hardening Gap | `0.0` (Info) | `P3` |

---

## 9. Realistic Attack Scenarios

1. **Client / Partner Invoice Impersonation:** An external actor forges `contact@srgit.com` or `payment@srgit.com` and sends fraudulent wire-change instructions to an active client; missing DMARC and broken SPF prevent automated rejection (`VULN-001`).
2. **Targeted Admin Spear-Phishing into Site Takeover:** Combining domain spoofing (`VULN-001`) + known `admin` username (`VULN-004`) + unpatched `Elementor 4.2.3` Reflected XSS (`VULN-003`) + absent CSP (`VULN-007`) to compromise an authenticated admin session and abuse backend `.htaccess`/plugin capabilities.
3. **Future Feature Rollout Triggering Immediate RCE:** An editor adds a Careers or File-Upload Elementor Pro form before Elementor Pro `4.2.1` is updated (`VULN-002`), immediately exposing the server to automated `CVE-2026-32475` file-upload attacks.
4. **Reputation / Third-Party CSS Disruption:** Compromise or domain expiration on `studioux.in` or flagged sibling `srgit.in` (`VULN-005`) disrupts homepage styling or triggers enterprise browser/security-gateway blocks against visitors.

---

## 10. Confirmed vs. Hypothesized Attack Paths

- **Directly Viable External Paths:** Email spoofing capability via broken SPF + missing DMARC (`VULN-001`); automated lead-form spam capability (`VULN-008`); unauthenticated `admin` account enumeration (`VULN-004`); third-party client-side CSS/domain reputation exposure (`VULN-005`).
- **Hypothesized Downstream Chains (Contingent on Internal Preconditions):** Admin takeover via Reflected/Stored XSS (`VULN-003` -> post-auth `.htaccess` injection) and unauthenticated file upload (`VULN-002` if a future form is added). *No server compromise occurred or was attempted.*

---

## 11. Business Impact

For a technology consultancy marketing WordPress, Flutter, API, and cybersecurity expertise (including blog content on secure app development), the highest business risks are:
- **Financial & Legal:** Client wire fraud or vendor BEC scams resulting from unauthenticated `@srgit.com` email spoofing (`VULN-001`).
- **Brand Reputation & Lead Pipeline:** Search crawler misdirection (`robots.txt` pointing to VirusTotal-flagged `srgit.in`), potential browser/EDR security warnings for prospects visiting `www.srgit.com`, and spam saturation on sales inquiry forms.
- **Availability & Recovery Cost:** Potential website defacement or hosting suspension if plugin updates lag further.

---

## 12. Severity Distribution

```text
Critical (Active Externally Exploitable) : 0  [Note: 1 upstream Critical advisory mitigated externally today]
High (CVSS 4.0: 7.0 - 8.9)               : 2  [VULN-001 (7.8), VULN-002 (7.5 Effective)]
Medium (CVSS 4.0: 4.0 - 6.9)             : 4  [VULN-004 (6.9), VULN-008 (6.9), VULN-003 (6.4*), VULN-005 (5.1)]
Low (CVSS 4.0: 0.1 - 3.9)                : 2  [VULN-006 (2.1), VULN-007 (2.1)]
Informational / Hardening (0.0)          : 2  [VULN-009 (0.0), VULN-010 (0.0)]
Total Confirmed Findings                 : 10 [+ 6 False Positives Eliminated & 9 Controls Verified]
```
*\*Note: `VULN-003` carries `P1` High remediation priority due to simultaneous exposure of actively exploited `CVE-2026-109884` and post-auth `7.7 High` `.htaccess` risk (`CVE-2026-10821`).*

---

## 13. Major Security Gaps

1. **Patch Management Drift Between Free & Commercial Plugins:** WordPress core (`7.1.5`) and `Elementor` (`4.2.3`) updated cleanly, whereas commercial/pro plugins (`Elementor Pro 4.2.1`, `Yoast SEO Premium 26.8`) and key navigation/addon plugins fell behind 2026 security patches.
2. **Broken DNS Email Governance:** Duplicate SPF TXT records left over from migrating between Titan Email and Google Workspace invalidated SPF protection globally, while DMARC was never deployed.
3. **Environment & Third-Party Hygiene:** Development/staging artifacts (`robots.txt` -> `srgit.in`, `studioux.in/mockupdesign/style.css`, `/home-changes/`, `/home-2-2/`, bare `unpkg.com` script tag) leaked directly into production templates.
4. **Absence of Browser Security Policy Headers (`HSTS`, `CSP`, `XFO`, `XCTO`):** Front-end web responses omit modern security headers even though `wp-login.php` enforces basic framing controls.

---

## 14. Assessment Limitations

- **External Black-Box Scope:** No source code, server shell, cPanel, database, or WordPress admin credentials were provided; internal session controls, MFA enforcement on `admin`, database encryption, and post-auth plugin exploitability (`HYP-001`..`HYP-005`) could not be directly verified.
- **Excluded / Unverified Assets:** `ar.srgit.com`, `su.srgit.com`, `srgit.in`, `cpanel.srgit.com`, `webmail.srgit.com`, third-party providers (`studioux.in`, Google/M365/Titan), and neighbor tenants on `69.167.168.8` were excluded from active testing per authorization boundaries.
- **Anti-Bot & Non-Disruptive Constraints:** Automated fuzzing floods, credential brute-forcing, and form submission tests against live mailboxes were intentionally omitted to protect availability; `chrome_devtools`, `nmap`, `wpscan`, `nuclei`, and `testssl.sh` were unavailable in this environment and substituted with OpenSSL TLS checks, DoH, RDAP, CT logs, VirusTotal, GitHub, and paced `curl.exe` verification.

---

## 15. Recommended Security Improvements

- **Immediate (`P0` — 24–48 Hours):** Merge SPF into one valid TXT record + enable DMARC (`p=quarantine` moving to `p=reject`); renew/upgrade **Elementor Pro** (`>= 4.2.2`, ideally latest `4.3.x+`) and disable PHP execution in `/wp-content/uploads/`.
- **Short-Term (`P1` — 7 Days):** Update `Max Mega Menu`, `Elementor`, `Premium Addons`, `Yoast SEO Premium`, `Ultimate Addons`, and `Contact Form 7` to current patched releases; replace/rename default `admin` account + enforce MFA; add Cloudflare Turnstile to Contact Form 7; remove `unpkg.com`, `studioux.in` external CSS, and all `srgit.in` references (investigating `srgit.in` malware flags separately).
- **Medium-Term (`P2` — 14–30 Days):** Deploy `HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, and `Referrer-Policy` across all front-end responses; restrict WordPress REST CORS `http_origin` reflection and unauthenticated `/wp/v2/users` enumeration.
- **Hygiene (`P3` — 30–60 Days):** Unpublish `/home-changes/`, `/home-2-2/`, `/home-page-changes/`; audit/deactivate unused AI/MCP plugins (`angie`, `elementor-mcp-composer`); block `readme.html`/`license.txt`/`readme.txt`; add DNS `CAA` and evaluate `DNSSEC`.

---

## 16. Overall Conclusion

SRGIT's primary website operates on a modern WordPress core and properly enforced TLS encryption, with no active critical remote exploit confirmed open today. However, **immediate corrective maintenance** is essential to close `@srgit.com` email spoofing (`VULN-001`), bring `Elementor Pro` and outdated plugins back onto supported patched versions (`VULN-002`, `VULN-003`), and clean up external/VirusTotal-flagged domain links (`VULN-005`). Completing the `P0` and `P1` remediation roadmap in `09-REPORTS/remediation-roadmap.md` will substantially reduce SRGIT's external attack surface and client-facing business risk.
