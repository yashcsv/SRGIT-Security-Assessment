# V8 Evidence Register (`14-EVIDENCE/EVIDENCE_REGISTER.md`)

> **SRGIT V8 §22 | Integrity & Provenance Standard:** All V8 newly captured MCP, browser, DNS, `curl.exe`, and TLS/hygiene evidence is stored under `SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/`, while all preserved V1/V2 artifacts remain untouched inside `SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/`. Zero live checks were ever fabricated, and `~12.1 KB` JS anti-bot interstitials encountered at the tail of `EVD-V8-006` are explicitly flagged `"antibot_challenge_intercepted": true`.

---

## 1. V8 Newly Generated Evidence Artifacts (`2026-12-03`)

| Evidence ID | File Path | Source / Tool | Coverage | Verification Status |
|---|---|---|---|---|
| `EVD-V8-001` | [EVD-V8-001-virustotal-passive.json](EVD-V8-001-virustotal-passive.json) | `virustotal_virustotal` MCP (`get_domain_report`, `get_ip_report`, `get_url_report`) | Passive CT/reputation checks across `srgit.com`, `www.srgit.com`, `studioux.in`, `91.232.125.62`, `srgit.in`, `ar.srgit.com`, `su.srgit.com`, `https://studioux.in/mockupdesign/style.css` (`2026-12-02T18:43:34Z–59Z`) | `PASS` (Live MCP Verified) |
| `EVD-V8-002` | [EVD-V8-002-tavily-and-schema-audit.json](EVD-V8-002-tavily-and-schema-audit.json) | `tavily` MCP (`tavily_search`) + full byte audit of `EVD-016-wpjson.json`, `EVD-018`, `EVD-026` | 17 CVE advisory checks (`2026-12-03`), Angie `1.1.19` changelog verification, false-positive guard on `CVE-2026-62062`, high-risk REST routes across `421` endpoints | `PASS` (Live MCP + Read Verified) |
| `EVD-V8-GH` | Recorded in [V8_TEST_REGISTER.md](../00-ENGAGEMENT/V8_TEST_REGISTER.md) | `github` MCP (`search_code`) | Query `"studioux.in" OR "srgit.in"` returned `total_count: 0`, `incomplete_results: false` | `PASS` (Live MCP Verified) |
| `EVD-V8-003` | [EVD-V8-003-chrome-devtools-live.json](EVD-V8-003-chrome-devtools-live.json) | `chrome-devtools` MCP (live Chrome `158`, `2026-12-03T14:08–13+05:30`) | Live redirect/header check (`/` & `/wp-login.php`), DOM/SRI/console (`8` font CORS errors, `1` CORB block on `unpkg.com`), `studioux.in` CSS `200`, `robots.txt`, & `54`-route live REST `GET` sweep (`46` `401/403/404` incl. `angie`/`mcp`/`wp-abilities`/SSRF; `8` `200` incl. `elementor_snippet`, `search`) | `PASS` (Live Browser Verified) |
| `EVD-V8-004` | [EVD-V8-004-live-dns.json](EVD-V8-004-live-dns.json) | PowerShell `Resolve-DnsName` (`2026-12-03T15:00+05:30`) | Authoritative DNS (`sunrise.earth.orderbox-dns.com`) NS, A (`69.167.168.8`), MX, TXT (2 `v=spf1` records = `PermError`), absent `_dmarc`/`MTA-STS`/`TLSRPT`, unsigned `DNSSEC`, SOA RNAME `payment.srgit.com` | `PASS` (Live Terminal Verified) |
| `EVD-V8-005` | [EVD-V8-005-live-curl-and-caa.json](EVD-V8-005-live-curl-and-caa.json) | Python UDP DNS `Type 257` + `curl.exe 8.22.0` (`2026-12-03T15:01+05:30`) | Live `CAA` query (`ancount=0` on OrderBox & `8.8.8.8`), live CORS reflection (`OPTIONS /wp/v2/posts`, `Origin: null`, `401 /users/me` with `ACAO`+`ACAC: true`), `TRACE 405`, `wp-cron HEAD 200`, `wp-links-opml 200`, `image-optimization/readme.txt 200` (`16,305` B) | `PASS` (Live CLI Verified) |
| `EVD-V8-006` | [EVD-V8-006-tls-hygiene-plugins.json](EVD-V8-006-tls-hygiene-plugins.json) | Python TLS & paced HTTP checks (`2026-12-03T09:39Z–42Z`) | `TLSv1.3`/`1.2` enforced (`TLSv1.0/1.1` rejected), `9`-SAN cPanel Let's Encrypt cert (`CN=webmail.srgit.com`), `http->https 301` without `HSTS`, `/xmlrpc.php 403`, `admin-ajax 400`, `readme.html` & `license.txt 200`, `debug.log`/`.git/HEAD`/`wp-config.php{~,.bak}`/`security.txt` `404`, + exact hosting `~12.1 KB` JS anti-bot gate trigger (`uploads_dir` onward tagged `antibot_challenge_intercepted`) | `PASS` *(Halted cleanly on JS gate)* |

---

## 2. Preserved V1 / V2 Evidence Artifacts Referenced & Audited in V8

| Prior ID | File Path (`Preserved in SRGIT-RED-TEAM-ASSESSMENT`) | Content & V8 Audit Use |
|---|---|---|
| `EVD-016` | [EVD-016-wpjson.json](../../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-016-wpjson.json) | `356,949`-byte full `/wp-json/` schema (`421` routes, `21` namespaces) read completely across byte offsets `0`–`356949` in V8 |
| `EVD-018` | [EVD-018-parsed-surface.json](../../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-018-parsed-surface.json) | Parsed HTML versions (`WP 7.1.5`, `Elementor 4.2.3`, `Pro 4.2.1`, `Yoast 26.8`, `MegaMenu 3.10.6`, `Premium Addons 4.11.117`, `UAE 1.36.41`, `CF7 6.1.7`), external assets (`studioux.in`, `unpkg.com`, `srgit.in`), CF7 `#2548` forms, `54` sitemap URLs |
| `EVD-026` | [EVD-026-v2-mode-b-validation.json](../../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-026-v2-mode-b-validation.json) | `56` Mode B unauthenticated checks (`2026-12-02T17:03:33Z`): headers, `wp-login.php`, `authorize-application.php`, `admin` user leak (`oEmbed`, `feed`, `wp/v2/users`, `/author/admin/`), `15`/`20` `401` routes, `3` CORS tests, `4` plugin `readme.txt`, `angiePlugin` `1.1.19` `<head>` proof, `9` archive form scans |
| `EVD-001b`, `002`, `005`, `008`, `011`, `014`, `015`, `019`, `021`–`025`, `027`/`027b`/`027c`, `028`–`029` | Under `<WORKSPACE_ROOT>/SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/` | Preserved baseline records (`OrderBox` DNS `PermError` SPF & absent DMARC/CAA/DNSSEC, NIXI RDAP for `srgit.in`, TLS & `robots.txt` baseline), all external HTTP/DNS/TLS facts live-reverified in `EVD-V8-003`–`006` |
