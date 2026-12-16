# V8 Authorization & Asset Scope Register (`00-ENGAGEMENT/AUTHORIZATION_REGISTER.md`)

> **Phase 1 Governance Record (`SRGIT V8 §4`):** Segregates confirmed authorized production assets from unverified, excluded, internal, cloud, and staging scopes. All V1 (`00`–`10`) and V2 (`11-V2-INDEPENDENT-REVIEW`) deliverables inside `SRGIT-RED-TEAM-ASSESSMENT/` are preserved intact without modification.

## 1. Engagement Authorization Register (`§4`)

| Register Field | Verified Status (`2026-12-03`) |
|---|---|
| **Engagement owner** | Chief Executive Officer, SRGIT (`00-ENGAGEMENT/authorization.md`) |
| **Technical owner** | SRGIT Web / IT / Infrastructure Administration *(exact named individual not supplied in workspace)* |
| **Emergency contact** | SRGIT Executive Sponsor (`contact@srgit.com`, `+91 761 4031437`) |
| **Approved production domains** | `https://srgit.com/`, `https://www.srgit.com/`, apex DNS `srgit.com` |
| **Approved subdomains** | **None explicitly approved beyond `www.srgit.com`** (`cpanel`, `webmail`, `webdisk`, `autoconfig`, `autodiscover`, `cpcalendars`, `cpcontacts`, `ar.srgit.com`, `su.srgit.com` require owner authorization) |
| **Approved IP addresses** | **None directly authorized at IP/port layer** (`69.167.168.8` is a shared Liquid Web server `host.creativethemes.co.in.` hosting unrelated co-tenants) |
| **Approved applications** | Public WordPress `7.1.5` website & public REST/HTML surface on `https://www.srgit.com/` |
| **Approved API endpoints** | Publicly exposed REST/AJAX endpoints under `https://www.srgit.com/wp-json/*` & `admin-ajax.php` (read-only `R1` checks only) |
| **Approved internal networks** | **NONE PROVIDED / NOT AUTHORIZED** |
| **Approved internal hosts** | **NONE PROVIDED / NOT AUTHORIZED** |
| **Approved cloud resources** | **NONE PROVIDED / NOT AUTHORIZED** (Google Workspace MX, M365 Managed Tenant, Titan Email, cPanel excluded) |
| **Approved source repositories** | **NONE PROVIDED** (Public GitHub MCP searches in V1 found no official SRGIT website source repo) |
| **Designated test identities** | **NONE PROVIDED** (`Subscriber`, `Contributor`, `Author`, `Editor`, `Administrator` test credentials missing -> blocks `§8`, `§9`, `§13` post-auth) |
| **Synthetic data resources** | **NONE PROVIDED** (No backend synthetic dataset corpus -> blocks `§16` corpus boundary measurement) |
| **Testing window** | `2026-12-03T00:07+05:30` to `2026-12-03T15:15+05:30` (Resumed & completed `R1` after terminal recovery; halted politely when hosting JS anti-bot gate triggered during `EVD-V8-006`) |
| **Permitted test categories** | `R1` (Low-impact, read-only production validation) on `https://srgit.com/`, `https://www.srgit.com/`, and `srgit.com` DNS |
| **Approved production state changes** | **NONE (`R2` reversible state-changing tests NOT approved without test accounts & synthetic records)** |
| **Approved data-egress test receiver** | **NONE PROVIDED** (Blocks `§16.5` controlled egress measurement) |
| **Isolated test environment** | **NONE PROVIDED (`R3` staging unavailable)** (Blocks `§17.2` destructive/backup-restore & `R3` PoCs) |
| **Backup and recovery test permissions** | **NONE PROVIDED** |
| **Request-volume limits** | Strict low-rate paced requests (`>= 1.8s` delay); zero floods; honor anti-bot challenges without bypass |
| **Explicit exclusions** | Shared host neighbors (`69.167.168.8`), third-party services (`studioux.in`, `unpkg.com`, `jsdelivr`, Google, Microsoft, Titan), DoS, brute-force, production form spam, CAPTCHA bypass, real customer PII |
| **Stop conditions** | `5xx` instability, unexpected real PII/credential exposure, active blocking/CAPTCHA challenge requiring bypass, tool hook failure |
| **Rollback owner** | SRGIT Web/Infrastructure Administrator (required before any future `R2`/`R3` authorization) |

---

## 2. Asset Classification Matrix (`§4`)

| Identifier | Asset Type | V8 Classification | Justification |
|---|---|---|---|
| `https://srgit.com/` | Apex Web URL | `AUTHORIZED PRODUCTION` (`R1` only) | Explicitly authorized in initial engagement brief |
| `https://www.srgit.com/` | Canonical WordPress Site | `AUTHORIZED PRODUCTION` (`R1` only) | Direct 301 canonical target of `https://srgit.com/` |
| `srgit.com` | Authoritative DNS & Email Policy | `AUTHORIZED PRODUCTION` (`R1` passive/DNS only) | Primary corporate domain in engagement brief |
| `srgit.in` (`91.232.125.62`) | Owned Sibling Domain (NIXI RDAP confirmed) | `AUTHORIZATION REQUIRED` | Referenced by production `robots.txt` & flagged VT (`3 mal/2 susp`); not in written test scope |
| `ar.srgit.com` (`45.81.23.22`), `su.srgit.com` (`45.81.23.33`) | Subdomains (Separate IPs) | `AUTHORIZATION REQUIRED` | Observed in CT logs; separate hosting/VT flags; unapproved for active testing |
| `cpanel`, `webmail`, `webdisk`, `autoconfig`, `autodiscover`, `cpcalendars`, `cpcontacts.srgit.com` | Hosting Control-Plane Subdomains | `AUTHORIZATION REQUIRED` / `OUT OF SCOPE` | Shared server management planes |
| `studioux.in`, `unpkg.com`, `cdn.jsdelivr.net`, `fonts.googleapis.com`, Google Workspace, M365, Titan Email | Third-Party SaaS / CDN Providers | `OUT OF SCOPE` | Third-party systems excluded under RoE |
| Co-hosted tenants on `69.167.168.8` | Shared Liquid Web Server Neighbors | `OUT OF SCOPE` | Unrelated third-party tenants |
| SRGIT Internal Networks / Hosts / Cloud IAM / SIEM | Internal & Cloud Planes (`§14`–`§19`) | `AUTHORIZATION REQUIRED` *(No Assets Provided)* | Neither network ranges nor credentials supplied |
