# SRGIT V8 — Hard-Proof Findings & Forensic Evidence Dossier (`15-FINDINGS/HARD_PROOF_FINDINGS_DOSSIER.md`)

> **Engagement:** `ENG-SRGIT-V8` | **Targets:** `https://srgit.com/`, `https://www.srgit.com/`, apex DNS `srgit.com` (`R1` Read-Only Scope)  
> **Date:** `2026-12-03` | **Evidence Integrity:** Every single proof block below is copied verbatim from captured live outputs (`Chrome 158`, `curl.exe 8.22.0`, `Resolve-DnsName`, Python `ssl` / UDP `Type 257`, `VirusTotal`, `Tavily`, `GitHub`) and byte-audited local artifacts (`EVD-010`, `015`, `016`, `018`, `026`). Zero fabricated or extrapolated data.

---

## 0. Cryptographic Chain of Custody (SHA-256 of Captured V8 Evidence Artifacts)

| Evidence ID | File | SHA-256 Digest | Capture Source |
|---|---|---|---|
| `EVD-V8-001` | [EVD-V8-001-virustotal-passive.json](../14-EVIDENCE/EVD-V8-001-virustotal-passive.json) | `fa1e24a471eed306a65e2095d4dcba5eabea1c974dbd2a20ee9a229b3467e287` | VirusTotal MCP (`2026-12-02T18:43Z`) |
| `EVD-V8-002` | [EVD-V8-002-tavily-and-schema-audit.json](../14-EVIDENCE/EVD-V8-002-tavily-and-schema-audit.json) | `b618d20d0efd57dc638d9393c2852a6feae7465ae6d8e31adfd8061dc45f97df` | Tavily CVE Intel + `EVD-016` Audit (`2026-12-03`) |
| `EVD-V8-003` | [EVD-V8-003-chrome-devtools-live.json](../14-EVIDENCE/EVD-V8-003-chrome-devtools-live.json) | `1cbb3d8468119f369f0a9148ef79a83f0596f3d1a022277c2bfdf944d7020b9a` | Live Chrome `158` DevTools + `54` REST Probes (`14:08–13+05:30`) |
| `EVD-V8-004` | [EVD-V8-004-live-dns.json](../14-EVIDENCE/EVD-V8-004-live-dns.json) | `6308e9b2c7b509afaf58947d0763b2bd55e8a155809f163469860647b5087e99` | Live OrderBox Authoritative DNS (`15:00+05:30`) |
| `EVD-V8-005` | [EVD-V8-005-live-curl-and-caa.json](../14-EVIDENCE/EVD-V8-005-live-curl-and-caa.json) | `aac028330340efff649eaa7b563c3878b954809d5e60f15e61357cd9a3062470` | Live UDP DNS `Type 257` + `curl.exe 8.22.0` (`15:01+05:30`) |
| `EVD-V8-006` | [EVD-V8-006-tls-hygiene-plugins.json](../14-EVIDENCE/EVD-V8-006-tls-hygiene-plugins.json) | `84a561973126487c8162fc251053cbeff9c526c40d2720e22063b6858406de98` | Live TLS Matrix, `xmlrpc.php`, `readme.html`, & JS Anti-Bot Gate (`09:39–42Z`) |

---

## 1. Confirmed Findings (`V8-FND-01` to `V8-FND-15`) — Hard Solid Proofs

---

### `V8-FND-01` — Duplicate `v=spf1` DNS Records (`PermError`) + Absent `_dmarc`, `MTA-STS`, `TLSRPT`
- **Severity:** `P0` (`CVSS 4.0: 6.3 Medium`) | **Strength:** `E3` (Live Authoritative DNS Verified)
- **Root Cause:** OrderBox authoritative nameserver `sunrise.earth.orderbox-dns.com` returns **two separate `v=spf1` TXT records** (violating RFC 7208 §3.2 -> `PermError`) and **zero `_dmarc` TXT record**.
- **Hard Proof (`EVD-V8-004-live-dns.json`, `2026-12-03T15:00:59+05:30`):**
```json
[
    {
        "Name": "srgit.com",
        "Type": 16,
        "Strings": [ "MS=B8A0B9F60C510CC730CD9CD921767C01999E6692" ],
        "TTL": 7200
    },
    {
        "Name": "srgit.com",
        "Type": 16,
        "Strings": [ "v=spf1 include:spf.titan.email ~all" ],
        "TTL": 7200
    },
    {
        "Name": "srgit.com",
        "Type": 16,
        "Strings": [ "v=spf1 include:_spf.google.com -all" ],
        "TTL": 7200
    }
]
```
- **DMARC / MTA-STS / SOA Proof (`EVD-V8-004`):**
  - `_dmarc.srgit.com` TXT (`dmarc_auth` & `dmarc_recursive`): `"Type": 6, "Strings": null` (SOA negative response — no DMARC record).
  - `_mta-sts.srgit.com` (`rc: 1`) & `_smtp._tls.srgit.com` (`Type: 6` SOA negative).
  - Authoritative SOA exposes `"PrimaryServer": "sunrise.mars.orderbox-dns.com"`, `"NameAdministrator": "payment.srgit.com"`, `"SerialNumber": 2026011403`.
