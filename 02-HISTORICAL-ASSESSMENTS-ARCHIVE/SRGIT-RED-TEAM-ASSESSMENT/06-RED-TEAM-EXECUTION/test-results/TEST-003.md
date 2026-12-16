# Test Execution Result — `TEST-003` (`ATTACK-004`)

- **Asset:** `https://www.srgit.com/` (`AST-002`)
- **Timestamp:** `2026-12-02T10:08:30Z` / `2026-12-02T15:38:30+05:30`
- **Method:** Read-only GET requests on user enumeration endpoints and registration endpoint.
- **Observed Results (`EVD-014-author-sitemap.xml`, `EVD-019`, `EVD-023`):**
  1. `/wp-json/wp/v2/users` (`200 OK`, 8,222B) and `/wp-json/wp/v2/users/1` (`200 OK`): Expose `id: 1`, `name: "admin"`, `slug: "admin"`, `url: "https://srgit.in"`, and Gravatar SHA-256 hash.
  2. `/?author=1` returns `HTTP/1.1 301 Moved Permanently` -> `https://www.srgit.com/author/admin/`.
  3. `/author-sitemap.xml` (`200 OK`) explicitly lists `https://www.srgit.com/author/admin/`.
  4. `/wp-login.php?action=register` returns `HTTP/1.1 302 Found` -> `https://www.srgit.com/wp-login.php?registration=disabled`.
- **Conclusion:** **CONFIRMED WEAKNESS (`STRONG` evidence).** Administrative login identifier (`admin`) is trivially enumerable through three unauthenticated vectors while `/wp-login.php` is publicly reachable. Registration is confirmed properly disabled.
