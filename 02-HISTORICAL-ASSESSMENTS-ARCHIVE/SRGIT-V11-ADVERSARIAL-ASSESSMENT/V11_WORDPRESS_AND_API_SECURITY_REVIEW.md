# SRGIT V11 — WordPress & REST API Security Review (`V11_WORDPRESS_AND_API_SECURITY_REVIEW.md`)

> **Mandate (`SRGIT V11 §3 Phase 3 & §10`):** Reviews WordPress core `7.1.5`, all `22+` active plugins, `421` REST routes across `21` namespaces ([EVD-016](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-016-wpjson.json)), `83` sensitive arguments, CORS behavior, and empirical unauthenticated boundaries (`EVD-023`, `026`, `EVD-V8-003`, `005`).

---

## 1. WordPress Core & Plugin Vulnerability Matrix (`22+` Plugins)

| Plugin / Component | Verified Version & Proof Source | Matched / Relevant CVEs & Weakness Class | Validation Status |
|---|---|---|---|
| **WordPress Core** | `7.1.5` (`EVD-018`, `026`) | Patched current Nov 18, 2026 release (fixes 20 core advisories) | **`CONFIRMED`** *(Positive)* |
| **`elementor-pro`** | `4.2.1` (`EVD-010` script `?ver=4.2.1`) | `CVE-2026-32475` (`9.0` Unauth File Upload -> RCE, fixed `4.2.2`); currently `0/54` crawled public upload forms | **`CORROBORATED`** |
| **`megamenu` + `megamenu-pro`** | `3.10.6` (`EVD-010`) + `2.4.2` (`EVD-026` `readme.txt`) | `CVE-2026-134992` (`7.1/7.2` Unauth Stored XSS `<= 3.10.10`, fixed `3.10.11`) | **`CORROBORATED`** |
| **`yoast-seo-premium`** | `26.8` (`EVD-018` HTML comment) | `CVE-2026-120413` (`< 28.9` Unauth private post meta, active CrowdSec exploits), `10821` (`Author+` `.htaccess` RCE), `1293`/`3427` (XSS) | **`CORROBORATED`** |
| **`elementor`** | `4.2.3` (`EVD-010`, `023` `readme.txt`) | `CVE-2026-11905` (`<= 4.2.3` `Contributor+` private post/`post_password` leak via `/elementor/v1/post`), `109883`/`104718`/`120850` XSS. *(`CVE-2026-62062` `4.3.0–4.3.1` NOT affected)* | **`CORROBORATED`** |
| **`premium-addons-for-elementor`** | `4.11.117` (`EVD-018`, `023` `readme.txt`) | `CVE-2026-131766` (Broken Access Control), `131743`/`129012` (Stored XSS `<= 4.11.119`) | **`CORROBORATED`** |
| **`image-optimization`** | `1.7.7` (`EVD-026`, `EVD-V8-005` `16,305` B) | `CVE-2026-109889` (`6.8` Admin+ Path Traversal Arbitrary File Deletion `<= 1.7.7`) | **`CORROBORATED`** |
| **`ultimate-elementor`** | `1.36.41` (`EVD-018`) | `CVE-2026-66688` (`<= 1.45.2`, fixed `1.45.2.1` Contributor+ Stored XSS) | **`CORROBORATED`** |
| **`contact-form-7`** | `6.1.7` (`EVD-018`, `023` `readme.txt`) | `CVE-2026-120406` (`< 6.2.5` Nonpublic post metadata mail-tag leak) + missing DOM CAPTCHA | **`CORROBORATED`** |
| **`angie` + `elementor-mcp-composer`** | `1.1.19` (`EVD-023` `readme`, `EVD-V8-003`) + `1.0.19` | Architectural Force Multiplier: REST PHP RCE (`/angie/v1/super-admin/execute`), FS read/list, WP Abilities & MCP adapter | **`CONFIRMED`** *(Schema + DOM)* |
| **`the-plus-addons-for-elementor-page-builder` + `theplus_elementor_addon`** | `?ver=1796066535` on `/services/` (`EVD-015-services.html`) | Dual Free + Pro active; `CVE-2026-116848` (`<= 6.5.3` XSS), `CVE-2025-46434` (`Pro < 6.3.7`), `CVE-2024-5341` (`heading-title`), `CVE-2023-47178` (`<= 5.2.8` Unauth LFI) | **`UNVERIFIED`** |
| **`cookiez` (`CookieYes`)** | Version unknown (`cookie-law-info/readme.txt` `404`, `EVD-026`) | Prior V2 note flagged `CVE-2026-104719` (`< 3.5.8` XSS) if unpatched | **`UNVERIFIED`** |
| **`marquee-addons` (`3.9.93`), `pojo-accessibility` (`4.1.4`), `hello-elementor` (`3.4.6`), + `7` Custom `1.0.0` Addons** | `EVD-018`, `026` | `marquee`/`pojo`/`hello-elementor` show 0 matched 2026 CVEs; custom `1.0.0` PHP source unreviewed & JS gated (`EVD-V8-006`) | **`UNVERIFIED`** *(Custom)* |

