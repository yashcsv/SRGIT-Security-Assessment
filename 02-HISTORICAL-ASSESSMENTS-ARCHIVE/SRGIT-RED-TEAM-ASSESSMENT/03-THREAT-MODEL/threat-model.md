# Threat Model & Modeled Architecture Analysis — SRGIT (`https://srgit.com/`)

## 1. Modeled Internal Architecture & Explicit Assumptions

Because this is an external black-box assessment without access to server configurations, PHP source code, or database schemas, the internal architecture below is **explicitly modeled from observed external signals** (`main_prompt.md` §10). Every assumption is separated from verified observations.

```mermaid
flowchart LR
    subgraph Zone0["Zone 0: Untrusted External Internet"]
        Visitor["Visitor / Unauthenticated Attacker"]
        MailExt["External SMTP Relays / Recipients"]
        ThirdParty["External CDNs / External Domains<br/>(unpkg.com, jsdelivr, studioux.in, srgit.in)"]
    end

    subgraph Zone1["Zone 1: Edge / Hosting Security Boundary (69.167.168.8)"]
        WAF["Apache + Hosting Anti-Bot Challenge<br/>(XML-RPC 403 block, JS challenge on sensitive probes)"]
    end

    subgraph Zone2["Zone 2: Web Application Tier (Inferred Shared/cPanel LAMP)"]
        WP["Apache + PHP-FPM / mod_php (Inferred)<br/>WordPress 7.1.5 + 18+ Plugins"]
        CF7["Contact Form 7 (6.1.7) -> SMTP/Mail Relay (Inferred)"]
        REST["REST API (/wp-json/) + AJAX (admin-ajax.php)<br/>Angie 1.1.19 + MCP Composer 1.0.19"]
    end

    subgraph Zone3["Zone 3: Persistence & Admin Control Plane (Inferred)"]
        DB[("MySQL / MariaDB (Inferred from WP + OSINT)<br/>wp_users, wp_options, wp_posts")]
        FS[("Server Filesystem (Inferred)<br/>wp-content/uploads, .htaccess, wp-config.php")]
        CPanel["cPanel / WHM (69.167.168.8) & wp-admin"]
        MailAuth["OrderBox DNS + Google Workspace MX + M365 + Titan"]
    end

    Visitor -->|HTTPS| WAF
    WAF --> WP
    WP --> CF7
    WP --> REST
    WP <--> DB
    WP <--> FS
    CF7 -.->|Outbound Mail| MailExt
    Visitor -.->|Loads External Assets| ThirdParty
    CPanel --> FS
    MailAuth -.->|DNS Auth Policy| MailExt
```

### Key Architectural Assumptions (Marked as `Inferred`)
1. **PHP + MySQL Backend (`Inferred`):** WordPress `7.1.5` running on Apache (`EVD-005`) implies PHP runtime and MySQL/MariaDB persistence on the Liquid Web cPanel host (`69.167.168.8`), corroborated by passive tech metadata.
2. **Outbound Mail Routing (`Inferred`):** Contact Form 7 (`wpcf7-f2548`) likely dispatches inquiry emails via PHP `mail()` or SMTP (Google Workspace or local cPanel Exim/Titan relay) to `contact@srgit.com`.
3. **Authentication & Session Store (`Inferred`):** Admin authentication via `/wp-login.php` sets HMAC-signed WordPress cookies backed by `wp_users` and `wp_usermeta` session tokens. Only user ID `1` (`admin`) is confirmed via public REST/author enumeration.
4. **Hosting WAF / Anti-Bot Layer (`Observed` + `Inferred`):** Observed `One moment, please...` JS challenge (`cf-edge-cache: no-cache`) on `/wp-config.php.bak` and rapid REST calls indicates a hosting/proxy anti-bot defense (likely Imunify360 WebShield or edge protection) sitting in front of WordPress.
5. **AI / MCP Integration Layer (`Observed` + `Inferred`):** Active namespaces `angie/v1` (`1.1.19`), `elementor-mcp-composer/v1.0.19`, `mcp`, and `wp-abilities/v1` indicate installed AI builder/MCP server extensions; whether external MCP tokens or Elementor Cloud accounts are active is `Unknown` without admin access.

## 2. Trust Boundaries

