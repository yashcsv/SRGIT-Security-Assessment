# SRGIT V11 — Internal Trust Boundary & Shared Infrastructure Review (`V11_INTERNAL_TRUST_BOUNDARY_REVIEW.md`)

> **Mandate (`SRGIT V11 §3 Phase 5 & §10`):** Maps trust boundaries observable across external DNS, TLS certificates, third-party scripts/styles, sibling domains, shared hosting, and cloud/SaaS integrations, while strictly separating verified external trust issues from unapproved internal host/network/cloud scopes (`NOT TESTED` / `OUT OF SCOPE`).

---

## 1. Cross-System & Trust-Boundary Exposure Map

| Trust Boundary | Technical Relationship Observed | Security Consequence (`CONFIRMED` / `CORROBORATED` / `NOT TESTED`) |
|---|---|---|
| **Public Web TLS vs Hosting Admin Control Plane** (`www.srgit.com` <-> `cpanel.` / `webmail.`) | Both resolve to `69.167.168.8` (`EVD-007`) and share one `9`-SAN Let's Encrypt certificate (`CN=webmail.srgit.com`, SHA-256 `7dc7d8b9...`, `EVD-V8-006`) | **`CONFIRMED`** surface coupling; any key compromise or management-plane breach directly exposes public web files/DB. |
| **Shared Multi-Tenant Server (`69.167.168.8`)** | Liquid Web `69.167.128.0/18` (`EVD-006`), PTR `host.creativethemes.co.in.`, hosting unrelated co-tenants | **`CONFIRMED`** co-tenancy; OS kernel, Apache `open_basedir`, PHP `disable_functions`, & symlink/CageFS isolation **`NOT TESTED`** (`OUT OF SCOPE`). |
| **Website DOM <-> External Vendor / Sibling Domains** (`studioux.in`, `srgit.in`, `unpkg.com`) | Homepage CSS `@import` loads `https://studioux.in/mockupdesign/style.css` (`200`, VT URL `Unknown`, `0` CSP/SRI); `robots.txt` & `admin` profile point to `srgit.in` (`3 mal / 2 susp` VT `2026-11-26`); `srgit.in` & `studioux.in` share NS & IP `91.232.125.62` (`EVD-017`, `020`) | **`CONFIRMED`** external trust bleed & reputation link; active testing on `srgit.in` & `studioux.in` **`NOT TESTED`** (`requires owner scope / third-party exclusion`). |
| **WordPress App <-> SaaS / MCP / AI Integrations** (`angie/v1`, `mcp`, `elementor-one/v1`, `cookiez/v1`, `ea11y/v1`, `yoast/v1`) | `EVD-016` schema registers external OAuth/token connect endpoints (`/angie/v1/token`, `/elementor/v1/library/connect`, `/cookiez/v1/scan/webhook`, `/yoast/v1/{ai_generator,semrush,wincher}`, `/mcp/mcp-adapter-default-server`) | **`CONFIRMED`** API bridge presence; webhook HMAC verification & cloud token storage **`NOT TESTED`** (`no source/admin access`). |
| **Corporate Email & Cloud Identity Trust** (`Google Workspace` + `M365 Entra` + `Titan` + `OrderBox DNS`) | `EVD-V8-004` (`PermError` dual SPF, no DMARC/DNSSEC/CAA), `EVD-007` (`mail.srgit.com` -> `ghs.google.com`), `EVD-019` (`M365 Managed` tenant `contact@srgit.com`) | **`CONFIRMED`** fragmented mail/identity trust without DMARC or DNSSEC; internal M365/Google/OrderBox IAM & 2FA posture **`NOT TESTED`** (`OUT OF SCOPE`). |
| **Internal Corporate Networks / Endpoints / AD / Backups** | Zero internal IP ranges, VPNs, AD domains, internal servers, or backup infrastructure supplied | **`NOT TESTED`** (`OUT OF SCOPE` — no signed internal schedule). |

---

## 2. Blast Radius Assessment of an Initial Compromise

If an attacker gains Administrator/cPanel/PHP execution on `www.srgit.com` (`Angie execute` / `.htaccess` RCE / Elementor Pro upload):
1. **Immediate Local Blast Radius (`CORROBORATED`):** Full read/write over WordPress DB credentials (`wp-config.php`), all MySQL tables (`wp_users`, Contact Form 7 / Elementor submissions), public webroot injection (`elementor_snippet` head/body), and cPanel mail accounts if shared.
2. **Lateral / External Blast Radius (`INFERRED` / `UNVERIFIED`):** Credential reuse across `srgit.in`, `ar.srgit.com` (`45.81.23.22`), `su.srgit.com` (`45.81.23.33`), M365 (`contact@srgit.com`), Google Workspace, or OrderBox DNS cannot be verified without internal/cloud scope.
