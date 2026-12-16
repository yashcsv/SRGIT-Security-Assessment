# Unauthenticated Access Assessment (`03-UNAUTHENTICATED-ACCESS/UNAUTHENTICATED_ACCESS_ASSESSMENT.md`)

> **SRGIT V8 §7 | OWASP:** WSTG-IDNT-04, WSTG-ATHZ-02, WSTG-CONF-04/05/06/07, WSTG-API-01  
> **Execution Status:** Verified against preserved `EVD-026` (`56` checks) plus live `2026-12-03` Chrome DevTools `54`-route unauthenticated `GET` sweep (`EVD-V8-003`), `curl.exe` CORS/hygiene probes (`EVD-V8-005`), and TLS/exposure probes (`EVD-V8-006`). Further scripted REST sweeps halted politely per RoE when `EVD-V8-006` triggered the hosting JS anti-bot gate on sensitive filenames.

---

## 1. What an Unauthenticated External Attacker Can Reach Today

| Target Route / File | Observed HTTP Status | Exposed Data / Capability | Security Assessment | Evidence |
|---|---|---|---|---|
| `/` & `/contact-us/` & 9 archives | `200 OK` | Full public HTML, inline `window.angiePlugin` (`1.1.19`), Yoast `26.8` comment, CF7 form `#2548` (no CAPTCHA), third-party `studioux.in` CSS, `unpkg.com` tag; **`present_sec_headers: {}`** | Missing defense-in-depth headers & SRI; trivial technology fingerprinting | `EVD-018`, `EVD-026` |
| `/wp-json/wp/v2/users?per_page=100` | `200 OK` | Discloses sole listed user `id: 1`, `name: "admin"`, `slug: "admin"`, `url: "https://srgit.in"`, Gravatar SHA-256 `83283854...` | **Full administrator username disclosure** (Vector 1) | `EVD-026` |
| `/author/admin/` & `?author=1` | `200 OK` | Author archive confirms username `admin` (`/?author=2` returns `404`) | User enumeration (Vector 2) | `EVD-026` |
| `/author-sitemap.xml` | `200 OK` | Lists `https://www.srgit.com/author/admin/` | User enumeration (Vector 3) | `EVD-018` |
| `/wp-json/oembed/1.0/embed?url=...` | `200 OK` | Leaks `"author_name":"admin"` and `"author_url"` | User enumeration (Vector 4) | `EVD-026` |
| `/feed/` & `/comments/feed/` | `200 OK` | Leaks `<dc:creator>admin</dc:creator>` and `generator="WordPress/7.1.5"` | User + core version enumeration (Vector 5) | `EVD-026` |
| `/wp-json/` (`421` routes schema) | `200 OK` | Complete `356,949`-byte API specification listing `21` namespaces, route regexes, HTTP methods, and exact request argument types (including `angie/v1/super-admin/execute` arg `code` and `elementor/v1/post` arg `keys_conversion_map`) | High reconnaissance value mapping exact admin/MCP/plugin attack surfaces | `EVD-016` |
| `/wp-json/wp/v2/types`, `taxonomies`, `statuses` | `200 OK` | Lists 14 registered post types (`elementor_library`, `elementor_snippet`, `e-floating-buttons`, `wp_template`, etc.) | Blueprints custom post & builder architecture | `EVD-026` |
| `/wp-json/wp/v2/media?per_page=20` | `200 OK` | Exposes attachment metadata (`author: 1`, timestamps up to `2026-11-17`, source URLs, IDs up to `18051`) | Reveals internal activity timestamps & asset upload cadence | `EVD-026` |
| `/wp-json/cookiez/v1/banner/geo` | `200 OK` | Returns `{"success":true,"data":{"countryCode":null}}` | Benign IP/Geo lookup; low impact | `EVD-026` |
| `/wp-login.php` & `?action=lostpassword` | `200 OK` | Login & reset forms exposed with `has_mfa_or_captcha_hint: false`; enforces `XFO: SAMEORIGIN` & `frame-ancestors 'self'` | No observable anti-automation/MFA barrier on login UI | `EVD-026` |
| `/wp-content/plugins/*/readme.txt` | `200 OK` (`4` plugins) | Exact versions for `megamenu-pro` (`2.4.2`), `marquee-addons` (`3.9.93`), `pojo-accessibility` (`4.1.4`), `image-optimization` (`1.7.7` -> `CVE-2026-109889`) | Direct exact-version CVE targeting without guessing | `EVD-026` |
| `/wp-links-opml.php`, `/wp-cron.php` (`HEAD`), `/readme.html`, `/license.txt` | `200 OK` | Confirms `WordPress/7.1.5`, publicly triggerable cron, `7,407`-B WordPress `readme.html`, & `19,903`-B `license.txt` (`/xmlrpc.php` properly returns **`403 Forbidden`**) | Low/Info DoS & fingerprinting hygiene gap (`xmlrpc.php` block positive) | `EVD-026`, `EVD-V8-005`, `006` |
| `OPTIONS /` & `OPTIONS /wp-json/*` | `200 OK` | `OPTIONS /wp-json/*` reflects ANY `Origin` + `Origin: null` with `ACAC: true` | Permissive CORS across API endpoints (mitigated by `X-WP-Nonce` for cookie auth) | `EVD-026` |

---

## 2. Unauthenticated Boundaries Confirmed Enforced (`EVD-026` + `EVD-V8-003` + `EVD-V8-006`)

All **`46`** unauthenticated administrative/AI/MCP/SSRF endpoints probed live in Chrome (`EVD-V8-003` — expanding the `20` prior routes in `EVD-026`) returned `401`/`403`/`404` (`rest_forbidden`, `rest_not_logged_in`, `invalid_nonce`, or `wpcf7_forbidden`), including `/angie/v1/super-admin/{status,list,read}`, `/angie/v1/{snippets,wp-options,token,dev-mode/status,page-templates}`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/{abilities,categories}`, `/elementor-mcp-composer/v1.0.19/*`, `/elementor-one/v1/*`, `/yoast/v1/file_size`, `/oembed/1.0/proxy`, `/wp-block-editor/v1/url-details`, `/wp/v2/{plugins,themes,templates,template-parts,settings,users/1/application-passwords}`, `/elementor/v1/{post,user,forms,globals,form-submissions*}`, `/cookiez/v1/*`, `/ea11y/v1/*`, `/image-optimizer/v1/*`, and `/contact-form-7/v1/contact-forms`. Additionally, `/xmlrpc.php` (`403 Forbidden`), `TRACE /` (`405`), `wp-content/debug.log`/`.git/HEAD`/`wp-config.php{~,.bak}` (`404`), and `/.well-known/security.txt` (`404`) were confirmed live. Meanwhile, `8` public `200 OK` paths in `EVD-V8-003` (`wp/v2/elementor_snippet`, `wp/v2/search`, `wp/v2/users`, `yoast/v1/get_head?url=https://www.srgit.com/`, `bsf-core/v1`, `blocks`, `navigation`, `robots.txt`) expose snippet ID `16688`, internal template `?elementor_library=testimonials`, and `admin` user metadata.

**Remaining Static REST Gap:** `131` remaining static `GET` endpoints in `/wp-json/` (`183` total static `GET` routes minus `52` tested in `EVD-V8-003`) were withheld per RoE after the hosting layer served a JS anti-bot gate during `EVD-V8-006`, and authenticated multi-role probing remains `BLOCKED` (`no R2 test creds`).
