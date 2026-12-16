# Tool & V8 Execution Blockers Register (`00-ENGAGEMENT/TOOL_AND_PREREQUISITE_BLOCKERS.md`)

> **Mandatory Integrity Record (`SRGIT V8 §§2, 14, 24, 25, 29, 30`):** Explains why V8 execution paused after Phase 1 rather than fabricating shell, API, credentialed, synthetic-corpus, internal, cloud, or incident-response results.

## 1. Host Tool Status (`FIXED AND VERIFIED 2026-12-03T15:00+05:30`)

- **Previous Blocker:** `run_command` failed prior to PowerShell launch due to `endor-labs-agent-kit` `PreToolUse` hook invoking `bash` without `C:\Program Files\Git\bin` on Antigravity's inherited `PATH`.
- **Resolved State (`2026-12-03T15:15+05:30`):** After adding `C:\Program Files\Git\bin` and `<LOCAL_PYTHON_BIN>` to User `PATH`, hardlinking `python3.exe` -> `python.exe`, and restarting Antigravity IDE, `run_command`, `bash` (`5.3.15`), PowerShell `5.1`, Python `3.11.9`, Endor `PreToolUse`/`PreInvocation` hooks, `curl.exe` (`8.22.0`), live `Resolve-DnsName`, and TLS checks all executed cleanly. Subsequent scripted Python `readme.txt` / static REST sweeps were **halted politely per RoE Stop Conditions** when `EVD-V8-006` triggered the hosting layer's `~12.1 KB` JS anti-bot gate on sensitive filenames (`/.git/HEAD`, `/wp-config.php~`, `/wp-config.php.bak`).

## 2. MCP Server Availability Status (`§24`)

| MCP Server / Plugin | Current Session Status | Impact on V8 |
|---|---|---|
| `tavily`, `github`, `gemini-api_gemini-api-docs` | **Connected** | Supports public CVE/OSINT/repo research. |
| `postman` (`antigravity-plugins-partners/plugin/postman`) | **Plugin & `SessionStart` hook operational; `postman` CLI not installed globally on `PATH`** | Live REST HTTP checks executed via Chrome `fetch()` (`54` probes) + `curl.exe` (`EVD-V8-003`, `005`); `postman` collection CLI requires installing `postman` CLI binary. |
| `chrome-devtools` & `playwright-mcp` | **Connected & Executed (`EVD-V8-003`, `2026-12-03T14:08–13`)** | Live browser DOM, console, network headers, `wp-login.php`, and `54`-route same-origin `GET` REST checks completed (`V8-R1-02..04`). |
| `virustotal` | **Connected & Executed (`EVD-V8-001`)** | Completed V8 passive lookups on `srgit.com`, `www.srgit.com`, `studioux.in`, `91.232.125.62`, `srgit.in`, `ar.srgit.com`, `su.srgit.com`, and `https://studioux.in/mockupdesign/style.css`. |
| `SonarQube`, `Endor Labs` (no Endor auth token), `CrowdStrike`, `Splunk`, `Wiz` | **Not installed / Not authenticated** | Cloud/SIEM/SAST/EDR plugins unavailable unless authenticated/connected. |

## 3. Missing V8 Scope & Operational Prerequisites (Blocking `R2`, `R3`, Internal, Cloud, Corpus & Detection)

To execute V8 beyond external `R1` read-only black-box checks (**without violating legal/scope safety or fabricating results**), SRGIT must provide:

| Blocked V8 Section(s) | Exact Missing Input / Environment | Current Status |
|---|---|---|
| **§8 & §9 Auth / Role-vs-Resource Matrix (`R2`)** | Designated company test credentials across roles (`Subscriber`, `Contributor`, `Author`, `Editor`, `Administrator`) | `BLOCKED` |
| **§12–13 Post-Auth WordPress & File/Media Workflows (`R2`/`R3`)** | Approved test accounts + synthetic upload test form/sandbox (`wp-content/uploads/` verification) | `BLOCKED` |
| **§14 Internal Infrastructure & Identity** | Written authorization, VPN/bastion access, and explicit list of approved internal hosts/networks | `BLOCKED` (`OUT OF SCOPE` currently) |
| **§15 Cloud & Third-Party Integrations** | Explicit scope approval & read-only/auditor roles for Google Workspace, M365 Entra, cPanel/Liquid Web, or cloud accounts | `BLOCKED` (`OUT OF SCOPE` currently) |
| **§16 Maximum Data-Exposure Measurement** | Approved synthetic data corpus (marked fake users, internal records, docs) + approved company-controlled egress test receiver | `BLOCKED` |
| **§17 Integrity, Availability & Backup Recovery (`R3`)** | Isolated staging environment (`R3`), reversible integrity rules, and backup/restore test window | `BLOCKED` |
| **§19 Detection & Incident Response Validation** | SIEM / WAF / WP audit log read access or security ops verification contact to confirm alert generation on approved `R1`/`R2` events | `BLOCKED` |
| **Additional Domains (`srgit.in`, `ar.srgit.com`, `su.srgit.com`)** | Written scope amendment from CEO/domain owner authorizing active assessment | `AUTHORIZATION REQUIRED` |
