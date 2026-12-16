# Skill Specification — `synthetic-canary-test-coordination` (`§11.15`)

- **task_id:** `Q6/Q7/Q8`
- **input_source_ids:** `06-API-AUTHORIZATION;08-BUSINESS-LOGIC;APPROVED-CANARY-GUIDE`
- **scope_id_and_test_level:** `SCP-02 (R2/R3 Staging)`
- **assets_reviewed:** `AST-014 (Pending Staging Clone)`
- **exact_tools_selected:** Canary object design specification (`CAN-API-01..05`, `SYN-01..07`) avoiding real customer data
- **tools_considered_not_used:** Production mutation or enumeration tests (prohibited under V12 RoE & §3.3 stop rules)
- **work_actually_performed:** Defined non-destructive synthetic canary schema (`Subscriber`, `Contributor`, `Editor`, `Admin`, private draft ID, safe PNG/TXT upload)
- **observed_facts:** Unauthenticated `R1` checks already disproved `0/54` upload widgets (`AP-03`) while holding write flows cleanly blocked (`401`/`302`)
- **hypotheses:** Broken object-level authorization (`BOLA`) or Contributor XSS in Elementor/Yoast may trigger once `R2` accounts execute
- **evidence_ids:** `CANARY-PREREQUISITES.md;SYNTHETIC-CASES-REGISTER.md`
- **finding_path_ids_updated:** `V8-FND-02..10;V8-FND-13;AP-03..10`
- **transition_status:** `BLOCKED_BY_PREREQUISITE`
- **limitations:** Zero staging clone or synthetic test roles delivered in workspace
- **blockers:** `BLK-02;BLK-03`
- **next_action:** Provision isolated staging clone + 4 synthetic roles to run `CAN-API-01..05`
- **human_reviewer_requirement:** `Owner / QA`
