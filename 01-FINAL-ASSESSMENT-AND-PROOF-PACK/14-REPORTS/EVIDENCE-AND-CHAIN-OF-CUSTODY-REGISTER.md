# Document 7 — Evidence and Chain-of-Custody Register (`14-REPORTS/EVIDENCE-AND-CHAIN-OF-CUSTODY-REGISTER.md`)

> **Full Hash-Verified Machine Ledger (`75` `EVD-*` Files):** [EVIDENCE-LEDGER.csv](../02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv) | **Source Archive (`175` Files):** [SOURCE-MANIFEST.csv](../00-CONTROL/SOURCE-MANIFEST.csv).

## 1. Custody Rules Enforced (`1.md` §8.6)
- Zero source files inside `SRGIT-RED-TEAM-ASSESSMENT/`, `SRGIT-V8-ADVERSARIAL-ASSESSMENT/`, `SRGIT-V11-ADVERSARIAL-ASSESSMENT/`, `SRGIT-V12-ADVERSARIAL-ASSESSMENT/`, or `Downloads` were overwritten or mutated.
- Signed V12 RoE files were extracted cleanly to `00-CONTROL/reference-roe/`.
- All `75` `EVD-*` digests in `EVIDENCE-LEDGER.csv` were computed directly from saved disk bytes via `hashlib.sha256`.
- `contains_real_sensitive_data: false` across all captured artifacts (public DNS/RDAP/TLS/HTML/REST schemas & passive OSINT only).

## 2. Fresh V19 Live Evidence Captures (`EVD-V19-001` to `EVD-V19-017`)

