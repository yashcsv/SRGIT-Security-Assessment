# File Handling & Media Upload Security Review (`10-FILE-HANDLING/FILE_HANDLING_SECURITY_REVIEW.md`)

> **SRGIT V8 §13 / §12 | OWASP:** WSTG-BUSL-08/09, ASVS V12.1–V12.6  
> **Execution Status:** Public form/upload surface audited across `54` crawled URLs (`EVD-026`, `EVD-018`) and `EVD-016` REST schema. **Active upload, polyglot, path-traversal, and malware-scanning tests (`R2`/`R3`) are `BLOCKED`** due to zero upload sandbox, no test accounts, and the `'bash'` hook.

---

## 1. Observed File-Handling Surfaces & Security Findings

1. **Elementor Pro `4.2.1` Form File Upload Flaw (`CVE-2026-32475`, CVSS `9.0 Critical` — `VULN-002`):**
   - Elementor Pro `<= 4.2.1` contains an unauthenticated arbitrary PHP upload vulnerability via `validation()` / `process_field()` desynchronization (`UPLOAD_ERR_NO_FILE` empty first file entry bypass), writing files under `/wp-content/uploads/elementor/forms/`. `5` public PoC repos (`2` weaponized) exist (`EVD-V8-002`).
   - **Current External Exposure State (`EVD-026`):** Zero Elementor upload forms were observed across the `54` crawled sitemap/archive URLs, and `/wp-content/uploads/elementor/forms/` previously returned `404`. Thus **active public exploitation is not demonstrated on the crawled public pages**, *yet* any unlisted landing page, popup template, or future uploaded File field immediately exposes unauthenticated RCE until upgraded to `>= 4.2.2`.
2. **Image Optimizer `1.7.7` Arbitrary File Deletion (`CVE-2026-109889`, CVSS `6.8 Medium` — `NEW-V2-001`):**
   - Installed version verified via `/wp-content/plugins/image-optimization/readme.txt` (`Stable tag: 1.7.7`, `EVD-026` lines 644–657).
   - Versions `<= 1.7.7` allow authenticated `Admin+` path-traversal arbitrary file deletion (e.g., deleting `wp-config.php` to force WordPress reinstall takeover). Patched in `1.7.8`.
3. **REST Media Sideloading, Snippet Writes & Filesystem Access (`EVD-016` Schema):**
   - **`POST /wp-json/wp/v2/media`:** Accepts `url` (`format: uri`) parameter to sideload external remote images onto server storage (authenticated media privilege required).
   - **`POST /wp-json/elementor/v1/documents/{id}/media/import`:** Elementor document media importer route.
   - **`GET /wp-json/angie/v1/super-admin/list` & `read` + `/snippets/{id}/files/{filename}`:** Direct server file enumeration, arbitrary file read, and snippet file creation (`path`, `filename`, `code` args in `EVD-016`).
   - **`POST /wp-json/yoast/v1/redirects` (`CVE-2026-10821`):** Can write arbitrary Apache directives into `.htaccess` if file-based redirects are enabled (`Author+`, `< 27.6.1`).
4. **Public Uploads Enumeration (`EVD-026` lines 260–340):**
   - `/wp-json/wp/v2/media?per_page=20` returns `200 OK`, confirming unauthenticated enumeration of upload filenames, dates (`2026-11-17`), author ID (`1`), and direct URLs (`EVD-026` shows EXIF camera meta `false` on checked sample media).

## 2. Blocked File-Handling Validation Tests (`R2` / `R3`)
Direct testing of MIME/magic-byte validation, double extensions, zip/SVG polyglots, direct `.php` execution blocking inside `/wp-content/uploads/`, and path-traversal behavior on `media/import` or `image-optimization` is **`BLOCKED`** without staging (`R3`) or test form/credentials (`R2`).
