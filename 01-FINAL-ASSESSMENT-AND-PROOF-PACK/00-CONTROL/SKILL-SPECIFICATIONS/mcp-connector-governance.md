# Skill Specification — `mcp-connector-governance` (`§11.15`)

- **task_id:** `Q1/Q9/Q16`
- **input_source_ids:** `EVD-V19-003;EVD-V19-004;EVD-V19-008;MCP-CONNECTOR-REGISTER.md`
- **scope_id_and_test_level:** `SCP-01 / PASSIVE`
- **assets_reviewed:** `VirusTotal, Tavily, Cloudflare, GitHub, Postman, Chrome DevTools`
- **exact_tools_selected:** Read-only MCP connectivity & inventory verification across connected accounts
- **tools_considered_not_used:** State-changing write operations or unverified third-party scopes (strictly prohibited per §11.12)
- **work_actually_performed:** Queried VT (`10` targets), Tavily (`7` multi-query batches covering 25 CVEs), CF zones (`0`), GH repos (`0`), Postman (`SSE retry failure`)
- **observed_facts:** Confirmed `srgit.com` DNS sits at OrderBox (not CF) & no SRGIT web code sits in connected GH account; avoided destructive Postman SSE loops
- **hypotheses:** Connected cloud/repo tools cannot govern assets absent from their authenticated tenant (`BLK-05/07/08`)
- **evidence_ids:** `EVD-V19-003;EVD-V19-004;EVD-V19-008;EVD-V19-017;MCP-CONNECTOR-REGISTER.md`
- **finding_path_ids_updated:** `INF-02;INF-05;INF-06`
- **transition_status:** `EXECUTED_PASS`
- **limitations:** SonarQube/Endor/WordPress.com/Harness connectors idle or out of tenant scope
- **blockers:** `BLK-05;BLK-07;BLK-08`
- **next_action:** Obtain OrderBox DNS panel & private Git access if IaC/CI review is needed
- **human_reviewer_requirement:** `Engagement Lead`