- **Reproduce:** `Resolve-DnsName -Name srgit.com -Type TXT -Server sunrise.earth.orderbox-dns.com`

---

### `V8-FND-02` — Outdated `Elementor Pro 4.2.1` (`CVE-2026-32475`: CVSS `9.0` Critical Unauth PHP Upload -> RCE)
- **Severity:** `P0` (`CVSS 4.0 Eff.: 7.5 High` / `CVE v3.1: 9.0 Critical`) | **Strength:** `E2` (Exact Version + Crawl Differential)
- **Hard Proof — Deployed Version (`EVD-010-home.html` verbatim DOM tag):**
```html
<script id="elementor-pro-frontend-js" src="https://www.srgit.com/wp-content/plugins/elementor-pro/assets/js/frontend.min.js?ver=4.2.1">
```
- **Hard Proof — Advisory & Precondition Check (`EVD-V8-002` + `EVD-026`):**
  - `CVE-2026-32475` affects `elementor-pro <= 4.2.1` (fixed in `4.2.2`), carries CVSS v3.1 `9.0 Critical` with `5` public PoCs (`2` weaponized) enabling unauthenticated arbitrary PHP upload via the Forms File Upload widget.
  - **Why Currently Latent (Verified Proof):** `EVD-026` (`archive_audit`) & `EVD-018` confirmed `0 / 54` crawled public pages/archives render a File Upload field (`"has_file_upload_field": false`), and `EVD-010-home.html` CF7 form `#2548` contains `0` `<input type="file">`. However, publishing a single File Upload field makes RCE immediately exploitable until upgraded to `4.2.2+`.

---

### `V8-FND-03` — Outdated `Max Mega Menu 3.10.6` (`CVE-2026-134992` Unauthenticated Stored XSS) + Legacy `Pro 2.4.2`
- **Severity:** `P0`/`P1` (`CVSS 4.0: 5.3 Med` / `CVE v3.1: 7.1–7.2 High`) | **Strength:** `E2` (Exact Version + Readme Proof)
- **Hard Proof — Deployed Versions (`EVD-010-home.html` + `EVD-026`):**
```html
<script id="megamenu-js" src="https://www.srgit.com/wp-content/plugins/megamenu/js/maxmegamenu.js?ver=3.10.6">
```
  - `EVD-026 [megamenu_pro_readme]`: `GET https://www.srgit.com/wp-content/plugins/megamenu-pro/readme.txt` -> `HTTP/1.1 200 OK`, `"last-modified": "Mon, 14 Apr 2025 14:15:46 GMT"`, `21,811` bytes (`Pro 2.4.2`).
- **Advisory Match (`EVD-V8-002`):** `CVE-2026-134992` (published `2026-11-25..27`, `PR:N/UI:R/S:C`) affects `megamenu <= 3.10.10` (fixed `3.10.11`). Combined with absent `CSP` (`V8-FND-14`), triggered XSS in an admin browser executes arbitrary JS inside `/wp-admin/`.

---

### `V8-FND-04` — `Yoast SEO Premium 26.8` (`CVE-2026-120413` Active Wild Exploits, `10821` RCE, `1293`/`3427` XSS)
- **Severity:** `P1` (`CVSS 4.0: 7.7 High` post-auth / Unauth `120413`: `3.7`) | **Strength:** `E2`/`E3`
- **Hard Proof — Version, Active Route & `.htaccess` Parameter (`EVD-018`, `EVD-016`, `EVD-V8-003`):**
  - `EVD-018`: HTML comment verbatim: `This site is optimized with the Yoast SEO Premium plugin v26.8 (Yoast SEO v26.8)`.
  - `EVD-V8-003`: Live Chrome `GET https://www.srgit.com/wp-json/yoast/v1/get_head?url=https://www.srgit.com/` -> **`200 OK`**.
  - `EVD-016` schema `/yoast/v1/redirects/settings` verbatim args:
