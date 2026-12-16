# Engagement Scope & Authorization Register (V2 Independent Assessment)

> **Stage 2 Governance Record (`main_prompt2.md` §§3, 3.1, 4, 14):** Established prior to executing any Mode B authorized validation checks. All existing V1 deliverables (`00-ENGAGEMENT` through `10-RETEST`) are preserved intact without modification.

## 1. Authorization Register (`§3.1`)

| Field | Verified Engagement Detail |
|---|---|
| **Primary domain** | `https://srgit.com/`, canonical `https://www.srgit.com/`, and apex DNS zone `srgit.com` (`AST-001`..`AST-003`) |
| **Additional assets** | **None explicitly authorized.** Related domains/subdomains (`srgit.in`, `ar.srgit.com`, `su.srgit.com`, `cpanel.srgit.com`, `webmail.srgit.com`, `webdisk.srgit.com`, `autoconfig.srgit.com`, `autodiscover.srgit.com`, `cpcalendars.srgit.com`, `cpcontacts.srgit.com`) remain **out of active test scope** (passive DNS/CT/RDAP only unless explicit written owner approval is granted). Third-party infrastructure (`studioux.in`, `unpkg.com`, `cdn.jsdelivr.net`, `fonts.googleapis.com`, Google Workspace, Microsoft 365, Titan Email) and co-hosted neighbors on `69.167.168.8` are **strictly excluded**. |
| **Environment** | Live Production (`https://www.srgit.com/`, Apache on `69.167.168.8`) |
| **Assessment owner** | CEO of SRGIT (original assessment sponsor and authorizer per `00-ENGAGEMENT/authorization.md`) |
| **Allowed assessment** | **Mode A** (Independent Security Review & OSINT/Advisory Analysis) and **Mode B** (Safe, Non-Destructive Read-Only Production Validation: DNS/RDAP/CT/TLS, HTTP header & cookie inspection, unauthenticated read-only REST/feed/DOM/sitemaps verification, non-executing benign query reflection checks, safe CORS Origin/OPTIONS checks). **Mode C (Staging Validation)** is **NOT AVAILABLE** (no isolated staging environment provided). |
| **Test accounts** | **None provided** (External Unauthenticated Black-Box perspective). Zero real-account password spraying, credential stuffing, or password-reset triggering is permitted. |
| **Test data** | Strictly benign, non-executing alphanumeric canary tokens (read-only URL parameters only); synthetic untrusted `Origin` headers. Zero production Contact Form 7 spam/lead submissions or database mutations permitted. |
| **Testing window** | `2026-12-02` (`22:25` IST onward; following initial baseline capture at `14:50`–`15:55` IST) |
| **Restrictions** | Prohibited: DoS/stress floods, brute-force logins, file uploads, code execution, server modifications, WAF/CAPTCHA/anti-bot bypasses, accessing/retaining real customer PII or private drafts, expanding scope to `srgit.in`/`ar.srgit.com`/`su.srgit.com` or shared neighbors, and submitting private client secrets to third-party services. *(Note: Typographical omissions in the V2 prompt template that omitted "not" on forbidden actions are explicitly overridden in favor of strict legal, ethical, and safety non-destruction rules.)* |
| **Emergency contact** | SRGIT Executive Sponsor / `contact@srgit.com` / `+91 761 4031437` |
| **Stop conditions** | Immediate halt on `5xx` availability degradation, unexpected private data/credential exposure, active blocking/CAPTCHA challenge requiring bypass, or ambiguity over asset ownership. |

---

## 2. Assessment Mode Boundaries (`§4`)

| Mode | Availability | Permitted Operations in V2 Assessment |
|---|---|---|
| **Mode A — Independent Security Review** | **Active** | Re-checking V1 reports & raw artifacts, verifying CVE records/ranges via official NVD/CVE/vendor sources, analyzing WordPress architecture, mapping trust boundaries, passive DNS/RDAP/CT inspection. |
| **Mode B — Authorized Production Validation** | **Active (Strict Read-Only)** | Revalidating authoritative DNS (`OrderBox NS`), HTTP headers, cookies, REST API access control across newly discovered namespaces, `/oembed/1.0`, `/feed/`, `/wp-login.php` DOM controls, `OPTIONS` CORS, and remaining category/author archive URLs at paced intervals (`>= 1.8s`). |
| **Mode C — Controlled Staging Validation** | **UNAVAILABLE** | Isolated staging PoCs (Elementor Pro upload PoC, stored XSS triggers, post-auth Yoast `.htaccess` injection, authenticated role/authorization matrix, active form flooding/mailbox DMARC receipt verification) **cannot be executed** and are explicitly documented as **Unproven / Mode C Required**. |

---

## 3. Tool & MCP Capability Governance Status (`§14`)

| Tool / Integration | Connected & Approved? | Role in V2 Assessment & Recorded Limitations |
|---|---|---|
| **`tavily` MCP** (`tavily_search`, `tavily_extract`) | **Connected & Approved** | Public CVE/advisory verification, WordPress 7.1.5+ release verification (no confidential client payloads submitted). |
| **`github` MCP** | **Connected & Approved** | Public repository/exposure checks (used in V1; re-referenced accurately). |
| **`gemini-api_gemini-api-docs` MCP** | **Connected** | Gemini docs only (not applicable to target web testing). |
| **Local CLI (`curl.exe`, PowerShell `Resolve-DnsName`, Python `3.11` + `ssl` + `cvss` venv)** | **Connected & Approved** | Direct TLS, authoritative DNS, DoH (`1.1.1.1`/`8.8.8.8`), RDAP, HTTP header/cookie/REST verification, SHA-256 hashing, FIRST CVSS v4.0 calculation. |
| **`chrome-devtools` MCP** | **NOT CONNECTED** | Absent from live `<mcp_servers>`; live headless browser JS execution/CSP violation/DOM event telemetry could not run via MCP (substituted with HTTP/HTML/JS static & header analysis). |
| **`google-developer-knowledge` MCP** | **NOT CONNECTED** | Installed plugin skill present; MCP server requires credentials/session activation (not needed for WordPress target). |
| **`virustotal` MCP** | **DISCONNECTED (Sign-in expired)** | V1 already captured `2026-12-02` passive reports for `srgit.com`, `69.167.168.8`, `srgit.in`, `45.81.23.22`, `45.81.23.33`; fresh live VirusTotal re-query is blocked until token re-authentication. |
| **`nmap`, `wpscan`, `nuclei`, `testssl.sh`** | **UNAVAILABLE** | Not installed; network port enumeration beyond HTTPS/TLS and signature scanning remain unexecuted. |
