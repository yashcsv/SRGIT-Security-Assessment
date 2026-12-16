# Cloud & Third-Party Integration Security Report (`12-CLOUD-AND-INTEGRATIONS/CLOUD_AND_INTEGRATION_SECURITY_REPORT.md`)

> **SRGIT V8 §15 | Status: External DNS/Integration Trust Assessed (`EVD-027`, `EVD-V8-001`, `EVD-016`); Cloud IAM, Storage, SaaS Admin & Webhook Auth Actively `OUT OF SCOPE` / `BLOCKED`**

---

## 1. Cloud & SaaS Integrations Inferred from Authorized DNS & API Schemas

| Integration / Provider | Where Observed | Verified Posture / Risk (`2026-12-03`) | Active Cloud Audit Status |
|---|---|---|---|
| **Google Workspace / Microsoft 365 / Titan Email** (`Mail Identity`) | Authoritative DNS TXT/MX (`EVD-027`) | **CONFIRMED `VULN-001`:** OrderBox NS publishes **duplicate `v=spf1` records (`PermError`)** alongside Google/M365/Titan references, with **no `_dmarc`**, **no MTA-STS**, **no TLSRPT**, and **no BIMI** (`EVD-027`). Third-party mail tenant consoles are untouched (`OUT OF SCOPE`) | Cloud Tenant IAM/DKIM Key Audit: **`OUT OF SCOPE`** (`No SaaS admin roles`) |
| **OrderBox DNS (`sunrise.earth.orderbox-dns.com`)** | Authoritative NS (`EVD-027`, `EVD-V8-004/005`) | Live-confirmed unsigned **DNSSEC** & absent **CAA** (`VULN-010`), plus SOA `payment.srgit.com` and shared `9`-SAN cPanel Let's Encrypt cert (`CN=webmail.srgit.com`, `EVD-V8-006`) | Registrar IAM / 2FA Audit: **`OUT OF SCOPE`** |
| **Elementor Cloud / Connect & Angie AI** (`elementor.com` / `angie/v1` / `elementor-one/v1`) | `EVD-016` schema + `EVD-026` (`window.angiePlugin` `1.1.19`) | WordPress site acts as an **agentic/MCP client & server** via `/angie/v1/*`, `/mcp/mcp-adapter-default-server`, `/elementor-mcp-composer/v1.0.19/mcp-credentials`, `/elementor-one/v1/connect/*`. External SaaS tokens cannot be checked unauthenticated | Token Storage / SaaS Link Audit: **`BLOCKED`** (no admin/host access) |
| **CookieYes (`cookiez/v1`), Ally (`ea11y/v1`), Image Optimizer (`image-optimizer/v1`)** | `EVD-016`, `EVD-026` | Each exposes `/connect/authorize`, `/disconnect`, `/switch-domain`; CookieYes exposes `/cookiez/v1/scan/webhook` (`POST`) and `/maxmind-license-key` (`POST`). Secret/webhook HMAC verification cannot be tested without server code or credentials | Webhook Signature & Key Storage: **`BLOCKED`** |
| **Yoast SEO AI / SEMrush / Wincher Integrations** | `EVD-016` (`yoast/v1/*`) | OAuth/API integration routes (`ai_generator`, `semrush`, `wincher`) present in schema | Token Scope Audit: **`BLOCKED`** |
| **External Front-End Dependencies (`studioux.in`, `unpkg.com`, `cdn.jsdelivr.net`, `srgit.in`, Gravatar)** | `EVD-018`, `EVD-V8-001` | Homepage loads `https://studioux.in/mockupdesign/style.css` (`studioux.in` VT `0/92`, exact URL `404 Unknown`); bare `<script src="https://unpkg.com">` (`sri: false`); `robots.txt` + `admin` user JSON link `https://srgit.in` (VT `3 mal / 2 susp`, `2026-11-26`) | External Vendor Hosts: **`OUT OF SCOPE`** |
| **AWS / Azure / GCP Cloud Accounts & Storage Buckets** | N/A (`blog/media` only shows marketing illustrations like `aws.webp`, `azure.webp`, `EVD-026`) | No corporate cloud accounts, IAM roles, serverless apps, or storage buckets provided in scope (`AUTHORIZATION_REGISTER.md`) | Cloud Infrastructure (`Wiz` N/A): **`OUT OF SCOPE`** |
