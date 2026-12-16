# Attack Path & Maximum Impact Analysis (`13-ATTACK-PATHS/ATTACK_PATH_AND_MAXIMUM_IMPACT_ANALYSIS.md`)

> **SRGIT V8 §18 | Methodology:** Traces concrete, evidence-grounded attack chains combining externally confirmed weaknesses and version-matched CVEs, explicitly marking every step as **`[OBSERVED / VERIFIED]`**, **`[VERSION-MATCHED / PRECONDITION REQUIRED]`**, or **`[BLOCKED / UNTESTED STEP]`** — with zero fabricated compromises.

---

## Attack Chain 1 — Unauthenticated Stored XSS (`Max Mega Menu`) -> Admin Session Hijack / REST Nonce -> Instant Angie Super Admin PHP RCE

1. **[OBSERVED — `EVD-018`]:** Target runs `megamenu` `3.10.6` (`maxmegamenu.js?ver=3.10.6`) across public navigation menus and serves HTML with **zero `Content-Security-Policy`**, **zero `HttpOnly` protection against same-origin REST `fetch()`** (`nonce` is readable inside admin DOM), and **`Application Passwords` enabled** (`EVD-026`).
2. **[VERSION-MATCHED — `EVD-V8-002`]:** `Max Mega Menu <= 3.10.10` is affected by **`CVE-2026-134992`** (CVSS v3.1 `7.1`/`7.2 High`, fixed `3.10.11`, published Nov 25–27, 2026), an **Unauthenticated Stored XSS** flaw (`PR:N/UI:R/S:C`). *(Active payload trigger untested/`BLOCKED` in production & requires `R3` staging.)*
3. **[CONVERGENCE RISK — `EVD-016` / `EVD-026`]:** When an authenticated administrator (`admin`, single active user in `wp/v2/users`) views the poisoned page/menu in the browser:
   - Missing `CSP` permits inline script execution (`EVD-026`).
   - Attacker script either captures a valid REST `X-WP-Nonce` inside `/wp-admin/` or mints a persistent **Application Password** (`POST /wp-json/wp/v2/users/me/application-passwords`), **bypassing any subsequent login MFA**.
4. **[REST-API FORCE MULTIPLIER — `EVD-016` / `EVD-026`]:** Using the hijacked admin session / Application Password, the attacker invokes:
   - `POST /wp-json/angie/v1/super-admin/execute` (`code`) **-> Arbitrary PHP Remote Code Execution**, OR
   - `GET /wp-json/angie/v1/super-admin/{list,read}` (`path`) **-> Read `wp-config.php` (DB creds, auth salts)**, OR
   - `POST /wp-json/wp/v2/elementor_snippet` **-> Inject persistent JS backdoor into `elementor_head`**, OR
   - `GET /wp-json/elementor/v1/form-submissions/export` **-> Exfiltrate all stored Contact Form / Elementor lead PII**.
5. **Maximum Potential Impact:** Full website takeover, DB credential & lead PII dump, malware injection into public pages, and shared hosting/cross-domain reputation damage. *(Chained exploitation not executed in production per RoE; steps 2 & 3/4 live execution `BLOCKED`.)*

---

## Attack Chain 2 — `admin` Password / Auth Attack or Low-Privilege Account -> Private Draft Password Leak (`CVE-2026-11905`) + `.htaccess` / File RCE

1. **[OBSERVED — `EVD-026`, `EVD-018`]:** Username `admin` (`id: 1`) is exposed via **5 unauthenticated vectors**; `/wp-login.php` shows **`has_mfa_or_captcha_hint: false`**; `Elementor 4.2.3`, `Yoast SEO Premium 26.8`, `Premium Addons 4.11.117`, and `Ultimate Elementor 1.36.41` are active (`EVD-018`).
2. **[VERSION-MATCHED / AUTHENTICATED PIVOTS — `EVD-V8-002`]:**
   - Unauthenticated **`CVE-2026-120413`** (Yoast `< 28.9`, active exploits in the wild per CrowdSec) leaks SEO metadata/excerpts of nonpublic posts via `/yoast/v1/get_head`.
   - Any **`Contributor+`** session exploits **`CVE-2026-11905`** (`Elementor <= 4.2.3`) via `/wp-json/elementor/v1/post` (`is_public` & `keys_conversion_map`, both confirmed in `EVD-016`) to extract **private/draft post bodies and plaintext `post_password`s**, or plants Stored XSS (`CVE-2026-1293`, `3427`, `104718`, `129012`, `66688`) to hijack `admin`.
   - Any **`Author+`** session exploits **`CVE-2026-10821`** (`Yoast SEO Premium < 27.6.1`) via `/wp-json/yoast/v1/redirects` (if file-based `.htaccess` redirects are active) -> **server RCE**.
   - **Conditional Unauthenticated Fast-Track (`CVE-2026-32475`):** `Elementor Pro 4.2.1` (`5` PoCs / `2` weaponized) yields **zero-login RCE** the moment any published form contains a File Upload field (`0/54` crawled public URLs currently have one per `EVD-026`).

---

## Attack Chain 3 — External Email Spoofing (`PermError` SPF + Absent DMARC) -> Client / Agency Phishing & Credential Capture

1. **[OBSERVED — `EVD-027`, `EVD-026`]:** `srgit.com` OrderBox NS publishes **two `v=spf1` records (`PermError`)** and **no DMARC policy** (`VULN-001`), while exposing `contact@srgit.com`, corporate branding, team context, and single login `/wp-login.php` (`admin` username leaked).
2. **Adversarial Path:** Attacker spoofs `@srgit.com` to phish clients (invoice/payment redirection) or impersonate internal IT to harvest `admin` credentials at a spoofed `/wp-login.php` clone, then pivots directly into Chain 1 (`angie/v1/super-admin/execute`). *(Live mail delivery test `BLOCKED` — no test mailbox.)*

---

## Attack Chain 4 — Third-Party Dependency / Sibling Domain Supply-Chain Drift (`srgit.in` + `studioux.in` + `unpkg.com`)

1. **[OBSERVED — `EVD-018`, `EVD-V8-001`]:** Production HTML references `srgit.in` (`robots.txt` + `wp/v2/users`), which holds **`3` malicious / `2` suspicious** VirusTotal detections (`2026-11-26`), loads external CSS from `studioux.in/mockupdesign/style.css` (`URL VT status: Unknown`, zero CSP/SRI), and embeds unpinned `https://unpkg.com`.
2. **Impact:** Browser/SEO trust degradation, external phishing/brand spoofing overlap via flagged sibling assets (`srgit.in`, `ar.srgit.com` `1/92`), and client-side UI/CSS defacement or data-exfiltration risk if an unpinned external origin is compromised.
