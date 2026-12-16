# Authorized Asset Inventory (`02-EXTERNAL-ATTACK-SURFACE/AUTHORIZED_ASSET_INVENTORY.md`)

> **Phase 2 Scope Inventory (`SRGIT V8 §§4, 6`):** Maps every discovered asset, technology stack component, IP relationship, and V8 test boundary for `srgit.com` and related properties.

## 1. Authorized Primary Assets (`R1` Read-Only Scope Only)

| Asset ID | Target | Resolved Role / Technology | V8 Scope Classification | Permitted Tests | Live V8 Status (`2026-12-03`) |
|---|---|---|---|---|---|
| `AST-001` | `https://srgit.com/` | Apex HTTP/TLS entrypoint (`http://` & `https://` `301` redirect to `https://www.srgit.com/`; `TLSv1.3`/`TLSv1.2`, `TLSv1.0/1.1` rejected; `9`-SAN cPanel Let's Encrypt cert) | `AUTHORIZED PRODUCTION` | `R1` non-destructive external reads | **`PASS`** (`2026-12-03`: [EVD-V8-003](../14-EVIDENCE/EVD-V8-003-chrome-devtools-live.json), [EVD-V8-006](../14-EVIDENCE/EVD-V8-006-tls-hygiene-plugins.json)) |
| `AST-002` | `https://www.srgit.com/` | Canonical WordPress `7.1.5` + Apache (`69.167.168.8`, Liquid Web `host.creativethemes.co.in.`); 54 indexed sitemap URLs; `421` REST routes (`21` namespaces); `21+` active plugins incl. `theplus_elementor_addon` | `AUTHORIZED PRODUCTION` | `R1` unauthenticated reads & schema mapping | **`PASS`** (`2026-12-03`: [EVD-V8-001..003](../14-EVIDENCE/EVD-V8-003-chrome-devtools-live.json), [EVD-V8-005](../14-EVIDENCE/EVD-V8-005-live-curl-and-caa.json), [EVD-V8-006](../14-EVIDENCE/EVD-V8-006-tls-hygiene-plugins.json)) |
| `AST-003` | `srgit.com` (DNS & Mail Policy) | Authoritative OrderBox NS (`sunrise.earth.orderbox-dns.com`, SOA `payment.srgit.com`); Google MX; duplicate `v=spf1` (`PermError`); missing DMARC, MTA-STS, TLSRPT, BIMI, CAA, DNSSEC | `AUTHORIZED PRODUCTION` | Passive DNS / TXT / CAA / DS queries (`R1`) | **`PASS`** (`2026-12-03`: [EVD-V8-001](../14-EVIDENCE/EVD-V8-001-virustotal-passive.json), [EVD-V8-004](../14-EVIDENCE/EVD-V8-004-live-dns.json), [EVD-V8-005](../14-EVIDENCE/EVD-V8-005-live-curl-and-caa.json)) |

---

## 2. Discovered Related Assets & Subdomains (`AUTHORIZATION REQUIRED` — Untested Actively)

| Identifier | Relation to SRGIT | Observed Technical / Threat Signal | V8 Classification |
|---|---|---|---|
| `srgit.in` (`91.232.125.62`) | Referenced in production `robots.txt` (`EVD-011`) and `admin` user profile JSON (`"url":"https:\/\/srgit.in"`, `EVD-026`); NIXI RDAP registrant `"SunRise Group of International  Technology"` | VT domain report (`2026-11-26`): **`3` malicious, `2` suspicious** (`52` harmless / `35` undetected), whereas host IP `91.232.125.62` is `0/92` (`EVD-V8-001`) | `AUTHORIZATION REQUIRED` |
| `ar.srgit.com` (`45.81.23.22`) | Observed in Certificate Transparency / historical subdomain records | VT domain report (`2026-05-07`): **`1` malicious**, `0` suspicious, `57` harmless (`EVD-V8-001`) | `AUTHORIZATION REQUIRED` |
| `su.srgit.com` (`45.81.23.33`) | Observed in CT / historical records | VT domain report (`2025-09-02`): `0` malicious, `0` suspicious, `92` undetected (`EVD-V8-001`) | `AUTHORIZATION REQUIRED` |
| `cpanel.srgit.com`, `webmail.*`, `webdisk.*`, `autoconfig.*`, `autodiscover.*`, `cpcalendars.*`, `cpcontacts.*` | Hosting control-plane subdomains on Liquid Web shared infrastructure | Control-plane / mail-client auto-configuration endpoints | `AUTHORIZATION REQUIRED` / `OUT OF SCOPE` |

---

## 3. Excluded Third-Party & Co-Tenant Dependencies (`OUT OF SCOPE`)

| Dependency | Usage Observed on `www.srgit.com` | Security Observation (Passive) | Classification |
|---|---|---|---|
| `https://studioux.in/mockupdesign/style.css` | External CSS stylesheet loaded on production homepage (`EVD-018`) without SRI or CSP restrictions | VT domain `studioux.in` is `0/92` (`2026-11-16`); specific URL report `404 Unknown` (`EVD-V8-001`) | `OUT OF SCOPE` (third-party host) |
| `https://unpkg.com` | Bare unpinned `<script src="https://unpkg.com">` present on home, `contact-us`, and blog HTML (`EVD-018`) without `integrity` (`sri: false`) or path | Broken/unpinned third-party script reference | `OUT OF SCOPE` (third-party host) |
| `cdn.jsdelivr.net`, `fonts.googleapis.com`, `secure.gravatar.com`, social links | Third-party CDNs & Gravatar SHA-256 (`83283854...`) linked in public HTML/JSON | Gravatar hash correlates `admin` email identity externally (`EVD-026`) | `OUT OF SCOPE` |
| Co-hosted tenants on `69.167.168.8` | Unrelated sites sharing Liquid Web host `host.creativethemes.co.in.` | Excluded shared-hosting blast radius neighbor | `OUT OF SCOPE` |
