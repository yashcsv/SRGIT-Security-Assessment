# Updated Evidence-Linked Attack Path Analysis (`UPDATED_ATTACK_PATH_ANALYSIS.md`)

> **Stage 9 (`main_prompt2.md` §11):** Every proposed attack chain documents all nine mandatory attributes and receives a strict validation label (`VERIFIED`, `PARTIALLY VERIFIED`, `PLAUSIBLE`, `HYPOTHETICAL`, or `DISPROVED`). Individual confirmed weaknesses never automatically make an unverified multi-hop chain `VERIFIED`.

```mermaid
flowchart TD
    P1["Path V2-A (PARTIALLY VERIFIED)<br/>VULN-001 Authoritative SPF PermError + Missing DMARC"] --> I1["Client/Partner BEC & Exact-Domain Spoofing"]
    P2["Path V2-B (HYPOTHETICAL)<br/>5-Vector 'admin' Enum + No Frontend Login MFA + App Passwords"] --> P2b["Reflected/Stored XSS (VULN-003) OR Password Guess"]
    I1 --> P2b
    P2b --> P2c["Post-Auth Persistence:<br/>Yoast 26.8 CVE-2026-10821 (.htaccess RCE)<br/>or Image Optimizer 1.7.7 CVE-2026-109889 (File Del)"]
    P3["Path V2-C (DISPROVED Today)<br/>Elementor Pro 4.2.1 CVE-2026-32475 Active Unauth RCE"] -. "54/54 URLs Checked:<br/>0 Upload Forms Live" .-> D1["Blocked Today;<br/>Latent Risk Only if Form Published"]
    P4["Path V2-D (PARTIALLY VERIFIED)<br/>SRGIT-Owned srgit.in (VT Flagged) + studioux.in CSS + robots.txt"] --> D2["Visitor CSS Tampering & Search/Browser Reputation Hit"]
```

---

## Path `V2-A` — Exact-Domain Client & Partner BEC Spoofing (`PARTIALLY VERIFIED`)
1. **Initial condition:** Unauthenticated external sender targeting SRGIT clients/vendors or staff.
2. **Relevant assets:** `srgit.com` (`AST-003`), OrderBox DNS (`EVD-027`), Google Workspace/Titan receiving servers.
3. **Verified weaknesses:** `VULN-001` — Dual `v=spf1` records (`PermError` per RFC 7208 §3.2) and absent `_dmarc.srgit.com` (`EVD-021`, `EVD-027`), plus absent MTA-STS/TLSRPT (`NEW-V2-005`).
4. **Preconditions:** Target recipient server relies on standard SPF/DMARC checks rather than custom proprietary heuristic blocks.
5. **Trust boundaries:** DNS Authentication Policy boundary (`srgit.com` NS <-> external recipient MX).
6. **Supporting evidence:** `EVD-001b`, `EVD-008`, `EVD-021`, `EVD-027` (`E3` boundary failure).
7. **Potential business impact:** Invoice redirection (`payment.srgit.com` visible in DNS SOA), client trust breach, partner credential phishing.
8. **Validation status:** **`PARTIALLY VERIFIED`** — DNS policy failure is `E3` confirmed on authoritative NS, while actual live spoofed email inbox delivery (`E4`) remains untested without an approved test mailbox (`Mode C`).
9. **Remediation opportunities:** Consolidate single SPF record (`5` lookups) + publish `_dmarc.srgit.com` (`p=quarantine` -> `p=reject`).

---

## Path `V2-B` — Identity Enumeration (`5` Vectors) + Login/XSS Weaknesses -> Post-Auth Server Impact (`HYPOTHETICAL`)
1. **Initial condition:** Unauthenticated internet attacker conducting reconnaissance on `www.srgit.com`.
2. **Relevant assets:** `https://www.srgit.com/` (`AST-002`), `/wp-login.php`, `/wp-json/`, `/oembed/1.0/embed`, `/feed/`, `/wp-admin/authorize-application.php`.
3. **Verified weaknesses:** `VULN-004` + `NEW-V2-003` (5-vector disclosure of `admin`), `NEW-V2-002` (no observable login MFA/CAPTCHA, `Application Passwords` active), `VULN-003` (`Elementor 4.2.3 <= 4.3.5` `CVE-2026-109884` Reflected XSS, `Max Mega Menu 3.10.5/3.10.6 <= 3.10.10` `CVE-2026-134992` Stored XSS), `VULN-007` (absent front-end CSP), `NEW-V2-001` (`Image Optimizer 1.7.7 <= 1.7.7` `CVE-2026-109889` Admin+ path traversal file deletion), `VULN-003D` (`Yoast 26.8 <= 27.6.0` `CVE-2026-10821` `.htaccess` injection).
4. **Preconditions:** Attacker must either guess/phish `admin` password past hosting WAF/anti-bot checks OR lure logged-in `admin` onto a working XSS vector (`CVE-2026-109884`) to capture admin capabilities or trigger Application Password authorization.
5. **Trust boundaries:** Anonymous Visitor <-> Login/Browser Session <-> WordPress Admin / Apache `.htaccess` & filesystem.
6. **Supporting evidence:** `EVD-016`, `EVD-019`, `EVD-023`, `EVD-026` (`E3` on enumeration & missing CSP; `E2` on plugin versions/login DOM; XSS route & `admin` password/post-auth settings `Not Tested`).
7. **Potential business impact:** Administrative CMS takeover, defacement, `.htaccess` RCE (`CVE-2026-10821`), or critical file deletion (`CVE-2026-109889`).
8. **Validation status:** **`HYPOTHETICAL`** — Building blocks exist cleanly, but brute-forcing, admin phishing, and `Mode C` staging XSS/post-auth verification were not executed.
9. **Remediation opportunities:** Rename `admin`, enforce MFA, disable `Application Passwords`, close all `5` enumeration channels, patch all `7` outdated plugins, deploy CSP, disable `.htaccess` redirects.

