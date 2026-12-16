# Skill Specification — `source-code-security-review` (`§11.15`)

- **task_id:** `Q5/Q9/Q16`
- **input_source_ids:** `SRC-001..175;EVD-V19-013;EVD-V19-015`
- **scope_id_and_test_level:** `SCP-01/SCP-02 (R1 public JS/CSS; SAST PHP BLOCKED)`
- **assets_reviewed:** `AST-003 (/wp-content/plugins/* public JS/CSS bundles)`
- **exact_tools_selected:** Python regex static sink scanner (`EVD-V19-013`, `015`) + GitHub MCP repo check (`EVD-V19-008`)
- **tools_considered_not_used:** `sonar-analyze` / Semgrep PHP SAST (blocked by `BLK-07`: zero GitHub repos / no PHP export supplied)
- **work_actually_performed:** Audited 6 public plugin JS files & 4 bespoke `/services/` CSS assets for secrets, `eval`, `innerHTML`, and unsafe jQuery sinks
- **observed_facts:** Custom `1.0.0` bespoke JS/CSS showed 0 secrets/evals; legacy `megamenu-pro/assets/public.js?ver=2.4.2` contains 2 `jquery_html` sinks
- **hypotheses:** 7 bespoke PHP plugins may harbor server-side validation gaps unreachable from client DOM (`BLK-07`)
- **evidence_ids:** `EVD-V19-008;EVD-V19-013;EVD-V19-015;CUSTOM-JS-AND-CONTENT-AUDIT.md`
- **finding_path_ids_updated:** `V8-FND-03;V8-UNK-01..09`
- **transition_status:** `PARTIALLY_TESTED (CLIENT_JS_CLEAN / PHP_BLOCKED)`
- **limitations:** Server-side PHP files cannot be read over HTTP `R1`
- **blockers:** `BLK-07`
- **next_action:** Obtain GitHub repo or PHP/theme zip export and run Semgrep/SonarQube (`REM-21`)
- **human_reviewer_requirement:** `AppSec / Dev Lead`
