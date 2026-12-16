# SRGIT V11 — Anti-Bot Control & Defensive Resilience Report (`V11_ANTIBOT_SECURITY_RESILIENCE_REPORT.md`)

> **Mandate (`SRGIT V11 §5`):** Evaluate the hosting JavaScript anti-bot gate as a distinct defensive security control across **both** historical captures ([EVD-019](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-019-wp-surface-checks.json), `2026-12-02`) and V8 captures ([EVD-V8-006](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-006-tls-hygiene-plugins.json), `2026-12-03`), contrasted against unchallenged sweeps ([EVD-026](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-026-v2-mode-b-validation.json), [EVD-V8-003](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-003-chrome-devtools-live.json)). Zero production bypass or challenge-solving attempts were executed.

---

## 1. Exact Request Sequence & Challenge Transition Reconstruction

| Capture Session | Requests Before Trigger (Reached Origin) | Exact Transition Request | Challenge Triggered (`CONFIRMED`) | Subsequent Behavior |
|---|---|---|---|---|
| **Session 1 (`2026-12-02T09:38–39Z`, `EVD-019`)** | `rest_users` (`200`), `wp_login` (`200`), `xmlrpc` (`403`), `readme.html` (`200`), `license.txt` (`200`), `uploads_dir` (`404`), `plugins_dir`/`themes_dir` (`200 0B`), `debug.log` (`404`), `.git/HEAD` (`404`), `.env` (`404`) | **`/wp-config.php.bak`** (`09:39:17Z`) | **`HTTP/1.1 200 OK` (`12,208` B)** `"One moment, please..."` JS reload interstitial | `wp_json_cors`, `cf7_form_2548`, `angie/*`, `mcp/*`, `wp-abilities/*`, `elementor-one/*`, `cookiez/*`, `wp-site-health`, `HEAD draft_home_*` all intercepted (`12,003–12,183` B / `0` B HEAD). *(Exception: `wp_v2_posts_1` 8s later at `09:39:25Z` still returned `30,903` B JSON; 28 min later `EVD-022`–`024` passed cleanly.)* |
| **Session 2 (`2026-12-03T09:39–42Z`, `EVD-V8-006`)** | `http://` (`301`), `xmlrpc` (`403`), `admin-ajax` (`400`), `.well-known/security.txt` & `/security.txt` (`404`), `readme.html` (`200`), `license.txt` (`200`), `debug.log` (`404`), `.git/HEAD` (`404`), `wp-config.php~` (`404`), `wp-config.php.bak` (`404`) | **`/wp-content/uploads/`** (immediately after 4 sensitive filename probes) | **`HTTP/1.1 200 OK` (`12,164` B)** `<script nonce="..."> setTimeout(window.location.reload())` | **100%** of subsequent probes intercepted (`plugins_dir`, `themes_dir`, `author-sitemap.xml`, `?author=1`, `oembed`, `/feed/`, `comments/feed/`, `yoast/v1/get_head`, `19` `readme.txt` files, `4` `.js` files). Assessment halted per RoE. |

---

## 2. Mechanism & Response Fingerprint (`EVD-019` Verbatim Headers & Body)

```http
HTTP/1.1 200 OK
Server: Apache
Content-Type: text/html; charset=utf-8
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
X-Frame-Options: SAMEORIGIN
Content-Security-Policy: script-src 'nonce-KAJ1HOgZosgnD6QKFggMQA=='; style-src 'nonce-KAJ1HOgZosgnD6QKFggMQA=='; frame-ancestors 'self'
Cache-Control: private, no-cache, no-store, must-revalidate, max-age=0
cf-edge-cache: no-cache
Content-Length: 12208
```
- **HTML Body:** `<title>One moment, please...</title>` + 5-second JS `setTimeout(function(){ window.location.reload(); }, 5000);` + CSS spinner (`"Montserrat"`).
- **Trigger Logic (`CORROBORATED`):** Sensitive backup/VCS path heuristics (`wp-config.php.bak`, `debug.log`, `.git/HEAD`), NOT API-route volume or brute REST discovery. Proof: live Chrome **`54`-route REST sweep (`EVD-V8-003`)** & **`56` Mode B HTTP checks (`EVD-026`)** both triggered **`0` challenges**.

---

## 3. Security, Reliability & Operational Assessment (`§5` Required Checklist)

| Evaluation Dimension | Observed Finding | Classification |
|---|---|---|
| **Resource types intercepted** | Intercepts HTML (`?author=1`, `HEAD /home-changes/`), XML (`author-sitemap.xml`, `/feed/`), plain text (`readme.txt`), JS (`*.js`), AND JSON REST APIs (`/wp-json/yoast/v1/get_head`, `/angie/*`, `/mcp/*`) | **`CONFIRMED`** |
| **REST responses replaced by challenge HTML** | `/wp-json/angie/*`, `/mcp/*`, `/wp-abilities/*`, `/cookiez/*`, `/yoast/v1/get_head` all returned HTML instead of JSON | **`CONFIRMED`** |
| **Misleading HTTP status & Content-Type** | Returns **`200 OK`** instead of **`403 Forbidden` / `429 Too Many Requests` / `503 Service Unavailable`**, and serves `text/html; charset=utf-8` on `.json`/`.xml`/`.txt`/`.js` requests (`HEAD` returns `200`, `0` B, hiding challenge body!) | **`CONFIRMED`** |
| **Impact on legitimate API clients & monitors** | External webhooks, Postman/curl automation, headless apps, uptime checks checking HTTP `200`, or `HEAD` health probes break silently or parse HTML as success | **`CONFIRMED`** *(Design Flaw)* |
| **Reload-loop / false-positive risk** | Non-JS clients or strict cookie/browser privacy profiles hitting a false-positive rule enter an endless `5000ms` reload cycle without clear human error messaging | **`CORROBORATED`** |
| **Bypass / Gap vs Actual Attacker Tradecraft** | Attackers running normal browser sessions (`Chrome 158`, `EVD-V8-003`) or calling `/wp-json/` plugin exploits (`CVE-2026-120413`, `CVE-2026-134992`, `CVE-2026-32475`) directly without touching `.git/HEAD` or `wp-config.php.bak` encountered **`0` challenges** | **`CONFIRMED`** |
| **Logging & SIEM correlation visibility** | Unknown whether `"One moment, please..."` activations emit structured Apache/cPanel/SIEM alerts, IP correlation, or SOC escalation (`no WAF/SIEM logs supplied`) | **`FORENSIC GAP`** / **`NOT TESTED`** |

---

## 4. Recommendations & Staging Evaluation Plan

1. Return proper HTTP **`429` or `403`/`503`** status on bot challenges (never `200 OK` on `/wp-json/*` or XML endpoints).
2. Add targeted WAF inspection specifically on exploit vectors (`/wp-admin/admin-ajax.php` multipart `.php` uploads, `/wp-json/elementor/v1/post` `is_public`, `/wp-json/yoast/v1/get_head` rate anomalies, `/wp-login.php` auth bursts) rather than relying mainly on `.bak` filename traps.
3. Evaluate rule tuning, false-positive rate, API client exemptions (signed webhook/allowlist), and SIEM log forwarding on an isolated **staging WAF replica** using owner-provided telemetry.