---

## Path `V2-C` — Active Public `Elementor Pro 4.2.1` Unauthenticated RCE (`DISPROVED` Today / Latent `PLAUSIBLE` on Config Change)
1. **Initial condition:** Automated internet exploit bot scanning for `CVE-2026-32475`.
2. **Relevant assets:** `https://www.srgit.com/` (`AST-002`) running `Elementor Pro 4.2.1`.
3. **Verified weaknesses:** `VULN-002` — `Elementor Pro 4.2.1 <= 4.2.1` (`EVD-018`, `EVD-024`).
4. **Preconditions:** Requires an active Elementor Pro Form widget containing a File Upload field exposed to anonymous visitors.
5. **Trust boundaries:** Unauthenticated HTTP POST <-> Elementor Pro Upload validation <-> `/wp-content/uploads/elementor/forms/`.
6. **Supporting evidence:** **100% negative exhaustion across all `54 / 54` public URLs** (`28` pages + `17` blog posts + `8` category archives + `/author/admin/`) + `404` on `/wp-content/uploads/elementor/forms/` (`EVD-022`, `024`, `026`).
7. **Potential business impact:** Complete server RCE *only if* a future upload form is published prior to patching.
8. **Validation status:** **`DISPROVED` on Today's Production Deployment** *(V1 correctly observed `45/45`; V2 pushed coverage to `54/54` including category & author archives)*; remains a **`PLAUSIBLE` Latent Risk** upon any future page builder edit (`PR:H`).
9. **Remediation opportunities:** Update Elementor Pro (`>= 4.2.2`, target `4.3.x+`) and block PHP execution in `/wp-content/uploads/.htaccess` (`P0`).

---

## Path `V2-D` — Owned Sibling Domain Reputation & External CSS Supply-Chain (`PARTIALLY VERIFIED`)
1. **Initial condition:** Visitor or search crawler accesses `https://www.srgit.com/`.
2. **Relevant assets:** `www.srgit.com` (`AST-002`), SRGIT-owned `srgit.in` (`AST-013`, `EVD-027b`), external `studioux.in` (`AST-014`, `EVD-027c`), shared VPS `91.232.125.62`.
3. **Verified weaknesses:** `VULN-005` + `NEW-V2-005` — `robots.txt` directs search engines to `srgit.in`, live pages embed `srgit.in` media/links (`VT: 3 mal / 2 susp`) & `@import studioux.in/mockupdesign/style.css` without CSP/SRI. *(Note: V2 disproved active JS execution via bare `<script src="https://unpkg.com">` because missing package paths return root HTML blocked by browser MIME checks.)*
4. **Preconditions:** CSS tampering requires compromise/misconfiguration of `91.232.125.62` (`studioux.in`); brand/SEO impact occurs passively whenever bots/corporate filters inspect `www.srgit.com` -> `srgit.in`.
5. **Trust boundaries:** `www.srgit.com` HTML <-> External `91.232.125.62` Host <-> Visitor Browser / Search Indexers.
6. **Supporting evidence:** `EVD-011`, `EVD-017`, `EVD-018`, `EVD-020`, `EVD-022`, `EVD-024`, `EVD-027b`, `EVD-027c`, VT passive data (`E3` hygiene/DOM dependency + `E1` ownership/reputation).
7. **Potential business impact:** Search engine de-ranking, corporate gateway alerts for B2B prospects, CSS UI manipulation risk.
8. **Validation status:** **`PARTIALLY VERIFIED`** (`srgit.in` ownership & `www.srgit.com` references confirmed; live compromise of `91.232.125.62` unverified out-of-scope).
9. **Remediation opportunities:** Point `robots.txt` to `www.srgit.com`, self-host CSS, purge `unpkg.com` & `srgit.in` references, and audit/clean `srgit.in` separately.

---

## Path `V2-E` — Cross-Origin REST API Credentialed Read via Permissive CORS (`PLAUSIBLE` / Restricted Impact)
1. **Initial condition:** Authenticated admin visits third-party origin or sandboxed frame (`Origin: null`) (`UI:A`).
2. **Relevant assets:** `https://www.srgit.com/wp-json/*` (`AST-002`).
3. **Verified weaknesses:** `VULN-006` + `NEW-V2-004` — Arbitrary origins & `Origin: null` receive `ACAO` + `ACAC: true` + `OPTIONS` `Authorization` allowance across both `200` and `401` responses (`EVD-026`).
4. **Preconditions:** Target custom REST route must accept ambient cookies *without* validating `X-WP-Nonce` (core `wp/v2` cookie endpoints enforce `X-WP-Nonce` mitigation).
5. **Trust boundaries:** External Origin Browser Script <-> WordPress REST CORS Filter (`rest_send_cors_headers()`).
6. **Supporting evidence:** `EVD-023`, `EVD-026` (`E3` CORS header defect).
7. **Potential business impact:** Cross-origin read of non-nonce cookie-authenticated JSON routes if present.
8. **Validation status:** **`PLAUSIBLE` Defense-in-Depth Weakness** *(Practical exfiltration unproven without authenticated Mode C session)*.
9. **Remediation opportunities:** Enforce strict `allowed_http_origins` / remove permissive `rest_send_cors_headers()` behavior (`P2`).
