# API Security Assessment (`06-API/API_SECURITY_ASSESSMENT.md`)

> **SRGIT V8 §10 | OWASP API Security Top 10 (2023) & WSTG-API-01..05**  
> **Scope & Blockers:** Schema, live unauthenticated API boundary checks (`54` Chrome `fetch()` probes in `EVD-V8-003` + `curl.exe` CORS re-verification in `EVD-V8-005`), and schema auditing (`EVD-016`, `EVD-026`, `EVD-V8-002`) completed cleanly. Credentialed BOLA/BFLA tests (`R2`) remain **`BLOCKED`** (`no role accounts`), and automated scripted sweeping of remaining `131` static `GET` endpoints halted politely per RoE after `EVD-V8-006` triggered the hosting JS anti-bot gate.

---

## 1. Key API Security Findings (`Confirmed` + `Schema/Version-Matched`)

### A. Global Permissive CORS Reflection with `Access-Control-Allow-Credentials: true` (`EVD-026`)
- `OPTIONS /wp-json/wp/v2/posts` (`Origin: https://untrusted-audit-check.example`) -> `200 OK`, reflecting `Access-Control-Allow-Origin: https://untrusted-audit-check.example`, `Access-Control-Allow-Credentials: true`, `Access-Control-Allow-Methods: OPTIONS, GET, POST, PUT, PATCH, DELETE`, and `Access-Control-Allow-Headers: Authorization, X-WP-Nonce, Content-Disposition, Content-MD5, Content-Type`.
- `GET /wp-json/` (`Origin: null`) -> `200 OK`, reflecting `Access-Control-Allow-Origin: null` + `ACAC: true` (permitting sandboxed iframe `null`-origin requests).
- Even unauthenticated error responses (`401 GET /wp-json/wp/v2/users/me`) emit full `ACAO` reflection + `ACAC: true`.
- *Practical Impact Guard:* While WordPress core cookie auth requires an `X-WP-Nonce` on REST calls (mitigating standalone third-party CSRF), **any XSS on `www.srgit.com` (`CVE-2026-134992`, `104718`, etc.)** OR any custom route forgetting `X-WP-Nonce` / cookie validation collapses the CORS isolation boundary immediately.

### B. Full Schema Exposure + Unauthenticated Information Disclosure (`API3` / `API9`)
- `/wp-json/` exposes full endpoint documentation (`356,949` bytes, `421` routes) revealing exact administrative capabilities (`angie/v1/super-admin/execute`, `mcp/mcp-adapter-default-server`, `yoast/v1/redirects/settings`) and exact vulnerable arguments (`elementor/v1/post` -> `is_public`, `keys_conversion_map`).
- `/wp-json/wp/v2/users?per_page=100` (`200 OK`) exposes the sole user (`id: 1`, `admin`, `url: https://srgit.in`, Gravatar SHA-256).
- `/wp-json/wp/v2/media?per_page=20` (`200 OK`) leaks attachment upload history and timestamps up to `2026-11-17`.
- **Yoast `26.8` `/wp-json/yoast/v1/get_head` (`CVE-2026-120413`, `< 28.9`):** Unauthenticated private/draft post SEO metadata disclosure — **CrowdSec observed active exploitation since `2026-11-25`**, and public Nuclei detection exists (`EVD-V8-002`).

### C. Broken Object/Function Authorization & AI Control-Plane Blast Radius (`API1` / `API5` / `API10`)
- **`Elementor 4.2.3` `/elementor/v1/post` (`CVE-2026-11905`):** Exposed `is_public` & `keys_conversion_map` schema enables `Contributor+` users to extract `post_content` & plaintext `post_password` of private/draft posts (`EVD-016`, `EVD-V8-002`).
- **Agentic / MCP Remote-Execution Plane (`angie 1.1.19` + `wp-abilities/v1` + `mcp`):** Production exposes `POST /angie/v1/super-admin/execute` (`code`), `GET /angie/v1/super-admin/{read,list}` (`path`), `/wp-abilities/v1/abilities/{name}/run`, and `/mcp/mcp-adapter-default-server`, turning any stolen admin session, XSS payload, or Application Password into direct REST-delivered server-side PHP execution.
- **SSRF Parameter Surface Identified in Schema (`API10`, Unauth Enforced / Auth Blocked):** Three unauthenticated GET SSRF routes (`oembed/1.0/proxy?url=`, `wp-block-editor/v1/url-details?url=`, `yoast/v1/file_size?url=`) all verified **`401 Unauthorized`** unauthenticated in `EVD-V8-003`, while authenticated (`Contributor+` / `Author+` via `wp/v2/media` `POST url`) SSRF probing remains **`BLOCKED`** without `R2` test credentials.
- **Additional `200 OK` Info Leaks Verified Live (`EVD-V8-003`):** `/wp-json/wp/v2/elementor_snippet` (`200`, exposes snippet ID `16688`) and `/wp-json/wp/v2/search?search=test` (`200`, exposes internal `?elementor_library=testimonials` item ID `12915`).

### D. Objectively Verified False-Positive Exclusion
- **`CVE-2026-62062` (CVSS `8.8`, REST Nonce CSRF Bypass):** Independently verified in V8 (`EVD-V8-002`) to affect **Elementor `4.3.0`–`4.3.1` only**; SRGIT's `4.2.3` build is **not vulnerable** to `CVE-2026-62062` (though it IS vulnerable to `CVE-2026-11905`, `109883`, `104718`, `120850`).
