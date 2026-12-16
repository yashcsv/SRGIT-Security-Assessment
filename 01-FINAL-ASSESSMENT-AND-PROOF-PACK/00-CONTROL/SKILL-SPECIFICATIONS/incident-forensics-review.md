# Skill Specification — `incident-forensics-review` (`§11.15`)

- **task_id:** `Q14`
- **input_source_ids:** `V11_PREVIOUS_BREACH_FORENSIC_RECONSTRUCTION.md;EVD-V19-001/003/011/016`
- **scope_id_and_test_level:** `SCP-01 (HISTORICAL_PASSIVE)`
- **assets_reviewed:** `AST-001..013 (Timeline only)`
- **exact_tools_selected:** UTC normalization across Wayback CDX (`200` snaps), `crt.sh` (`132` certs), RDAP & VT passive telemetry
- **tools_considered_not_used:** Live production incident replay or scanning unapproved sibling domains (`BLK-09`, §5.5)
- **work_actually_performed:** Evaluated 4 breach narratives (`BH-01..04`) & 14 attack classes (`HYP-01..14`) strictly separating `SUPPORTING`, `CONTRADICTING`, and `UNKNOWN` telemetry
- **observed_facts:** Current site shows clean `0/92` VT reputation and working HTTP `200`, while absent incident Apache/WAF/WP/cPanel logs keep historical root cause `LOW_UNVERIFIED`
- **hypotheses:** Either plugin weakness (`BH-01`), credential/email auth failure (`BH-02`), hosting SAN/cPanel access (`BH-03`), or sibling link risk (`BH-04`) remains plausible pending logs
- **evidence_ids:** `INCIDENT-RECONSTRUCTION.md;HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md;HISTORICAL-ATTACK-HYPOTHESES.csv`
- **finding_path_ids_updated:** `BH-01..04;HYP-01..14`
- **transition_status:** `EXECUTED_INCONCLUSIVE (BLK-04_LOGS_MISSING)`
- **limitations:** Historical timeline reconstruction cannot prove root cause without incident-window logs
- **blockers:** `BLK-04;BLK-09`
- **next_action:** Collect Apache/WAF/WP/cPanel/backup logs spanning `2025-03`–`2026-12` (`BLK-04`)
- **human_reviewer_requirement:** `IR Lead / Owner`
