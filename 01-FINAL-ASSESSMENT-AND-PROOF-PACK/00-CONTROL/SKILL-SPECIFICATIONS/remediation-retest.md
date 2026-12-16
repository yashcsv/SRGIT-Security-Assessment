# Skill Specification — `remediation-retest` (`§11.15`)

- **task_id:** `Q15`
- **input_source_ids:** `REMEDIATION-TRACKER.csv;HARDENING-IMPLEMENTATION-PACK.md;EVD-V19-*`
- **scope_id_and_test_level:** `SCP-01..03 (R1..R3)`
- **assets_reviewed:** `AST-001..003;AST-014`
- **exact_tools_selected:** Before/after identical-condition retest planner + YAML proof ledger (`PROOF-FIX-0001..0022`)
- **tools_considered_not_used:** Trusting version bump claims without repeating the exact failing test (§9)
- **work_actually_performed:** Constructed `22` `REM-01..22` items with copy-pasteable DNS/`.htaccess`/WP hardening snippets and 22 `PROOF-FIX` YAML proof records
- **observed_facts:** Live checks `EVD-V19-001..016` confirm `0/22` fixes deployed externally yet (expiry still `2026-12-19`, dual SPF `PermError`, headers absent)
- **hypotheses:** Deploying `HARDENING-IMPLEMENTATION-PACK.md` closes top P0/P1 risks cleanly once retested
- **evidence_ids:** `REMEDIATION-TRACKER.csv;REMEDIATION-FIX-PROOF-PACK.md;HARDENING-IMPLEMENTATION-PACK.md`
- **finding_path_ids_updated:** `V8-FND-01..15;REM-01..22`
- **transition_status:** `READY_PENDING_OWNER_PATCHING`
- **limitations:** Requires owner deployment window before Track H repeat tests run
- **blockers:** `Owner deployment pending`
- **next_action:** Run `RETEST-PLAN.md` immediately after P0 domain renewal & SPF/plugin patches deploy
- **human_reviewer_requirement:** `System Owner / QA`