| Boundary ID | Boundary Description | Controls Expected | Observed External Posture |
|---|---|---|---|
| `TB-01` | Internet Client -> Edge / Apache HTTP | TLS 1.2/1.3, HSTS, Security Headers, WAF | TLS 1.2/1.3 enforced; XML-RPC blocked (403); **HSTS/CSP/XFO/XCTO absent on public front-end** |
| `TB-02` | Anonymous Visitor -> WordPress Public Pages & Search | Output escaping, safe redirects, sanitized widgets | Search (`?s=`) & 28+ Elementor pages exposed; leftover draft pages published |
| `TB-03` | Anonymous Visitor -> Contact Form 7 & REST/AJAX APIs | Nonce/rate-limit/CAPTCHA, strict `permission_callback`, input validation | No visible CAPTCHA/Turnstile on CF7 form; `/wp/v2/users` unauthenticated (200 OK); 421 REST routes exposed |
| `TB-04` | Browser Context -> Third-Party External Assets | Subresource Integrity (SRI), pinned CDN versions, CSP `script-src`/`style-src` | **Bare `https://unpkg.com` script, `studioux.in` external CSS, and `srgit.in` references without SRI or CSP** |
| `TB-05` | Unauthenticated Internet -> `/wp-login.php` & `/wp-admin/` | Strong credentials, MFA, login throttling, hidden usernames | `wp-login.php` sets `XFO: SAMEORIGIN` and `Secure; HttpOnly` test cookie; **username `admin` publicly leaked via 3 channels** |
| `TB-06` | External Mail Sender -> Email Receivers (`@srgit.com`) | Valid single SPF, DKIM alignment, DMARC `p=reject` | **Duplicate SPF (`PermError`) + absent DMARC enables exact-domain `From:` spoofing** |

## 3. Threat Actor & Adversary Profiling (`main_prompt.md` §6)

| Threat Actor Category | Motivation | Likely Objectives vs. SRGIT | Common Entry Points | Applicable MITRE ATT&CK | Defensive Controls |
|---|---|---|---|---|---|
| **Automated Scanning Bots** | Opportunistic compromise (web shells, spam, SEO poisoning, cryptomining) | Mass-scan WordPress plugins (`elementor-pro <= 4.2.1`, `megamenu <= 3.10.10`), `/wp-login.php` `admin` brute-force | Public HTTP endpoints, Elementor/CF7 forms, `wp-login.php` | `T1595.002` (Vulnerability Scanning), `T1190` (Exploit Public-Facing App), `T1110` (Brute Force) | Patch plugins immediately, rate-limit `wp-login.php`, block user enumeration, WAF virtual patching |
| **Opportunistic Cybercriminals / Phishing & BEC Actors** | Financial gain, invoice fraud (`payment.srgit.com` / `contact@srgit.com`), credential harvesting | Spoof `@srgit.com` emails to clients/vendors/staff; abuse unprotected CF7 quote forms | Email DNS (`srgit.com` SPF PermError + no DMARC), M365/Google Workspace login portals | `T1566` (Phishing), `T1586.002` (Email Accounts), `T1656` (Impersonation) | Merge single valid SPF record, publish DMARC (`p=quarantine` -> `p=reject`), enable M365/Google MFA |
| **Data-Theft / Recon Actors** | Reconnaissance, metadata harvesting, targeting SRGIT client projects | Harvest user accounts (`admin`), unpublished post metadata (`yoast/v1/get_head`, `cf7` special mail tags), draft pages | REST API (`/wp/v2/users`, `/yoast/v1/get_head`), sitemaps, `readme.html` | `T1592` (Gather Victim Host Info), `T1589` (Gather Victim Identity Info), `T1213` | Restrict REST `users` & metadata endpoints, remove `author-sitemap.xml`, delete `readme.html` & draft pages |
| **Supply-Chain / Third-Party Integration Attackers** | Persistence, drive-by script injection, client session hijacking | Compromise external CSS/script dependencies (`studioux.in`, `unpkg.com`, `srgit.in`) loaded by `www.srgit.com` visitors | External `<script>` / `@import` CSS / `og:image` references | `T1195.002` (Compromise Software Supply Chain), `T1189` (Drive-by Compromise) | Self-host CSS/JS, remove bare `unpkg.com` tag, enforce SRI & strict CSP |
| **Website Defacement / Hacktivist Actors** | Reputational harm against B2B tech agency | Deface homepage/portfolio or alter service pages via admin takeover or XSS/plugin flaw | `/wp-login.php` (`admin`), vulnerable plugins, XSS -> admin session theft | `T1491.002` (External Defacement), `T1078` (Valid Accounts) | MFA on `admin`, rename/protect login, eliminate XSS vectors, patch Elementor/Max Mega Menu |
| **Malicious Insiders / Lower-Privileged Authors** | Privilege escalation, persistence, data access | Escalate Contributor/Author account via Yoast/Elementor/UAE/Premium Addons stored XSS or `.htaccess` injection (`CVE-2026-10821`) | WordPress dashboard / Gutenberg / Elementor editor | `T1068` (Exploitation for Privilege Escalation), `T1059` | Patch all plugins, enforce least-privilege roles, set `DISALLOW_FILE_EDIT`, monitor `.htaccess` |
