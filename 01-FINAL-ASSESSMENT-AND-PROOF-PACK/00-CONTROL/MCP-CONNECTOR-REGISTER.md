# SRGIT V19 — MCP Connector Register (`00-CONTROL/MCP-CONNECTOR-REGISTER.md`)

> **Verification Source:** Live tool invocations & `list_plugin_accounts` recorded in `evidence/EVD-V19-008-mcp-connectivity.json` (`SHA-256: 53488a704e78a21b5b987c52853bd2046d1581dafb67d7385df5b5df0aa6df60`).

| MCP Server / Plugin | Auth / Connection Status | Account / Identity Observed | Live Verification Result (`2026-12-03/04`) | Used in V19? | Assigned Tasks / Gaps |
|---|---|---|---|---|---|
| `virustotal_virustotal` | `CONNECTED` | API-keyed VTAI | `get_domain_report` & `get_ip_report` succeeded across 10 assets (`EVD-V19-003`) | **Yes** | `srgit.in` (`3 mal/2 susp`), `ar.srgit.com` (`1 mal`), `45.81.23.22/33` (`1 mal/1 susp`); `srgit.com` / `www.srgit.com` / `studioux.in` / `91.232.125.62` = `0/92` |
| `tavily` | `CONNECTED` | API-keyed (`auth_mode: keyed`) | 3 searches succeeded (`EVD-V19-004`) | **Yes** | Verified `CVE-2026-32475` (`4.2.2`), `CVE-2026-120413` (`28.9`), `CVE-2026-10821` (`27.6.1`), `CVE-2026-109889` (`1.7.8`), `CVE-2026-11905` (`4.2.4`), `CVE-2026-134992` (`3.10.11`), WP `7.1.5` |
| `cloudflare_cloudflare` | `CONNECTED` | `<REDACTED_CF_USER_ID>` (`<ASSESSOR_ACCOUNT_EMAIL>`) | `whoami` & `execute` succeeded; **`total_zones_in_account: []`, `srgit_zones: []`** | **Yes (Gap Proof)** | Confirmed Cloudflare does NOT manage `srgit.com`; DNS remains OrderBox |
| `github` | `CONNECTED` | `<CONNECTED_ASSESSOR_GITHUB>` | `get_me` & `search_repositories("srgit")` succeeded; 0 SRGIT web repos | **Yes (Gap Proof)** | Confirmed no official SRGIT WordPress source/theme/CI repository is connected |
| `postman_postman` | `CONNECTED_BUT_FAILED` | Unauthenticated (`SSE failure`) | `getAuthenticatedUser` failed: `standalone SSE stream: exceeded 5 retries without progress` | **Attempted / Failed** | Also zero SRGIT Postman collection supplied (`BLK-08`) |
| `hexstrike-ai` | `CONNECTED_HEALTHY` | Local WSL2 HTTP daemon `127.0.0.1:8888` | `/health` returned `200 OK`: `88/127` tools available (`EVD-V19-007`) | **Yes (Read-Only/Local)** | Verified availability & `--version` strings (`EVD-V19-006`); exploit/brute-force tools skipped per policy |
| `chrome-devtools` | `PRIOR_VERIFIED_LIVE` | Chrome `158` (`EVD-V8-003`) | Inherited `EVD-V8-003` DOM, security headers, console CORS/CORB & 54-route live `fetch()` | **Inherited & Cross-Checked** | Avoided duplicate browser hammering of production under `R1` low-impact rule |
| `playwright-mcp` | `AVAILABLE_STANDBY` | Local Playwright | Standby; redundant to `EVD-V8-003` without `R2`/`R3` credentials | **No** | Reserved for future approved `R3` staging regression/XSS checks |
| `canva_canva` | `PENDING_USER_SIGN_IN` | OAuth2 required | Reported by `list_plugin_accounts` | **No** | Not applicable to security engagement |
| `harness-antigravity_harness` | `PENDING_USER_SIGN_IN` | OAuth2 required | Reported by `list_plugin_accounts` | **No** | No Harness pipeline connected to SRGIT |
| `gcalendar / gdocs / gmail / gsheets / gslides` | `NOT_CONNECTED` | Google OAuth2 unsigned | Reported by `list_plugin_accounts` | **No** | Out of assessment need |
| `sonarqube` / `endor_labs_agent_kit` | `NOT_APPLICABLE` | Local hooks present (`artifact_summarizer_path`), no repo/credentials | No SRGIT source repo or Endor API credentials supplied | **No** | Blocked on missing WP source repository (`BLK-07`) |
