# Maximum Data-Exposure & Controlled Egress Assessment (`16-DATA-EXPOSURE/MAXIMUM_DATA_EXPOSURE_ASSESSMENT.md`)

> **SRGIT V8 §16 | Status: External Disclosure Boundary Documented; Synthetic Corpus (`§16.1–16.3`) & Controlled Egress Testing (`§16.5`) `BLOCKED`**

---

## 1. Execution Integrity Statement (`SRGIT V8 §§2, 16, 29, 30`)

Per `SRGIT V8 §16`:
- *"Approved synthetic datasets containing non-sensitive, traceable dummy records"* (fake user records, internal documents, operational data) AND
- *"A company-controlled external test location / egress receiver"*
are required to measure vertical/horizontal data-exposure limits (`§16.2–16.3`) and controlled egress (`§16.5`) without touching real customer PII.

**Workspace Reality (`2026-12-03`):**
- **Approved synthetic data corpus:** `NONE PROVIDED` -> **`§16.1–16.3` `BLOCKED`**
- **Designated test accounts (`Subscriber`–`Admin`):** `NONE PROVIDED` -> **`BLOCKED`**
- **Approved egress receiver endpoint:** `NONE PROVIDED` -> **`§16.5` `BLOCKED`**
- **Real customer PII rule:** Strictly untouched per RoE (`AUTHORIZATION_REGISTER.md`).

---

## 2. Empirically Observed Data Exposure (`Unauthenticated External Surface`)

| Data Category | Observed Exposure Level (`EVD-016`, `018`, `026`) | Access Path | Risk Classification |
|---|---|---|---|
| **Lead / Contact Form PII (`elementor/v1/form-submissions`, `export`)** | **`401 Unauthorized` Blocked** externally (`EVD-026` lines 350–365) | REST endpoint exists; protected by auth for unauthenticated callers | Unverified for low-privilege (`Subscriber`/`Contributor`) roles (**`BLOCKED`**) |
| **Privacy Consent Logs (`cookiez/v1/settings/export-consent-logs`)** | **`401 Unauthorized` Blocked** externally (`EVD-026` line 406) | REST endpoint exists; requires auth | Unverified for low-privilege roles (**`BLOCKED`**) |
| **Account Identity (`wp/v2/users`, `oEmbed`, `feed`, `author-sitemap`, `?author=1`)** | **EXPOSED Unauthenticated (`200 OK`)** (`EVD-026` lines 120–200) | Exposes sole user ID `1`, username/slug `admin`, sibling link `https://srgit.in`, and Gravatar email hash (`83283854b609b8aa5a8cc967bec2c92150c1e045e0d0469a7dcca15c5b25a419`) | Confirmed account & Gravatar correlation leak (`VULN-004` + `NEW-V2-003`) |
| **Media Upload Inventory (`wp/v2/media`)** | **EXPOSED Unauthenticated (`200 OK`)** (`EVD-026` lines 260–340) | `20`+ attachments with author ID `1`, exact upload timestamps (`2026-11-17`), and URLs (EXIF camera metadata `false` on checked sample) | Operational metadata disclosure |
| **Full Application API Specification (`/wp-json/`)** | **EXPOSED Unauthenticated (`200 OK`, `356,949` B)** (`EVD-016`) | All `421` routes & arg schemas across `21` namespaces | Enables precise exploit targeting (`angie`, `mcp`, `elementor/v1/post`) |
| **Private / Draft / Password-Protected Posts (`Version-Matched Exposure Paths`)** | **Unauthenticated (`CVE-2026-120413`, `CVE-2026-120406`) & `Contributor+` (`CVE-2026-11905`)** (`EVD-V8-002`) | Yoast `/yoast/v1/get_head` (`< 28.9`) discloses nonpublic post SEO meta/excerpts; Elementor `4.2.3` `/elementor/v1/post` exposes full `post_content` + plaintext `post_password` to `Contributor+` | Live exploitation requires private post URLs / `Contributor` test account (**`BLOCKED`**) |
| **Server Filesystem (`angie/v1/super-admin/{read,list}`)** | **`401 Unauthorized` Unauthenticated (`EVD-V8-003`)**; Schema exposes `path` argument (`EVD-016`) | Post-Admin / MCP access can list directories & read arbitrary server files (incl. `wp-config.php` DB secrets) | Unauthenticated access confirmed blocked (`401`); post-auth (`R2`) exposure critical if Admin session compromised |