```json
{"disable_php_redirect":{"description":"Whether to disable PHP-based redirects and use .htaccess instead.","type":"string","enum":["on","off"],"required":true}}
```
- **Advisory Match (`EVD-V8-002`):** `CVE-2026-120413` (`< 28.9`, active exploitation tracked by CrowdSec since `2026-11-25`) leaks private post metadata via `/yoast/v1/get_head`; `CVE-2026-10821` (`< 27.6.1`) enables `Author+` `.htaccess` RCE; `CVE-2026-1293` (`<= 26.8`) & `CVE-2026-3427` (`<= 27.1.1`) allow `Contributor+` Stored XSS (`CVSS 6.4`).

---

### `V8-FND-05` — Weak Login Perimeter + Enabled `Application Passwords` + `Angie 1.1.19` Super Admin PHP RCE & MCP Plane (`NEW-V8-001`)
- **Severity:** `P1` *(Critical Post-Foothold Multiplier)* | **Strength:** `E3` (Live `wp-login.php` + Live Schema + Live `window.angiePlugin`)
- **Hard Proof 1 — Login Surface (`EVD-V8-003` live `2026-12-03T08:42:56Z`):**
  - `https://www.srgit.com/wp-login.php` -> `200 OK`, `"has_mfa_or_captcha_hint": false`, inputs `["log","pwd","rememberme","wp-submit","redirect_to","testcookie"]`.
- **Hard Proof 2 — Persistent REST `Application Passwords` Active (`EVD-026`):**
```json
{"url":"https://www.srgit.com/wp-admin/authorize-application.php","status_line":"HTTP/1.1 302 Found","location":"https://www.srgit.com/wp-login.php?redirect_to=https%3A%2F%2Fwww.srgit.com%2Fwp-admin%2Fauthorize-application.php&reauth=1"}
```
- **Hard Proof 3 — Live `Angie 1.1.19` & Exposed PHP RCE / File Read / MCP REST Schema (`EVD-V8-003` + `EVD-016`):**
  - Live Chrome DOM (`EVD-V8-003`): `window.angiePlugin` = `{"schemaVersion": 1, "available": true, "version": "1.1.19"}`.
  - Exact `/wp-json/` schema (`EVD-016`) verbatim endpoints:
```json
"/angie/v1/super-admin/execute": {"methods": ["POST"], "endpoints": [{"methods": ["POST"], "args": {"code": {"type": "string", "required": true}}}]}
"/angie/v1/super-admin/read":    {"methods": ["GET"],  "endpoints": [{"methods": ["GET"],  "args": {"path": {"type": "string", "required": true}}}]}
"/mcp/mcp-adapter-default-server": {"methods": ["POST", "GET", "DELETE"], "endpoints": [{"methods": ["POST", "GET", "DELETE"], "args": []}]}
```
  - *(Note: `EVD-V8-003` verified unauthenticated `GET` to `/angie/v1/super-admin/{status,list,read}` and `/mcp/mcp-adapter-default-server` returns `401`; risk is post-auth / stolen nonce / XSS / Application Password takeover.)*

---

### `V8-FND-06` — `admin` Username & Gravatar Hash Disclosed Across **5** Unauthenticated Vectors
- **Severity:** `P1` (`CVSS 4.0: 6.9 Medium`) | **Strength:** `E3` (Live Chrome + Mode B Verified)
- **Hard Proof (`EVD-V8-003` live `2026-12-03` + `EVD-026`):**
  1. `/wp-json/wp/v2/users?per_page=100` -> **`200 OK`** (`8,222` B): `"users_summary": [{"id": 1, "name": "admin", "slug": "admin"}]`, `"url": "https://srgit.in"`, plus Gravatar SHA-256 hash (`83283854b609b8aa5a8cc967bec2c92150c1e045e0d0469a7dcca15c5b25a419`).
  2. `/author/admin/` -> **`200 OK`** (`113,885` B), whereas `/?author=2` -> `404 Not Found`.
  3. `/author-sitemap.xml` (`EVD-018`) -> `https://www.srgit.com/author/admin/`.
  4. `/wp-json/oembed/1.0/embed?url=https://www.srgit.com/` -> **`200 OK`** (`2,426` B) returning `author_name: "admin"`.
  5. `/feed/` -> **`200 OK`** (`11,982` B) exposing `"generators": ["https://wordpress.org/?v=7.1.5"], "dc_creators": ["admin"]`.

