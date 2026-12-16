# Red Team Test Planning & Safety Controls — SRGIT (`https://srgit.com/`)

## 1. Prioritization Methodology (`main_prompt.md` §13)

Tests are ranked `P0`–`P3` across:
1. External internet exposure (apex DNS/email, public HTTP/REST endpoints).
2. Active real-world threat signal (`CVE-2026-32475` in Elementor Pro `<= 4.2.1`, `CVE-2026-109884` in Elementor `<= 4.3.5`, `CVE-2026-134992` in Max Mega Menu `<= 3.10.10`, `CVE-2026-120413` in Yoast `26.8`).
3. Potential business impact (BEC/spoofing, administrative takeover, client-side compromise).
4. Testing safety on live production (`www.srgit.com`).

## 2. Operational Safety & Rate Controls

- **Target Lock:** All active HTTP tests target ONLY `https://srgit.com/` and `https://www.srgit.com/` (`AST-001`, `AST-002`).
- **Exclusions Enforced:** `ar.srgit.com`, `su.srgit.com`, `cpanel.srgit.com`, `webmail.srgit.com`, `srgit.in`, `studioux.in`, Google Workspace, Microsoft 365, and public CDNs are **not** actively tested.
- **Request Throttling:** Paced sequential HTTP requests with `1.5s–2.5s` delay between requests; zero parallel brute-force or directory fuzzing.
- **No Production Mutation:** Contact Form 7 (`wpcf7-f2548`) will **not** receive fabricated inquiry POST submissions; forms are evaluated via HTML/DOM, REST schema, and configuration inspection.
- **Anti-Bot Challenge Policy:** During initial reconnaissance (`EVD-019`), hitting `/wp-config.php.bak` triggered a hosting anti-bot JS reload challenge (`One moment, please...`). We **will not** attempt to automate, solve, or bypass any anti-bot challenge; if a paced read-only endpoint returns that challenge, we immediately record it as `Blocked by Anti-Bot Challenge` (`Not Testable`).
- **Tool Selection (`main_prompt.md` §14.2):**
  - Available & Used: `curl.exe` (Windows SChannel TLS/HTTP), `Python 3.11` (DNS/TLS/HTML/XML/JSON parsers), PowerShell `Resolve-DnsName`, `VirusTotal MCP` (passive lookups), `Tavily MCP` (OSINT & CVE intelligence), `GitHub MCP` (code/repo OSINT).
  - Unavailable in Environment (Recorded Transparently): `chrome_devtools` MCP (browser remote debugging not attached), `nmap`, `wpscan`, `nuclei`, `whatweb`, `testssl.sh`, `burp`, `zap` (not installed on Windows host; safely substituted via targeted `curl.exe` + Python inspection without noisy automated scanners).
