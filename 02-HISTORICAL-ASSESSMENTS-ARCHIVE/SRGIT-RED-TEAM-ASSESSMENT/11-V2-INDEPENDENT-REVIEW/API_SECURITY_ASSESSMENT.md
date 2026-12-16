# API Security Assessment (`API_SECURITY_ASSESSMENT.md`)

> **Stage 7 (`main_prompt2.md` §8.3, OWASP API Security Top 10:2023):** Deep evaluation of WordPress REST API (`/wp-json/`, `421` routes across `21` namespaces), `oEmbed`, `admin-ajax.php`, authentication enforcement, and CORS policy.

---

## 1. API Attack Surface Overview (`EVD-016`, `EVD-023`, `EVD-026`)

`/wp-json/` (`356,946B`) exposes **421 routes across 21 namespaces**, far exceeding a standard brochure marketing site due to bundled AI/MCP/optimization/compliance/builder plugins (`angie/v1`, `elementor-mcp-composer/v1.0.19`, `mcp`, `wp-abilities/v1`, `elementor-ai/v1`, `elementor-one/v1`, `cookiez/v1`, `ea11y/v1`, `image-optimizer/v1`, `bsf-core/v1`, `elementor-pro/v1`, `elementor/v1`, `yoast/v1`, `contact-form-7/v1`, `oembed/1.0`, `wp/v2`, `wp-site-health/v1`, `wp-block-editor/v1`).

---

## 2. Verified Endpoint Access Control Findings

1. **Strong Default Authorization Across 20 High-Risk Routes (`Positive Control — E3`):**
   Every privileged plugin/admin/AI/form-submission/license/consent-export endpoint tested via paced read-only `GET` (`EVD-023` + `EVD-026`) properly enforced authentication (`401` / `403` / `404`), including:
   - Elementor form submission storage (`/elementor/v1/form-submissions` & `/export`: `401`)
   - Elementor Pro license check (`/elementor-pro/v1/license/get-license-status`: `401`)
   - Elementor One plugin manager & logs (`/elementor-one/v1/logs`, `/settings`: `401`)
   - CookieYes settings & GDPR log exports (`/cookiez/v1/settings/get-settings`, `/export-consent-logs`: `401`)
   - Ally & Image Optimizer stats/settings (`/ea11y/v1/*`, `/image-optimizer/v1/stats`: `401`)
   - Angie token & MCP gateways (`/angie/v1/token`: `401`; `/mcp/mcp-adapter-default-server`: `401`; `/wp-abilities/v1/abilities`: `401`; `/elementor-mcp-composer/v1.0.19/mcp-settings`: `403`; `/mcp-credentials`: `404`)
   - Yoast redirects & Site Health (`/yoast/v1/redirects/list`, `/wp-site-health/v1/tests/https-status`: `401`) & CF7 form schema (`/contact-form-7/v1/contact-forms/2548`: `403`).

2. **Publicly Accessible Routes Requiring Minimization / Hardening (`API1`–`API9`):**
   - **Full API Inventory & Schema Disclosure (`API9:2023`):** `/wp-json/` (`356KB`) & `/angie/v1` (`8,359B`) allow unauthenticated full schema mapping (methods, regex route signatures, parameter definitions).
   - **Unauthenticated User Enumeration via Two Distinct APIs (`API1`/`API3`):** `/wp/v2/users` (`EVD-019`, `EVD-026`) AND **`/oembed/1.0/embed`** (`EVD-026`, `NEW-V2-003`) both leak `admin` (`author_name`, `author_url`).
   - **Unauthenticated Internal Architecture Disclosure (`API9`):** `/wp/v2/types` reveals `14` active post types including `e-floating-buttons`, `elementor_library`, `elementor_snippet`, `wp_navigation`; `/wp/v2/media` exposes media IDs (`author: 1`) and attachment URLs (zero PDFs/application docs and zero camera EXIF on inspected items).
   - **Yoast Metadata Endpoint (`CVE-2026-120413`):** `/yoast/v1/get_head` (`200 OK`) runs on unpatched `26.8` (`< 28.9`), though private draft disclosure requires knowing a private post URL.

---

## 3. Deep CORS Policy Audit (`VULN-006` Re-Validation — `EVD-023` & `EVD-026`)

| Test Case | Request Header(s) | Observed Response (`Status` & `Access-Control-*` Headers) | Security Interpretation |
|---|---|---|---|
| **Untrusted Origin GET** (`/wp-json/` & `/wp/v2/posts`) | `Origin: https://untrusted-audit-check.example` | `200 OK` \| `ACAO: https://untrusted-audit-check.example` \| `ACAC: true` \| `ACAM: OPTIONS, GET, POST, PUT, PATCH, DELETE` | Confirms permissive reflection of arbitrary third-party domains. |
| **`OPTIONS` Preflight** (`/wp/v2/posts`) | `Origin: https://untrusted-audit-check.example`, `ACRM: POST`, `ACRH: authorization,x-wp-nonce,content-type` | `200 OK` \| Reflects `ACAO` + `ACAC: true` + `ACAH: Authorization, X-WP-Nonce, Content-Disposition, Content-MD5, Content-Type` | Cross-origin preflights authorize `Authorization` & `X-WP-Nonce` headers from untrusted origins. |
| **Sandboxed `null` Origin** (`/wp-json/`) | `Origin: null` | `200 OK` \| **`ACAO: null`** \| **`ACAC: true`** | Sandboxed third-party `<iframe>` scripts (`Origin: null`) pass CORS origin checks with credentials enabled. |
| **Protected Endpoint** (`/wp/v2/users/me`) | `Origin: https://untrusted-audit-check.example` | `401 Unauthorized` \| Still returns **`ACAO: https://untrusted-audit-check.example`** + **`ACAC: true`** | Permissive CORS headers are applied globally by `rest_send_cors_headers()` regardless of endpoint auth requirements. |

**Crucial Anti-Inflation Bounding (`§7 VULN-006`):** Although CORS policy enforcement fails cleanly (`E3`), WordPress REST cookie authentication requires `X-WP-Nonce` on authenticated cookie requests (`SameSite` cookie protections also apply where configured). Therefore, without an authenticated session and a custom cookie endpoint omitting nonce validation, **no sensitive private data exfiltration was demonstrated** (`2.1 Low` technical CVSS).

---

## 4. `admin-ajax.php` & Public Client-Side Nonces (`EVD-018`, `EVD-026`)
- `GET /wp-admin/admin-ajax.php` returns `400 Bad Request` (`0`) without action parameter (expected core behavior).
- Anonymous HTML embeds static nonces (`ElementorProFrontendConfig.nonce` and `PremiumSettings.nonce`) used by frontend AJAX widgets; nonces for unauthenticated visitors are expected WordPress tokens tied to zero-UID guest sessions, though outdated widget handlers (`Premium Addons 4.11.117`) highlight why plugin patching (`VULN-003`) is urgent.
