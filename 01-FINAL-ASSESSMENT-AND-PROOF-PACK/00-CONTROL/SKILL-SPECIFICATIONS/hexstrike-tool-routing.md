# Skill Specification — `hexstrike-tool-routing` (`§11.15`)

- **task_id:** `Q1/Q3/Q16`
- **input_source_ids:** `hexstrike-ai-master;EVD-V19-006;EVD-V19-007`
- **scope_id_and_test_level:** `SCP-01 (OFFLINE_ROUTING)`
- **assets_reviewed:** `Local WSL2 & HexStrike Daemon 127.0.0.1:8888`
- **exact_tools_selected:** HTTP GET `/health` schema check + non-intrusive `shutil.which --version` across 124 CLI keys
- **tools_considered_not_used:** Active scanning/exploitation wrappers (`sqlmap`, `hydra`, `nuclei`, `wpscan`, `ffuf`, `msfconsole`) skipped per client rule & V12 RoE
- **work_actually_performed:** Cataloged exact binary/daemon status (`88/127` health avail, `41` Kali `--version` strings) and routed safe work via Python/`Resolve-DnsName`/MCP
- **observed_facts:** WSL2 passive wrappers `subfinder`/`gau` timed out while `waybackurls` returned 0; Windows Python direct CDX/`crt.sh` resolved cleanly (`200` + `132` certs)
- **hypotheses:** Routing around failing wrappers prevented silent test stalls without breaking RoE
- **evidence_ids:** `TOOL-CAPABILITY-MATRIX.md;CLI-WRAPPER-REGISTER.csv;EVD-V19-006;EVD-V19-007`
- **finding_path_ids_updated:** `ALL`
- **transition_status:** `EXECUTED_PASS`
- **limitations:** Exploitation & brute-force categories intentionally blocked by policy (`BLK-10`)
- **blockers:** `BLK-10`
- **next_action:** Retain strict safe-routing allowlist if isolated `R3` staging testing is later authorized
- **human_reviewer_requirement:** `Lead Operator`