| Evidence ID | Asset / Target | Capture UTC | Tool / Method | Bytes | SHA-256 Digest | File Path |
|---|---|---|---|---:|---|---|
| `EVD-V19-001` | `srgit.com` (`AST-002`) | `2026-12-03T22:27Z` | `rdap.verisign.com` HTTPS GET | `777` | `7dda3aa64cecc8c92b26fd196a262491f2df61db0328e62f4c6dd8d23772cdea` | [EVD-V19-001-rdap-live.json](../evidence/EVD-V19-001-rdap-live.json) |
| `EVD-V19-002` | `srgit.com` (`AST-002`) | `2026-12-03T22:28Z` | PowerShell `Resolve-DnsName` (OrderBox) | `6,871` | `68a71dd386c003bc5d095269ff5f3fce7a9c0b734dc7150bd1b0f1db8bf68e08` | [EVD-V19-002-dns-live.json](../evidence/EVD-V19-002-dns-live.json) |
| `EVD-V19-002B` | `srgit.com` (`AST-002`) | `2026-12-03T22:28Z` | Python UDP/TCP DNS (`Type 257/48/43`) | `729` | `2874fe086a972ff1e4e0618de4ef7c13b1bdf8535bf534f4c79c7b8593ea1bf0` | [EVD-V19-002B-caa-dnssec-live.json](../evidence/EVD-V19-002B-caa-dnssec-live.json) |
| `EVD-V19-003` | `srgit.com/in/ar/su/studioux/IPs` | `2026-12-03T22:32Z` | VirusTotal MCP (`get_domain/ip_report`) | `3,267` | `8f4885b224dd8aef9ddc1eb25bcb42327fa5f7d4e3d220d364835fd3f2cab805` | [EVD-V19-003-virustotal-live.json](../evidence/EVD-V19-003-virustotal-live.json) |
| `EVD-V19-004` | CVEs (`WP 7.1.5` / Plugins) | `2026-12-03T22:32Z` | Tavily MCP (`tavily_search` x3) | `5,295` | `249d3f44fbe4f2bf5a391fe8da4dcfb5de19213dc03f382e03b38d224556bdf1` | [EVD-V19-004-tavily-advisories.json](../evidence/EVD-V19-004-tavily-advisories.json) |
| `EVD-V19-005` | `srgit.com` & `www.srgit.com` `:443` | `2026-12-03T22:29Z` | Python `ssl` TLS handshake | `3,123` | `1dd02b1e9f01c2fae8ebacdf63efc7860fcfff80f3ecedbd9196f2912a96165c` | [EVD-V19-005-tls-live.json](../evidence/EVD-V19-005-tls-live.json) |
| `EVD-V19-006` | Kali WSL2 Local Binaries | `2026-12-03T22:32Z` | Python `shutil.which` + `--version` (`41` CLIs) | `2,459` | `2f9e41dcdfe049608b96d9b36ede09677fce97bcbbc7641cbfb085fb718047b9` | [EVD-V19-006-cli-versions.json](../evidence/EVD-V19-006-cli-versions.json) |
| `EVD-V19-007` | HexStrike Daemon `127.0.0.1:8888` | `2026-12-03T22:31Z` | HTTP GET `/health` (`88/127` avail) | `3,215` | `364be52747dadacb788260018c12f30dff894137ebf632b7494ee4dd4d36ab3c` | [EVD-V19-007-hexstrike-health.json](../evidence/EVD-V19-007-hexstrike-health.json) |
| `EVD-V19-008` | Connected MCP Connectors | `2026-12-03T22:32Z` | CF / GH / Postman / VT / Tavily / Plugins | `3,073` | `53488a704e78a21b5b987c52853bd2046d1581dafb67d7385df5b5df0aa6df60` | [EVD-V19-008-mcp-connectivity.json](../evidence/EVD-V19-008-mcp-connectivity.json) |
| `EVD-V19-009` | `srgit.com` Archive/Subdomain OSINT | `2026-12-03T22:50Z` | WSL2 `subfinder` / `waybackurls` / `gau` (timed out/empty) | `602` | `12ffba25afb5ef351b885692cb1825242afa4463b45e89122636473183bca8b0` | [EVD-V19-009-passive-osint-history.json](../evidence/EVD-V19-009-passive-osint-history.json) |
| `EVD-V19-010` | `srgit.com` & `www.srgit.com` HTTP/DOM | `2026-12-03T22:51Z` | Python `urllib` 17-check R1 sweep (`1.2s` pacing) | `9,183` | `4b03ab7176b7d7998d717fb47a8f1517ce6a3238635125408a4171b1890e82cc` | [EVD-V19-010-live-http-r1-refresh.json](../evidence/EVD-V19-010-live-http-r1-refresh.json) |
| `EVD-V19-011` | `srgit.com` Wayback & CT History | `2026-12-03T22:57Z` | Windows Python Wayback CDX (`200`) + `crt.sh` (`132` certs / `13` names) | `9,620` | `e1ef6bd3daee95198332cf474ef664bc22d4678124802219965bdeef168267f2` | [EVD-V19-011-wayback-and-ct-history.json](../evidence/EVD-V19-011-wayback-and-ct-history.json) |
| `EVD-V19-012` | `www.srgit.com` Multi-Page DOM & REST | `2026-12-03T22:57Z` | Python `urllib` 5-target audit (`19` plugin/theme `?ver=`, snippets, search) | `12,233` | `b31f31debf65c7f6cdd3dd9b03dce4f79cf038bcf3564e8c46c5ed8246b64427` | [EVD-V19-012-live-dom-assets-audit.json](../evidence/EVD-V19-012-live-dom-assets-audit.json) |
| `EVD-V19-013` | `www.srgit.com` Custom JS & REST Meta | `2026-12-03T23:05Z` | Static JS sink scan (`6` JS bundles) + `/pages,/posts,/comments,/categories` | `3,219` | `1e7aaaa69714684c25748f0a5479490079534a876ea6f5d70f05c74c5c678306` | [EVD-V19-013-custom-js-and-rest-audit.json](../evidence/EVD-V19-013-custom-js-and-rest-audit.json) |
| `EVD-V19-014` | `srgit.com` / `www.srgit.com` TLS/MX | `2026-12-03T23:05Z` | Python `ssl` cipher/ALPN matrix + OrderBox `MX` & Google DKIM DNS check | `2,608` | `6b464c2e08a0052939aa42db244cf018a6842ea9b38cbd7345ec45ade4a9bc37` | [EVD-V19-014-tls-ciphers-and-dns-mx.json](../evidence/EVD-V19-014-tls-ciphers-and-dns-mx.json) |
| `EVD-V19-015` | `/services/` Bespoke Add-On Assets | `2026-12-03T23:21Z` | Python `urllib` + regex audit (`4` custom `1.0.0` CSS assets cleanly inspected) | `1,311` | `67b67a0eb357f4a53aaf1fa49a79bb094b8c2e7ac0d51100d71e67c62dee4acb` | [EVD-V19-015-remaining-custom-assets-audit.json](../evidence/EVD-V19-015-remaining-custom-assets-audit.json) |
| `EVD-V19-016` | `srgit.com` Surfaces, Redirects & ASN | `2026-12-03T23:28Z` | Python `urllib` 4 redirects/12 surfaces + OrderBox extra DNS + RIPE/ARIN RDAP | `12,792` | `afd24dff828d5536c2be240df3d4b1cb30452febd9f8359e99cd2e6a2724b80c` | [EVD-V19-016-r1-surfaces-redirects-asn.json](../evidence/EVD-V19-016-r1-surfaces-redirects-asn.json) |
| `EVD-V19-017` | All `25` Inherited CVE Advisories | `2026-12-04T23:58Z` | Python `EVD-V12-001` CNA extraction + Tavily MCP cross-verification (`5` batches) | `25,721` | `4602ae441ce753ee4339aa2a82bc3c66d009b98360070002432bdb896d7fea05` | [EVD-V19-017-advisory-deep-verification.json](../evidence/EVD-V19-017-advisory-deep-verification.json) |

## 3. Inherited Verified Evidence Sets (`57` Files Reconciled)
- **V1/V2 (`49` `EVD-001..029` files):** [SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/](../../02-HISTORICAL-ASSESSMENTS-ARCHIVE/SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/)
- **V8 (`6` `EVD-V8-001..006` files):** [SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/](../../02-HISTORICAL-ASSESSMENTS-ARCHIVE/SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/)
- **V12 (`2` `EVD-V12-001..002` files):** [SRGIT-V12-ADVERSARIAL-ASSESSMENT/evidence/](../../02-HISTORICAL-ASSESSMENTS-ARCHIVE/SRGIT-V12-ADVERSARIAL-ASSESSMENT/evidence/)