---

## 2. REST API Architecture & Permission Verification (`421` Routes, `83` Sensitive Args)

- **Exposed `200 OK` Info/Schema Endpoints (`EVD-016`, `EVD-V8-003`):** `/wp-json/` (`356,949` B full blueprint), `/wp/v2/users` (`admin` leak), `/wp/v2/elementor_snippet` (published snippet ID `16688`), `/wp/v2/search?search=test` (exposes `?elementor_library=testimonials` ID `12915`), `/wp/v2/media`, `/wp/v2/types`, `/yoast/v1/get_head?url=https://www.srgit.com/`, `/cookiez/v1/banner/geo`, `/bsf-core/v1`, `/oembed/1.0/embed`.
- **Enforced Unauthenticated `401`/`403`/`404` Boundaries (`46` Routes Verified in Chrome `EVD-V8-003` + `20` in `EVD-026`):** `/angie/v1/super-admin/{status,list,read}`, `/angie/v1/{snippets,wp-options,token,dev-mode/status,page-templates}`, `/mcp/mcp-adapter-default-server`, `/wp-abilities/v1/{abilities,categories}`, `/elementor-mcp-composer/v1.0.19/*`, `/elementor-one/v1/*`, `/elementor/v1/{post,user,forms,globals,form-submissions*,notes/users}`, `/yoast/v1/{file_size,redirects/list}`, `/oembed/1.0/proxy`, `/wp-block-editor/v1/{url-details,export,navigation-fallback}`, `/wp/v2/{plugins,themes,templates,template-parts,settings,users/me,users/1/application-passwords}`, `/cookiez/v1/{settings/*,cookie,script,scan}`, `/contact-form-7/v1/contact-forms`.
- **Critical Permission Callback Dependency (`Schema` vs `R2`):** `EVD-016` exposes `83` endpoints with high-impact parameters (`angie` `code`/`path`, `elementor/v1/{post,term,user}` `keys_conversion_map`/`meta_query`, `elementor-pro/v1/collection-loop/loop-preview` `query`, `wp/v2/settings` `ea11y_unfiltered_files_upload`, `wp/v2/media` `POST url`). **Low-privilege (`Subscriber`/`Contributor`/`Author`) permission callbacks are `NOT TESTED`** (`no PHP source or R2 role accounts`).
- **Global Permissive CORS (`EVD-V8-005`):** `OPTIONS /wp/v2/posts`, `GET /wp-json/` (`Origin: null`), and `401 /wp/v2/users/me` all return reflected `Access-Control-Allow-Origin` + `Access-Control-Allow-Credentials: true` (partially mitigated on core routes requiring `X-WP-Nonce`, broken immediately by any same-origin XSS).
- **Coverage Gap:** Remaining `131` static `GET` endpoints (out of `183` total static `GET` routes) were not swept via CLI because the hosting anti-bot gate triggered (`EVD-V8-006`).
