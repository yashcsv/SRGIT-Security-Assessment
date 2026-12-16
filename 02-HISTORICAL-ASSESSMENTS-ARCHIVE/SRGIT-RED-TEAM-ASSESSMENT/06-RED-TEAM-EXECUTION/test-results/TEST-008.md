# Test Execution Result — `TEST-008` (`ATTACK-007`)

- **Asset:** `https://www.srgit.com/wp-json/` (`AST-002`)
- **Timestamp:** `2026-12-02T10:08:48Z` / `2026-12-02T15:38:48+05:30`
- **Method:** Paced read-only `GET` requests against selected AI, MCP, CF7, and Yoast REST routes without bypassing WAF/auth controls (`EVD-023`).
- **Observed Results (`EVD-016`, `EVD-018`, `EVD-023`):**
  1. **Privileged Endpoints Properly Enforcing Auth/Non-Exposure:**
     - `/wp-json/angie/v1/token` -> `401 Unauthorized` (`rest_forbidden`)
     - `/wp-json/mcp/mcp-adapter-default-server` -> `401 Unauthorized`
     - `/wp-json/wp-abilities/v1/abilities` -> `401 Unauthorized`
     - `/wp-json/elementor-mcp-composer/v1.0.19/mcp-settings` -> `403 Forbidden` (`invalid_nonce`)
     - `/wp-json/contact-form-7/v1/contact-forms/2548` -> `403 Forbidden` (`wpcf7_forbidden`)
     - `/wp-json/elementor-mcp-composer/v1.0.19/mcp-credentials` -> `404 Not Found` (`rest_no_route`)
  2. **REST Surface & Metadata Disclosures:**
     - `/wp-json/` (`200 OK`, 356,946B) publicly lists 421 routes across 21 namespaces (including `/angie/v1/super-admin/execute` route metadata).
     - `/wp-json/angie/v1` (`200 OK`, 8,359B) exposes full namespace schema unauthenticated.
     - `/wp-json/yoast/v1/get_head?url=https://www.srgit.com/` (`200 OK`, 10,287B) operates publicly under Yoast SEO Premium `26.8` (`< 28.9`, affected by `CVE-2026-120413`). Requesting `/?p=1` returned `200 OK` homepage metadata (no private post ID/slug was discovered externally to confirm private draft leakage).
- **Conclusion:** **ACCESS CONTROLS CONFIRMED on Tested Privileged Routes; Information/Schema Exposure on `/wp-json/` & `/angie/v1`, plus Unpatched Yoast `26.8` (`CVE-2026-120413` Private Metadata Exposure Precondition Dependent on Private Slug Knowledge).**
