# External Attack Surface Map — SRGIT (`https://srgit.com/`)

## 1. Visual Topology

```mermaid
flowchart TD
    Attacker["External Unauthenticated Attacker"] -->|HTTP/HTTPS| Edge["Apache + Hosting Anti-Bot WAF Challenge<br/>(69.167.168.8 - Liquid Web / cPanel)"]
    Attacker -->|DNS / SMTP Spoof| DNS["OrderBox DNS (DNSSEC Unsigned)<br/>Duplicate SPF + Missing DMARC"]
    Attacker -->|Browser Supply-Chain| ExtDeps["External Browser Loads:<br/>studioux.in CSS + unpkg.com JS + jsDelivr"]

    Edge -->|"301 WordPress"| Canon["https://www.srgit.com/<br/>WordPress 7.1.5 + Hello Elementor 3.4.6"]
    Edge -.->|"403 Blocked"| XMLRPC["/xmlrpc.php"]
    Edge -->|"Login UI"| Admin["/wp-login.php & /wp-admin/<br/>(XFO/CSP protected)"]

    Canon --> PublicPages["Public Pages & Drafts<br/>(/, /contact-us, /home-changes/, /home-2-2/)"]
    Canon --> Forms["Contact Form 7 (ID 2548)<br/>No visible CAPTCHA/Turnstile"]
    Canon --> REST["/wp-json/ (421 Routes, 21 Namespaces)<br/>wp/v2/users (200 OK), angie/v1, mcp, cf7"]
    Canon --> SEO["/robots.txt -> srgit.in<br/>/author-sitemap.xml -> /author/admin/"]

    OtherSub1["ar.srgit.com -> 45.81.23.22 (NL)<br/>cpanel / webmail / webdisk -> 69.167.168.8<br/>su.srgit.com -> 45.81.23.33"] -.->|"DISCOVERED_UNVERIFIED<br/>(Pending Scope Confirmation)"| Attacker
    Sibling["srgit.in -> 91.232.125.62 (VT: 3 Malicious)"] -.->|"Referenced in robots.txt & OG metadata"| Canon
```

## 2. Scope & Ownership Confidence Register

| Asset Group | Scope Classification | Confidence | Operational Status |
|---|---|---|---|
| `https://srgit.com/` & `https://www.srgit.com/` | `IN_SCOPE_CONFIRMED` | HIGH | Active WordPress 7.1.5 production site on `69.167.168.8` |
| `srgit.com` DNS / Email Posture | `IN_SCOPE_CONFIRMED` | HIGH | OrderBox DNS (`sunrise.*.orderbox-dns.com`); passive DNS/MX/SPF/DMARC/DKIM assessed |
| `cpanel`, `webmail`, `webdisk`, `autoconfig`, `autodiscover`, `cpcalendars`, `cpcontacts` `.srgit.com` | `DISCOVERED_UNVERIFIED` | MEDIUM | Observed via `crt.sh` & DNS on `69.167.168.8`; admin/hosting surfaces excluded pending explicit owner authorization |
| `ar.srgit.com` (`45.81.23.22`) & `su.srgit.com` (`45.81.23.33`) | `DISCOVERED_UNVERIFIED` | MEDIUM | Observed in `crt.sh` & DNS; separate infrastructure; minor VT IP flags; excluded pending owner confirmation |
| `srgit.in` (`91.232.125.62`) | `DISCOVERED_UNVERIFIED` | MEDIUM | Referenced in `www.srgit.com/robots.txt`, `og:image`, and Yoast `sameAs`; VT domain flags `3 malicious, 2 suspicious`; excluded pending owner confirmation |
| `studioux.in` (`91.232.125.62`) | `THIRD_PARTY_EXCLUDED` | HIGH | External CSS `@import` on homepage; shares IP & NS with `srgit.in`; excluded from active testing |
| `mail.srgit.com` (`ghs.google.com`), Google Workspace, M365, Titan Email, CDNs (`unpkg.com`, `cdn.jsdelivr.net`) | `THIRD_PARTY_EXCLUDED` | HIGH | External third-party providers; excluded from active testing |
| Co-hosted tenants on `69.167.168.8` (`host.creativethemes.co.in.`) | `OUT_OF_SCOPE_CONFIRMED` | HIGH | Shared hosting infrastructure; strictly out of scope |

## 3. Immediate Attack Surface Takeaways

1. **Email Authentication & Phishing Exposure:** Duplicate SPF records (`PermError`) + absent DMARC policy leaves `srgit.com` completely exposed to direct header-`From:` domain spoofing (`ceo@srgit.com`, `contact@srgit.com`, `payment@srgit.com`).
2. **WordPress Username & Metadata Leakage:** Three independent unauthenticated channels (`/wp-json/wp/v2/users`, `/?author=1`, `/author-sitemap.xml`) confirm username `admin`, while `readme.html`, `license.txt`, and `window.angiePlugin` expose core/plugin artifacts.
3. **Client-Side Supply-Chain & Header Gaps:** Public pages lack CSP, HSTS, `X-Frame-Options`, `X-Content-Type-Options`, and `Referrer-Policy`, while loading an unpinned bare `<script src="https://unpkg.com">`, unverified external CSS from `studioux.in`, and cross-domain OpenGraph/robots references to `srgit.in` (flagged by 3 VT engines).
4. **High-Privilege AI/MCP & Addon Plugin Attack Surface:** 18+ active WordPress plugins including `angie` (`1.1.19`), `elementor-mcp-composer` (`1.0.19`), `ultimate-elementor` (`1.36.41`), `premium-addons-for-elementor` (`4.11.117`), `elementor-pro` (`4.2.1`), `contact-form-7` (`6.1.7`), and `megamenu`/`megamenu-pro` create significant historical and architectural vulnerability surface.
5. **Defensive Controls Observed:** `/xmlrpc.php` returns `403 Forbidden`, `/wp-login.php` enforces `X-Frame-Options: SAMEORIGIN`, `CSP: frame-ancestors 'self'`, and `Secure; HttpOnly` test cookies; directory listings are disabled on `plugins`/`themes`/`uploads`; TLS 1.0/1.1 are disabled; and an edge anti-bot challenge (`One moment, please...`) triggers on sensitive-path probes (`wp-config.php.bak`) and high-frequency REST queries.
