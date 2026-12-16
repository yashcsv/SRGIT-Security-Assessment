# Skill Specification — `attack-path-decomposition` (`§11.15`)

- **task_id:** `Q10`
- **input_source_ids:** `SRGIT-V12-Complete-Report;EVD-001..029;EVD-V8-001..006`
- **scope_id_and_test_level:** `SCP-01..03 (ALL)`
- **assets_reviewed:** `AST-001..014`
- **exact_tools_selected:** Lossless YAML card decomposition matching V12 AP-01..12 without merging or dropping steps
- **tools_considered_not_used:** Automated LLM chain generators without transition evidence (rejected per §2.1 & §14)
- **work_actually_performed:** Decomposed all 12 canonical paths (`AP-01`–`AP-12`) into 36 atomic transition cards (`T01`, `T02`, `T03`)
- **observed_facts:** 100% of external `T01` preconditions mapped to verified `EVD-*`; 0/12 paths reach `P4` without `R2`/`R3`
- **hypotheses:** Transition dependencies across `AP-01..12` require staged execution to confirm or refute server-side barriers
- **evidence_ids:** `AP-01-AP-12-REGISTER.csv;ATTACK-PATH-EXECUTION-BOARD.csv;36 YAML cards`
- **finding_path_ids_updated:** `V8-FND-01..15;AP-01..12`
- **transition_status:** `COMPLETE_DECOMPOSITION`
- **limitations:** R2/R3/R4 transitions remain strictly `BLOCKED` or `NOT_TESTED`
- **blockers:** `BLK-02;BLK-03;BLK-10`
- **next_action:** Execute pending T02/T03 cards only inside approved staging replica
- **human_reviewer_requirement:** `Lead Operator / QA`