---

### `V8-FND-07` — `Elementor Core 4.2.3` (`CVE-2026-11905` Private Post/Password Leak + `109883`/`104718`/`120850` XSS)
- **Severity:** `P1` (`CVSS 4.0: 5.1 Med` / `CVE v3.1 XSS: 6.4–7.1`) | **Strength:** `E2` (Version + Exact Vulnerable Schema Args)
- **Hard Proof (`EVD-010-home.html` + `EVD-016` + `EVD-V8-002`):**
  - `elementorFrontendConfig` verbatim `"version": "4.2.3"`.
  - `/wp-json/elementor/v1/post` schema exposes **`is_public`** and **`keys_conversion_map`** (`CVE-2026-11905`, fixed `4.2.4`), letting `Contributor+` read private/draft posts and plaintext `post_password`s. Also affected by `CVE-2026-109883`, `104718`, `120850` (`<= 4.3.5`, fixed `4.3.6`). *(False-positive guard verified: `CVE-2026-62062` affects `4.3.0–4.3.1` only.)*

---

### `V8-FND-08` — `Premium Addons for Elementor 4.11.117` (`CVE-2026-131766`, `131743`, `129012`)
- **Severity:** `P1` (`CVSS 4.0: 6.3 Med` / `CVE v3.1: 6.5`) | **Strength:** `E2`
- **Hard Proof (`EVD-018` + `EVD-V8-002`):** Loaded script `.../premium-addons-for-elementor/assets/frontend/min-js/elements-handler.min.js?ver=4.11.117` precedes `4.11.119/120` patches for Broken Access Control (`131766`) and Contributor+ Stored XSS (`131743`, `129012`).

---

### `V8-FND-09` — `Image Optimizer 1.7.7` Path-Traversal Arbitrary File Deletion (`CVE-2026-109889`)
- **Severity:** `P1` (`CVSS 4.0: 5.9 Med` / `CVE v3.1: 6.8`) | **Strength:** `E2`/`E3` (Live `readme.txt` Verified Twice)
- **Hard Proof (`EVD-026` + `EVD-V8-005`):**
  - `HEAD https://www.srgit.com/wp-content/plugins/image-optimization/readme.txt` on `2026-12-03T15:01+05:30` -> `200 OK`, `Content-Length: 16305`, `Last-Modified: Tue, 06 Oct 2026 11:59:58 GMT` (`Stable tag: 1.7.7` in `EVD-026`). Matches `CVE-2026-109889` (`<= 1.7.7`, fixed `1.7.8`).

---

### `V8-FND-10` — Contact Form 7 `wpcf7-f2548` Lacks Anti-Bot Challenge + `CF7 6.1.7` (`CVE-2026-120406`)
- **Severity:** `P1` (`CVSS 4.0: 6.3 Med` / `CVE v3.1: 3.7`) | **Strength:** `E2`/`E3` (Live Chrome DOM Confirmed)
- **Hard Proof (`EVD-010-home.html` + `EVD-V8-003`):**
```html
<form action="/#wpcf7-f2548-p4203-o1" method="post" class="wpcf7-form init" aria-label="Contact form" novalidate="novalidate" data-status="init">
```
  - `EVD-V8-003` (`dom_audit.forms`): `"captcha_or_turnstile": false`; `EVD-018`: `styles.css?ver=6.1.7` & `index.js?ver=6.1.7` (`< 6.2.5`).

---

