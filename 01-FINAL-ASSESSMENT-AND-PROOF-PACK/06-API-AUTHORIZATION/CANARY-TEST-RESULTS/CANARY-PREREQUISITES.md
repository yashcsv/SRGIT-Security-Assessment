# SRGIT V19 — API & Role Canary Prerequisites (`06-API-AUTHORIZATION/CANARY-TEST-RESULTS/CANARY-PREREQUISITES.md`)

> **Rule (`1.md` §14):** Never report a canary test as executed before identities, staging objects, and browser sessions exist.

## 1. Completed `R1` Unauthenticated Observations (`73 / 421` Routes Directly Verified)
- Combining `EVD-026` (`20` REST checks), `EVD-V8-003` (`54` Chrome requests), and `EVD-V8-005` (`OPTIONS`/header checks), `73` routes in `API-ROUTE-INVENTORY.csv` hold directly verified `R1` HTTP statuses.
- **Confirmed Enforced Unauth (`401`/`403`/`404`):** `angie/v1/super-admin/{status,list,read}`, `angie/v1/{snippets,wp-options,token,dev-mode/status,page-templates}`, `mcp/mcp-adapter-default-server`, `wp-abilities/v1/*`, `elementor-mcp-composer/v1.0.19/mcp-settings` (`403 invalid_nonce`), `elementor/v1/*`, `wp/v2/{settings,plugins,themes,users/me,users/1/application-passwords}`, `yoast/v1/{file_size,redirects/list}`.
- **Confirmed Unauthenticated Disclosures (`200 OK`):** `/wp-json/wp/v2/users?per_page=100` (`id=1`, `admin`), `/wp-json/wp/v2/search?search=test` (`?elementor_library=testimonials` id `12915`), `/wp-json/wp/v2/elementor_snippet` (id `16688`), `/wp-json/yoast/v1/get_head` (`Yoast v26.8`), `/wp-json/oembed/1.0/embed`, and permissive `OPTIONS`/`GET` CORS reflection (`Access-Control-Allow-Origin: <untrusted> / null` + `Access-Control-Allow-Credentials: true`, `EVD-V8-005`).

## 2. Blocked Canary Matrix Waiting on `R2` / `R3` Prerequisites (`BLK-02`, `BLK-03`)
| Canary ID | Target Boundary | Required Synthetic Setup | Current Status |
|---|---|---|---|
| `CAN-API-01` | `CORS + ACAC: true` cross-origin read (`AP-10`) | Authenticated synthetic `Subscriber` cookie/token + controlled browser origin test page in staging | **`NOT_TESTED` (`BLK-02/03`)** — header misconfiguration reproduced (`P2`), browser data read unproven |
| `CAN-API-02` | `Elementor Core 4.2.3` `is_public` / `keys_conversion_map` (`AP-05`) | Synthetic `Contributor` + private synthetic draft post containing synthetic canary marker (`CANARY_SECRET_ONLY`) | **`NOT_TESTED` (`BLK-02/03`)** |
| `CAN-API-03` | `Yoast 26.8` `/yoast/v1/get_head` private slug leak (`AP-04`) | Known synthetic unpublished/private post slug on staging queried unauthenticated | **`NOT_TESTED` (`BLK-03`)** |
| `CAN-API-04` | `Yoast Premium 26.8` `disable_php_redirect` (`.htaccess`, `AP-07`) | Synthetic `Author` role in staging verifying `403` vs bypass | **`NOT_TESTED` (`BLK-02/03`)** |
| `CAN-API-05` | `Angie 1.1.19` / `MCP` privilege separation (`AP-09`) | Synthetic `Subscriber` / `Contributor` / `Editor` calling `/angie/v1/super-admin/read` & `/mcp/*` | **`NOT_TESTED` (`BLK-02`)** |
| `CAN-API-06` | `Image Optimizer 1.7.7` path traversal (`AP-06`) | Synthetic `Admin` / non-admin calling backup/delete paths on harmless synthetic temp file in staging | **`NOT_TESTED` (`BLK-02/03`)** |
