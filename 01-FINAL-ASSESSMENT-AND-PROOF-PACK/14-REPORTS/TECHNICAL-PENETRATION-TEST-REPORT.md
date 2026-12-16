# Document 2 — Technical Penetration Testing Report (`14-REPORTS/TECHNICAL-PENETRATION-TEST-REPORT.md`)

> **Scope & Environments (`01-SCOPE-ASSETS/`):** Production `R1` Unauthenticated External (`AST-001` `https://srgit.com/`, `AST-002` apex DNS, `AST-003` `https://www.srgit.com/`), Passive Third-Party OSINT (`EVD-V19-001..004`), Local Tool/Schema Audit (`EVD-V19-006..008`). Authenticated `R2` and staging `R3–R5` tests are explicitly unexecuted due to missing test identities and staging infrastructure (`BLK-02`, `BLK-03`).

---

## 1. Architecture, Assets, & Trust Boundaries

- Authoritative details reside in [ASSET-REGISTER.csv](../01-SCOPE-ASSETS/ASSET-REGISTER.csv), [TRUST-BOUNDARY-MAP.md](../01-SCOPE-ASSETS/TRUST-BOUNDARY-MAP.md), and [DATA-FLOW-MAP.md](../01-SCOPE-ASSETS/DATA-FLOW-MAP.md).
- **Verified Live Stack (`EVD-V19-001..005` + `EVD-V8-003/006`):** `91.232.125.62` (Apache) serving WordPress `7.1.5`, Theme `hello-elementor 3.4.6`, `22`+ plugin components, `421` REST routes (`21` namespaces), OrderBox NS (`SOA 2026011403`), Let's Encrypt `TLSv1.3` (`9`-SAN cert binding `cpanel`/`webmail` alongside `www.srgit.com`, `notAfter Jan 30 2027`). Connected Antigravity Cloudflare (`<ASSESSOR_ACCOUNT_EMAIL>`) and GitHub (`<CONNECTED_ASSESSOR_GITHUB>`) hold `0` SRGIT zones and `0` SRGIT web repos (`EVD-V19-008`).

---

## 2. Domain Technical Verification Results

### 2.1 DNS, Mail & Edge Hardening (`03-R1-EXTERNAL/`)
- **Live Failures (`E3`):** `srgit.com` expires **`2026-12-19T13:31:56Z`** (`EVD-V19-001`); dual conflicting `v=spf1` records (`PermError`), absent `_dmarc`, absent `CAA` (`ancount=0`), unsigned DNSSEC (`delegationSigned: false`) (`EVD-V19-002/002B`); zero public HTTP security headers across `https://srgit.com/` -> `301` -> `https://www.srgit.com/` (`EVD-V8-003`, `EVD-V8-006`).
- **Live Enforced Controls (`E3`):** `TLSv1.3` active (`TLSv1.0/1.1` rejected), `/xmlrpc.php` returns `403`, `.git/HEAD`, `wp-content/debug.log`, `wp-config.php~`, `wp-config.php.bak` return `404`, and host JS anti-bot gate triggers cleanly on sequential sensitive-path probes (`EVD-V8-006`).

### 2.2 WordPress, Components & Vulnerability Applicability (`04-`, `05-`)
- **24 Component Rows Audited** (`COMPONENT-INVENTORY.csv`) against `25` CVEs in `EVD-V12-001` & fresh `EVD-V19-004` (`ADVISORY-APPLICABILITY-MATRIX.csv`):
  - **Applicable Version Matches (`E2`):** `elementor-pro 4.2.1` (`<= 4.2.1` `CVE-2026-32475` fixed `4.2.2`, **public upload input `0/54` disproved on crawled sitemap**); `megamenu 3.10.6` (`<= 3.10.10` `CVE-2026-134992` fixed `3.10.11`) + legacy `megamenu-pro 2.4.2`; `wordpress-seo-premium 26.8` (`CVE-2026-120413 < 28.9`, `CVE-2026-10821 < 27.6.1`, `1293`, `3427`); `elementor 4.2.3` (`CVE-2026-11905` fixed `4.2.4` + XSS fixed `4.3.6`; false-positive guard `CVE-2026-62062` `4.3.0-4.3.1` verified NOT affected); `premium-addons-for-elementor 4.11.117`; `ultimate-elementor 1.36.41`; `image-optimization 1.7.7` (`CVE-2026-109889` fixed `1.7.8`); `contact-form-7 6.1.7` (`< 6.2.5`).
  - **Unverified Versions (`BLK-01`/`07`):** `theplus_elementor_addon` (`?ver=1796066535`), `cookie-law-info`, and `7` `1.0.0` custom add-ons (`WORDPRESS-CONTROL-MATRIX.csv`).

### 2.3 API, Authorization, Identity & Business Logic (`06-`, `07-`, `08-`)
- **REST Inventory (`API-ROUTE-INVENTORY.csv`):** `421` routes across `21` namespaces; **`73` routes directly mapped** to live `R1` responses (`EVD-026` + `EVD-V8-003` + `EVD-V8-005`). `46` sensitive routes (including `/angie/v1/super-admin/{status,list,read}`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/*`, `/elementor/v1/*`, `/wp/v2/settings`, `/users/1/application-passwords`) returned `401/403/404`.
- **Exposed REST/CORS Behavior (`E3`):** `/wp/v2/users?per_page=100` (`200 OK`, `admin`), `/wp/v2/search?search=test` (`200`, internal template ID `12915`), `/wp/v2/elementor_snippet` (`200`, ID `16688`), `/yoast/v1/get_head` (`200`, v26.8), and `OPTIONS`/`GET` REST responses reflect arbitrary `Origin` + `Origin: null` with `Access-Control-Allow-Credentials: true` (`EVD-V8-005`). Role-matrix tests (`ROLE-OBJECT-PROPERTY-MATRIX.csv`) and `BL-02..BL-07` (`BUSINESS-FLOW-MATRIX.csv`) remain `BLOCKED` without `R2` synthetic identities (`BLK-02`).
- **Identity (`07-IDENTITY/`):** `admin` disclosed across `5` vectors (`EVD-V8-003`); `wp-login.php` shows `has_mfa_or_captcha_hint: false`; `authorize-application.php` returns `302` redirect to login; lockout/MFA/recovery checks blocked cleanly (`BLK-02`, `BLK-10`).

### 2.4 Infrastructure & Supply Chain (`09-`)
- `EVD-V8-003` + `EVD-V19-003`: Live homepage DOM injects `@import url("https://studioux.in/mockupdesign/style.css")` (`studioux.in` root `0/92`, CSS URL `404 Unknown`), bare `<script src="https://unpkg.com"></script>` causing Chrome CORB, `0/41` SRI attributes, `17/17` `target="_blank"` without `noopener`, `8` font CORS errors, and links pointing to VT-flagged `srgit.in` (`3 mal/2 susp`).

---

## 3. Tool Limitations & Untested Work
- **Skipped by User Safe Constraint & V12 RoE (`BLK-10`):** Exploitation (`sqlmap`, `msfconsole`, `msfvenom`), brute-force/password tools (`hydra`, `john`, `hashcat`), and active scanners/fuzzers (`wpscan`, `nuclei`, `ffuf`, `wfuzz`, `dalfox`, `xsser`).
- **Blocked by Missing Inputs (`BLK-01..09`):** `348/421` REST routes unprobed (`R2` auth/JS gate), `131` halted static routes, `R2` role BOLA/BFLA tests, `R3` staging upload/XSS/`.htaccess`/delete canaries, `BLK-04` SIEM/IR log review.
