# Test Execution Result — `TEST-011` (`ATTACK-004`)

- **Asset:** `https://www.srgit.com/` (`AST-002`)
- **Timestamp:** `2026-12-02T09:39:46Z` (`EVD-019`) & `2026-12-02T10:08:30Z` (`EVD-023`)
- **Method:** Safe single read-only `GET` checks on core informational files, RPC endpoint, backup/VCS paths, and `/wp-login.php` response cookies/headers.
- **Observed Results (`EVD-019`, `EVD-023`):**
  1. **Core Version & Plugin Readme Exposure:** `/readme.html` (`200 OK`, `7,407B`, `Last-Modified: Wed, 18 Nov 2026`), `/license.txt` (`200 OK`, `19,903B`), and 7 plugin `readme.txt` files publicly readable, plus inline `window.angiePlugin` JSON rendered even on `404` error templates (`EVD-024`).
  2. **Working Defenses Confirmed:** `/xmlrpc.php` (`403 Forbidden`, `239B`), `/wp-content/plugins/` & `/themes/` (`200 OK`, `0B` — directory listing blocked), `/wp-content/uploads/`, `/.git/HEAD`, `/.env`, `/wp-content/debug.log` (`404 Not Found`), and `wp-login.php` sets `Secure; HttpOnly` on `wordpress_test_cookie` (`EVD-023`).
  3. **False Positive Cleared:** `/wp-config.php.bak` returned `200 OK` (`12,208B`) in bulk probing only because the hosting anti-bot JS challenge (`One moment, please...`) intercepted the request—**not** a backup leak.
- **Conclusion:** **CONFIRMED LOW INFO EXPOSURE (`readme.html`/`license.txt`/`readme.txt`); XML-RPC, VCS, Debug Log & Directory Listing Controls Verified.**
