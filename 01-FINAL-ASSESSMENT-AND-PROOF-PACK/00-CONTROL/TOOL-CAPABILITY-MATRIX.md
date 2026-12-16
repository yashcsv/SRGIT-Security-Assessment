# SRGIT V19 — Tool Capability Matrix (`00-CONTROL/TOOL-CAPABILITY-MATRIX.md`)

> **Live Environment Proof:** `EVD-V19-007-hexstrike-health.json` (`88/127` available inside Kali WSL2) & `EVD-V19-006-cli-versions.json` (`41` verified non-empty CLI version outputs) & `EVD-V19-008-mcp-connectivity.json`.

## 1. HexStrike AI Category Availability (`127` Registered Tools, `88` Available / `39` Missing)

| HexStrike Category | Available / Total | Missing Tools in Kali WSL2 | V19 Execution Policy |
|---|---|---|---|
| `essential` | `8 / 8` | None | `curl`, `httpie` usable for `R1` passive headers; port scanners & fuzzers skipped under `R1` low-impact / user safe boundary |
| `network` | `10 / 10` | None (`nmap 7.99`, `masscan`, `rustscan`, `autorecon`, `enum4linux`, `enum4linux-ng`, `nbtscan`, `arp-scan`, `rpcclient`, `responder`) | Passive DNS/TLS checked via OSINT/Python; `responder` & active network flooding strictly skipped |
| `web_security` | `16 / 19` | `burpsuite`, `xsser`, `zaproxy` (`zap`) | Passive HTTP/DOM/REST verified via `EVD-026`, `EVD-V8-003`, `EVD-V8-005`; `sqlmap`, `dalfox`, `ffuf`, `wfuzz`, `gobuster`, `dirb`, `dirsearch`, `feroxbuster`, `wpscan`, `nikto`, `nuclei`, `katana`, `hakrawler`, `jaeles` skipped per user instruction (*"skip exploitation, credential-attack, or brute-force"*) & RoE JS anti-bot stop (`BLK-01`) |
| `api` | `5 / 8` | `api-schema-analyzer`, `graphql-scanner`, `jwt-analyzer` (`arjun`, `x8`, `httpie`, `insomnia=false`, `postman=false` in WSL) | Audited full `421`-route `EVD-016` schema offline + `73` mapped live probes (`API-ROUTE-INVENTORY.csv`) |
| `osint` | `11 / 13` | `maltego`, `have-i-been-pwned` (`amass`, `subfinder 2.16.0`, `sherlock 0.16.0`, `censys 2.3.0`, `shodan`, `theharvester`, `spiderfoot`, `recon-ng`, `gau 2.2.4`, `waybackurls`, `social-analyzer` available) | Passive RDAP (`EVD-V19-001`), OrderBox DNS (`EVD-V19-002/002B`), VT (`EVD-V19-003`), Tavily (`EVD-V19-004`) executed live |
| `vuln_scanning` | `2 / 4` | `clair`, `docker-bench-security` (`trivy`, `searchsploit` available) | Version/CVE matching verified via Tavily (`EVD-V19-004`) & EPSS/KEV (`EVD-V12-001`) |
| `cloud` | `3 / 10` | `falco`, `kube-bench`, `kube-hunter`, `prowler`, `scout-suite`, `cloudmapper` missing (`checkov`, `terrascan`, `trivy` available) | Blocked — zero IaC/Kubernetes/AWS manifests or cPanel/hosting access supplied |
| `binary` | `7 / 13` | `ghidra`, `libc-database`, `one-gadget`, `pwninit`, `pwntools`, `ropper` (`gdb 17.2`, `objdump 2.47`, `radare2`, `checksec`, `binwalk`, `strings`, `xxd`, `angr`, `ropgadget` available) | Not applicable — no server binaries or malware samples supplied (`BLK-04`) |
| `forensics` | `13 / 16` | `autopsy`, `sleuthkit`, `wireshark` (`volatility3 2.28.2`, `vol`, `tshark 4.6.6`, `tcpdump`, `exiftool`, `foremost`, `photorec`, `scalpel`, `steghide`, `zsteg`, `bulk-extractor`, `testdisk`, `file 5.47` available) | Ready for future PCAP/memory/disk image acquisition if owner provides IR artifacts (`BLK-04`) |
| `password` | `1 / 5` | `medusa`, `ophcrack`, `patator`, `hashcat-utils` (`hashcat`, `john`, `hydra`, `hash-identifier` in WSL) | **Strictly SKIPPED / PROHIBITED** by user safe pentest directive & signed V12 RoE |
| `exploitation` | `1 / 3` | `metasploit` binary key `false`, `exploit-db=false` (`msfconsole`, `msfvenom`, `evil-winrm` present) | **Strictly SKIPPED / PROHIBITED** by user safe pentest directive & signed V12 RoE |
| `wireless` | `2 / 4` | `kismet`, `hashcat-utils` (`aircrack-ng`, `aireplay-ng`, `airmon-ng`, `airodump-ng`) | Out of scope (`N/A` remote web assessment) |
| `additional` | `10 / 14` | Missing GUI/specific wrappers (`postman=false` in WSL, note Windows `postman` CLI `1.97.1` installed; `anew`, `uro`, `httpx`, `paramspider`, `qsreplace` present) | Offline pipeline/scripting & Python AST/regex verification executed locally |

## 2. Host & Antigravity Workspace Tooling

- **Windows Host Utilities Verified & Used:** PowerShell 5.1 + .NET/Python `3.x` (RDAP HTTPS, OrderBox authoritative UDP DNS `Type 16`/`48`/`257`, Python `ssl` TLSv1.2/TLSv1.3 cipher & SAN inspection, SHA-256 verification of all `175` source files and `75` evidence items), Windows Postman CLI (`1.97.1`), Antigravity Skills (verified mapping in [SKILL-SPECIFICATIONS/README.md](SKILL-SPECIFICATIONS/README.md)).
