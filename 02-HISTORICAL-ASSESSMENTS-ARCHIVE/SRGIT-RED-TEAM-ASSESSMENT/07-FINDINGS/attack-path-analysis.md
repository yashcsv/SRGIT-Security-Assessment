# Attack Path Analysis & Correlation (`07-FINDINGS/`)

> Per `main_prompt.md` §§17 & 23, **confirmed underlying weaknesses** are explicitly separated from **end-to-end attack paths**. Where downstream steps depend on untestable preconditions (e.g., phishing click or weak admin password), the chain is labeled **Hypothesized Attack Chain** backed by verified entry-point findings.

```mermaid
flowchart TD
    V1["VULN-001 (Confirmed High)<br/>SPF PermError + Absent DMARC"] --> P1["Forged @srgit.com Internal/Vendor Mail"]
    V4["VULN-004 (Confirmed Medium)<br/>User 'admin' Enumerated (3 Vectors)"] --> P2["Targeted Password / Phishing vs 'admin'"]
    P1 --> P3["Hypothesized Chain B:<br/>Admin Clicks Elementor 4.2.3 Reflected XSS Link<br/>(VULN-003: CVE-2026-109884) or Max Mega Menu XSS"]
    V7["VULN-007 + VULN-006<br/>No CSP / No Front-End Headers / Permissive CORS"] --> P3
    P2 --> P4["wp-login.php Access (MFA Status Unknown)"]
    P3 --> P5["Privileged Admin/Author Context Reached"]
    P4 --> P5
    P5 --> P6["Yoast 26.8 CVE-2026-10821 (.htaccess RCE)<br/>or Plugin/Theme Editor -> Web Server Compromise"]
    V2["VULN-002 (Outdated Elementor Pro 4.2.1)<br/>CVE-2026-32475 Upload RCE"] -. "Mitigated Today:<br/>0 Upload Forms Live" .-> P6
    V5["VULN-005 (Confirmed Medium)<br/>unpkg.com Bare Script / studioux.in CSS / srgit.in VT Flags"] --> P7["Visitor Browser UI/Script Compromise<br/>& Brand/SEO Reputation Impact"]
```

---

## Path 1 — Exact-Domain Phishing & Client/Vendor BEC Fraud (`Fully Viable Path`)
- **Entry Point (`Confirmed`):** `VULN-001` — `srgit.com` publishes duplicate conflicting `v=spf1` records (`PermError`) and zero DMARC policy (`EVD-021`).
- **Chain Steps:** External attacker sends emails spoofing `contact@srgit.com`, `payment.srgit.com` (domain admin mailbox visible in DNS SOA `EVD-008`), or executive names -> Receiving mail gateways receive `SPF PermError` and find no `_dmarc.srgit.com` `p=reject` instruction -> Message lands in client/partner inboxes appearing authentic -> Fraudulent invoice or credential-harvesting link delivered.
- **Validation Status:** DNS failure and absent DMARC **100% Confirmed** (`EVD-001b`, `EVD-008`, `EVD-021`); live mail delivery test omitted per RoE anti-spoof policy.
- **Breaks Path:** Consolidate single SPF TXT record (`5` lookups <= `10` limit) and deploy DMARC (`p=quarantine` -> `p=reject`) (`P0`).

## Path 2 — Targeted Social Engineering (`VULN-001` + `VULN-004`) Chained into Client/Admin XSS (`VULN-003` + `VULN-007`) (`Hypothesized Chain`)
- **Confirmed Building Blocks:**
  1. `VULN-001`: Attacker can craft plausible internal IT/WordPress/client alerts appearing to originate from `@srgit.com`.
  2. `VULN-004`: Attacker knows the primary administrator account slug is `admin` (`id: 1`).
  3. `VULN-003` & `VULN-007`: Site runs `Elementor 4.2.3` (vulnerable range for `CVE-2026-109884` Reflected XSS, reported exploited) and `Max Mega Menu 3.10.5/3.10.6` (`CVE-2026-134992`), while public pages lack `Content-Security-Policy` (`CSP`) script restrictions.
  4. `VULN-003` post-auth escalation: Inside an authenticated Author/Admin context, `Yoast SEO Premium 26.8` carries `CVE-2026-10821` (`.htaccess` injection when file redirects are enabled).
- **Hypothesized Outcome:** Victim administrator opening a crafted URL while signed in executes origin-level JavaScript (`VULN-007` lacks CSP defense-in-depth), enabling administrative XHR actions or plugin-level persistence.
- **Validation Status:** Version lag, email spoofing gap, user enumeration, and absent CSP are **Confirmed**; specific `CVE-2026-109884` gadget trigger and internal admin session controls were **Not Tested** externally per RoE.
- **Breaks Path:** Fix `VULN-001` (DMARC), upgrade all plugins past 2026 fixed versions (`VULN-003`), rename `admin`/disable user enumeration (`VULN-004`), and deploy strict CSP (`VULN-007`).

## Path 3 — Future Configuration Regression on `Elementor Pro 4.2.1` (`Latent High-Risk Path`)
- **Confirmed Building Block:** `VULN-002` — `Elementor Pro 4.2.1` (`CVE-2026-32475`, fixed `4.2.2`) is live in production while free `Elementor` sits at `4.2.3`.
- **Current Blocker (Verified):** 100% audit across all **45 sitemap URLs** (`EVD-022`, `EVD-024`) confirmed **zero** published Elementor Form widgets and **zero** file upload fields today (`404` on `/uploads/elementor/forms/`).
- **Risk Trigger:** If marketing/web staff replace any Contact Form 7 page (or create a Careers/Brief upload page) using an Elementor Pro Form with a File Upload field before renewing/updating Elementor Pro, opportunistic exploit bots (`190,000+` attempts tracked publicly) could immediately achieve unauthenticated server RCE -> total cPanel/WordPress compromise (`69.167.168.8`).
- **Breaks Path:** Renew/update Elementor Pro past `4.2.2` (`4.3.x+`) immediately (`P0`) and disable PHP execution inside `/wp-content/uploads/` via `.htaccess`.

## Path 4 — Third-Party Dependency & Flagged Domain Supply-Chain Impact (`Confirmed Client-Side Exposure`)
- **Confirmed Building Blocks:** `VULN-005` + `VULN-007` — Every visitor browser loads `<script src="https://unpkg.com">` (`45/45` URLs) without SRI or CSP; three homepage variants load `@import url("https://studioux.in/mockupdesign/style.css")`; `robots.txt` and live pages link/load resources from `srgit.in` (flagged `3 malicious / 2 suspicious` in VirusTotal, co-located on `91.232.125.62` with `studioux.in`).
- **Impact:** Compromise, expiration, or hijacking of external `studioux.in`/`srgit.in` hosting allows silent client-side CSS UI manipulation, deceptive overlays, or asset-borne abuse across visitor browsers, compounded by negative domain reputation / search engine crawler confusion (`robots.txt` sitemap pointing to `srgit.in`).
- **Breaks Path:** Remove unused `unpkg.com` tag, self-host verified styling instead of `studioux.in`, sanitize `srgit.in` references, audit `srgit.in`/`91.232.125.62` separately, and deploy SRI + CSP (`P1`).
