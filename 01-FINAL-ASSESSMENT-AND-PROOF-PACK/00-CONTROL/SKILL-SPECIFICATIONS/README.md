# SRGIT V19 — Mandatory Task-Specific Skill Verification & Specification Matrix (`00-CONTROL/SKILL-SPECIFICATIONS/README.md`)

> **Rule (`1.md` §11.15):** Never claim an unlisted skill is installed until verified in the workspace. Below is the verified mapping between the `22` required §11.15 skills and actual installed files inside `red_team_skills` *(external reference outside client package)*, `Specialized Security Skills` *(external reference outside client package)*, `Validation and Reporting Skills` *(external reference outside client package)*, and built-in Antigravity plugins.

| # | Required §11.15 Skill Name | Workspace Verification Status | Exact Verified Reference or V19 Spec Boundary |
|---|---|---|---|
| 1 | `web-security-assessment` | `MAPPED_TO_INSTALLED` | `Specialized Security Skills/SKILL.md` *(external reference outside client package)*, `chrome-devtools SKILL.md` *(external methodology reference)* |
| 2 | `wordpress-security-review` | `MAPPED_TO_INSTALLED` | `WordPress-Security-Skills-dev/skills/rest-api-security/SKILL.md` *(external reference outside client package)*, `authentication-session-security`, `capability-permission-checks`, `file-upload-security`, `ai-llm-integration-security` |
| 3 | `wordpress-hardening-review` | `MAPPED_TO_INSTALLED` | `WordPress-Security-Skills-dev/skills/wp-hardening-best-practices/SKILL.md` *(external reference outside client package)*, `security-headers-csp`, `cron-background-job-security`, `filesystem-security` |
| 4 | `chrome-devtools-review` | `MAPPED_TO_INSTALLED` | `chrome-devtools SKILL.md` *(external methodology reference)*, `cookie-debugging` |
| 5 | `api-security-review` | `MAPPED_TO_INSTALLED` | `AIPentest_Skills-main/api_review/` *(external reference outside client package)*, `postman` plugin (`api-testing`, `ai-readiness`) |
| 6 | `authentication-authorization-review` | `MAPPED_TO_INSTALLED` | `authentication-session-security`, `capability-permission-checks`, `api-property-authorization` |
| 7 | `business-logic-security-review` | `MAPPED_TO_INSTALLED` | `Specialized Security Skills/SKILL (1).md` *(external reference outside client package)*.md) |
| 8 | `source-code-security-review` | `LOCAL_SPEC_ONLY (NO_REPO_BLK-07)` | [source-code-security-review.md](source-code-security-review.md) (plus JS sink audit in `CUSTOM-JS-AND-CONTENT-AUDIT.md`) |
| 9 | `dependency-vulnerability-review` | `MAPPED_TO_INSTALLED` | `dependency-supply-chain-security` + Endor `dependency-reviewer` |
| 10 | `vulnerability-intelligence` | `MAPPED_TO_INSTALLED` | `tavily` + Endor `vulnerability-explainer` + `virustotal/threat-intelligence` |
| 11 | `asset-and-trust-boundary-review` | `MAPPED_TO_INSTALLED` | `Specialized Security Skills/SKILL (2).md` *(external reference outside client package)*.md) + `ANTIGRAVITY_TARGET_INFORMATION_MASTER_PROMPT.md` |
| 12 | `attack-path-decomposition` | `LOCAL_SPEC_IN_V19` | [attack-path-decomposition.md](attack-path-decomposition.md) & `AP-01-AP-12-REGISTER.csv` (`36` cards) |
| 13 | `attack-path-validation` | `MAPPED_TO_INSTALLED` | `vulnerability-validation SKILL.md` *(external reference outside client package)* (`evidence-bundle.md`, `proof-harness-router.md`) |
| 14 | `synthetic-canary-test-coordination` | `LOCAL_SPEC_BLOCKED_R2_R3` | [synthetic-canary-test-coordination.md](synthetic-canary-test-coordination.md), [CANARY-PREREQUISITES.md](../../06-API-AUTHORIZATION/CANARY-TEST-RESULTS/CANARY-PREREQUISITES.md) & [SYNTHETIC-CASES-REGISTER.md](../../08-BUSINESS-LOGIC/SYNTHETIC-TEST-CASES/SYNTHETIC-CASES-REGISTER.md) |
| 15 | `evidence-management` | `MAPPED_TO_INSTALLED` | `evidence-bundle.md` + SHA-256 `EVIDENCE-LEDGER.csv` custody pipeline |
| 16 | `detection-validation-review` | `LOCAL_SPEC_BLOCKED_EVIDENCE` | [detection-validation-review.md](detection-validation-review.md) & [DETECTION-VALIDATION-MATRIX.csv](../../11-DETECTION-IR/DETECTION-VALIDATION-MATRIX.csv) |
| 17 | `security-report-qa` | `LOCAL_SPEC_EXECUTED` | [security-report-qa.md](security-report-qa.md) -> [REPORT-QA-RESULTS.md](../../15-QA/REPORT-QA-RESULTS.md) |
| 18 | `remediation-retest` | `LOCAL_SPEC_READY` | [remediation-retest.md](remediation-retest.md), [REMEDIATION-FIX-PROOF-PACK.md](../../13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md) & [RETEST-PLAN.md](../../13-REMEDIATION-RETEST/RETEST-PROOF/RETEST-PLAN.md) |
| 19 | `hexstrike-tool-routing` | `LOCAL_SPEC_EXECUTED` | [hexstrike-tool-routing.md](hexstrike-tool-routing.md) & [TOOL-CAPABILITY-MATRIX.md](../TOOL-CAPABILITY-MATRIX.md) |
| 20 | `mcp-connector-governance` | `LOCAL_SPEC_EXECUTED` | [mcp-connector-governance.md](mcp-connector-governance.md) & [MCP-CONNECTOR-REGISTER.md](../MCP-CONNECTOR-REGISTER.md) |
| 21 | `tool-execution-evidence-qa` | `LOCAL_SPEC_EXECUTED` | [tool-execution-evidence-qa.md](tool-execution-evidence-qa.md) & `TOOL-EXECUTION-LOG.csv` |
| 22 | `incident-forensics-review` | `LOCAL_SPEC_PARTIAL_IR` | [incident-forensics-review.md](incident-forensics-review.md) & [HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md](../../14-REPORTS/HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md) |