### `V8-FND-11` — Sibling Malware Detections (`srgit.in`, `ar.srgit.com`) + Unpinned `studioux.in` CSS / `unpkg.com` CORB / `0` SRI / `noopener`
- **Severity:** `P1` (`CVSS 4.0: 2.3 Low`) | **Strength:** `E3` (Live VT MCP + Live Chrome Console + Raw HTML)
- **Hard Proof 1 — VirusTotal (`EVD-V8-001`):**
  - `srgit.in` (`2026-11-26T15:50:08Z`): **`{"malicious": 3, "suspicious": 2, "undetected": 35, "harmless": 52}`** (referenced in live `/robots.txt` `EVD-V8-003` and `wp/v2/users` `admin` `"url"`!).
  - `ar.srgit.com` (`2026-05-07T11:47:42Z`): **`{"malicious": 1, "suspicious": 0, "undetected": 34, "harmless": 57}`**.
  - `srgit.com`, `www.srgit.com`, `studioux.in`, `91.232.125.62` are **`0/92` clean**; `https://studioux.in/mockupdesign/style.css` is `not_found_404` (`Unknown`).
- **Hard Proof 2 — Live DOM & Console (`EVD-010-home.html` + `EVD-V8-003`):**
  - `@import url("https://studioux.in/mockupdesign/style.css");` (returns `200 LiteSpeed`).
  - `<script src="https://unpkg.com"></script>` -> triggers **`1 CORB (Cross-Origin Read Blocking) issue`** in live Chrome `158`.
  - **`scripts_count: 41`, `scripts_with_sri: 0`**, **`target_blank_total: 17`, `target_blank_missing_noopener: 17`**, and **`8` browser CORS errors** loading `https://srgit.com/wp-content/uploads/elementor/google-fonts/fonts/*.woff2` from `https://www.srgit.com/`.

---

### `V8-FND-12` — `Ultimate Addons for Elementor 1.36.41` Stored XSS (`CVE-2026-66688`)
- **Severity:** `P1` (`CVSS 4.0: 2.1 Low`) | **Strength:** `E2`
- **Hard Proof (`EVD-018` + `EVD-V8-002`):** `ultimate-elementor/assets/min-js/uael-frontend.min.js?ver=1.36.41` matches `<= 1.45.2` (fixed `1.45.2.1`) for Contributor+ Stored XSS.

---

### `V8-FND-13` — Permissive REST CORS Reflection (`Origin` & `Origin: null` + `ACAC: true`)
- **Severity:** `P2` (`CVSS 4.0: 2.1 Low`) | **Strength:** `E3` (Live `curl.exe` Raw Headers)
- **Hard Proof (`EVD-V8-005-live-curl-and-caa.json`, `2026-12-03T09:31:37–40Z` verbatim):**
```http
HTTP/1.1 200 OK
Date: Thu, 03 Dec 2026 09:31:37 GMT
Access-Control-Allow-Headers: Authorization, X-WP-Nonce, Content-Disposition, Content-MD5, Content-Type
Access-Control-Allow-Origin: https://untrusted-audit-check.example
Access-Control-Allow-Methods: OPTIONS, GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Credentials: true
```
```http
HTTP/1.1 200 OK
Date: Thu, 03 Dec 2026 09:31:39 GMT
Access-Control-Allow-Origin: null
Access-Control-Allow-Credentials: true
```
  - Also confirmed identical reflection on `HTTP/1.1 401 Unauthorized` (`/wp-json/wp/v2/users/me` at `09:31:40Z`).

---

### `V8-FND-14` — Absent Public HTTP Security Headers (`HSTS`, `CSP`, `XFO`, `XCTO`, `Referrer-Policy`, `Permissions-Policy`)
- **Severity:** `P2` (`CVSS 4.0: 2.1 Low`) | **Strength:** `E3` (Live Chrome + Python Redirects)
- **Hard Proof (`EVD-V8-003` + `EVD-V8-006`):**
  - `GET https://srgit.com/` -> `301` -> `GET https://www.srgit.com/` -> `200`: `"security_headers_present": []` (`Date`, `Server: Apache`, `Content-Type`, `Content-Encoding: gzip`, `Vary` only).
  - `http://srgit.com/` & `http://www.srgit.com/` -> `301` -> `https://www.srgit.com/` with `"hsts": null`.

---

### `V8-FND-15` — Reconnaissance & Hardening Hygiene Gaps
- **Severity:** `P3` (`CVSS 4.0: 0.0 Info`) | **Strength:** `E3` (Live Chrome + `curl.exe` + UDP DNS + TLS)
- **Hard Proofs Captured Live (`2026-12-03`):**
  - **Public Info Files (`EVD-V8-005`, `006`):** `/readme.html` -> `200 OK` (`7,407` B); `/license.txt` -> `200 OK` (`19,903` B); `/wp-links-opml.php` -> `200 OK` (`WordPress/7.1.5`); `/wp-cron.php` `HEAD` -> `200 OK`; `4` plugin `readme.txt` files (`200 OK`); `/.well-known/security.txt` & `/security.txt` -> `404`.
  - **Public REST Leaks (`EVD-V8-003`):** `/wp-json/wp/v2/elementor_snippet` -> `200 OK` (snippet ID `16688`); `/wp-json/wp/v2/search?search=test` -> `200 OK` (exposes internal `?elementor_library=testimonials` ID `12915`).
  - **DNS `CAA` & `DNSSEC` Missing (`EVD-V8-004`, `005`):** Raw UDP `Type 257` `CAA` query to `sunrise.earth.orderbox-dns.com` & `8.8.8.8` -> `"rcode": 0, "ancount": 0, "nscount": 1, "bytes": 97`; DNSSEC DS negative NSEC3 proof.
  - **Shared `9`-SAN Control-Plane Certificate (`EVD-V8-006`):** Let's Encrypt `CN=webmail.srgit.com` (SHA-256 `7dc7d8b96d70ba3193120c6a8d1dce891f5dc3a381f35e5e1e7682d4241f45a9`) binds `autoconfig`, `autodiscover`, `cpanel`, `cpcalendars`, `cpcontacts`, `webdisk`, `webmail` alongside `srgit.com` & `www.srgit.com`.

---

## 2. Unverified / Halted Risks (`V8-UNK-01` to `V8-UNK-09`) — Proof of Discovery & Blocker

- **`V8-UNK-09` — Dual *The Plus Addons* (`Free` + `Pro`) Obscured Version (`EVD-015-services.html`):**
```text
wp-content/plugins/the-plus-addons-for-elementor-page-builder/assets/css/main/heading-title/plus-ht-style-2.css?ver=1796066535
wp-content/plugins/theplus_elementor_addon/assets/js/main/general/plus-animation-load.min.js?ver=1796066535
```
  - Exact build obscured by `?ver=1796066535`; `readme.txt` retrieval gated by hosting JS anti-bot challenge (`EVD-V8-006`).
- **`V8-UNK-01..08`:** Remaining `131` static `GET` routes halted cleanly on `EVD-V8-006` JS anti-bot trigger; `CookieYes` (`cookiez`) version (`cookie-law-info/readme.txt` `404`); `7` custom `1.0.0` add-ons; and `R2`/`R3`/Corpus/SIEM/Internal scopes (`no creds/staging/logs`).

---

## 3. Verified Positive Security Controls (`Hard Proof`)

| Control | Verbatim Proof |
|---|---|
| **`TLSv1.3` Default & Legacy `TLSv1.0/1.1` Rejected (`EVD-V8-006`)** | Default: `["TLS_AES_256_GCM_SHA384", "TLSv1.3", 256]`; `TLSv1_0` & `TLSv1_1`: `{"accepted": false, "error": "SSLError: [SSL: NO_CIPHERS_AVAILABLE]"}` |
| **`/xmlrpc.php` Blocked (`EVD-V8-006`)** | `GET https://www.srgit.com/xmlrpc.php` -> `403` (`239` B): `<h1>Forbidden</h1> <p>You don't have permission to access this resource.</p>` |
| **`46` Sensitive REST Endpoints Enforced (`EVD-V8-003`)** | Live Chrome `fetch()` confirmed `401/403/404` on `/angie/v1/super-admin/{status,list,read}`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/*`, `/elementor/v1/*`, `/oembed/1.0/proxy`, `/wp-block-editor/v1/url-details`, `/yoast/v1/file_size`, `/wp/v2/{plugins,themes,settings,users/1/application-passwords}` |
| **Sensitive-Path JS Anti-Bot Gate (`EVD-V8-006`)** | Triggered immediately at `uploads_dir` after `debug.log`/`.git/HEAD`/`wp-config.php{~,.bak}` (`404`): `~12.1 KB` HTML with `<script nonce="..."> (function(){ setTimeout(function(){ window.location.reload();` |
| **WordPress `7.1.5` Currency & `debug.log`/`.git` Clean (`EVD-V8-006`)** | `wp-content/debug.log`, `.git/HEAD`, `wp-config.php~`, `wp-config.php.bak` all returned `404` (`16,384` B WP 404 page); `www.srgit.com` `0/92` clean on VT (`EVD-V8-001`) |
