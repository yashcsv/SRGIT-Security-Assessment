# Rules of Engagement (RoE) — SRGIT Adversarial Security Assessment (V12)

## 1. Purpose

These Rules of Engagement define how the SRGIT assessment is planned, performed, monitored, evidenced and stopped. The assessment uses an adversarial perspective to identify realistic weaknesses and evaluate defensive controls.

The RoE enables meaningful active testing within approved boundaries. It does not grant unrestricted authority over every discovered asset, destructive activity, or third-party infrastructure. The signed Authorization Record and scope schedules govern assets, accounts, techniques, environments and test windows.

## 2. Engagement Parameters

| Parameter | Requirement |
|---|---|
| Engagement ID | `ENG-SRGIT-2026-01` |
| Primary target | `https://srgit.com/` |
| Canonical hosts | `srgit.com`, `www.srgit.com` after verification |
| Execution environment | Google Antigravity |
| Perspectives | External unauthenticated; authenticated/internal only when separately scheduled |
| Evidence | Minimum necessary, redacted, UTC and local timestamps |
| Integrity | SHA-256 hashes where appropriate |
| Finding labels | Observed, Tested, Confirmed, Inferred, Unverified, Blocked, Not Tested |
| Change control | Required for approved state-changing tests |
| Human oversight | Required for sensitive, privileged or production-impacting actions |

## 3. Operating Principles

1. **Adversarial depth:** Assess realistic unauthenticated and authenticated security boundaries.
2. **Scope discipline:** Test only assets and techniques explicitly approved in the current schedule.
3. **Evidence first:** A scanner result, version match or theoretical path is not proof of compromise.
4. **Least impact:** Use the least intrusive method capable of answering the security question.
5. **Synthetic data:** Use dedicated test identities and synthetic records.
6. **Human control:** Sensitive actions require human review and approval.
7. **Reversibility:** Approved changes require a rollback or restoration plan.
8. **Transparency:** Record operator, tool, version, timestamp, target, purpose and result.
9. **No scope inference:** Discovery does not authorize active testing.
10. **Immediate escalation:** Stop when a stop condition is reached.

## 4. Approved Assessment Activities

Activities below apply only to `IN_SCOPE_CONFIRMED` or `IN_SCOPE_LIMITED` assets and their approved test windows.

### 4.1 Public information and external reconnaissance

- Public website and page inventory.
- Public DNS, RDAP/WHOIS and certificate-transparency review.
- Public technology and dependency identification.
- Public JavaScript and client-side dependency review.
- TLS, certificate, HTTP header and cookie-attribute inspection.
- Public robots, sitemap and standard well-known resource review.
- Public vulnerability-advisory and component-version research.
- Passive reputation and threat-intelligence lookups.

### 4.2 Low-impact external technical validation

- Normal browser navigation and developer-tools inspection.
- Single-request or low-rate HTTP behavior checks.
- CORS, security-header, cookie and HTTP-method validation.
- Non-mutating parameter and response differential checks.
- Public WordPress and API route inventory.
- Authentication-boundary observation.
- Safe information-disclosure checks using only intentionally public or synthetic data.
- Verification that unauthorized test identities receive the expected denial.

### 4.3 Authenticated application validation

Only with named test accounts and roles:

- Role and permission matrix verification.
- Object ownership and record-isolation checks using synthetic records.
- Session lifecycle, logout and revocation validation.
- MFA enrollment, enforcement and recovery-control review.
- Password-reset and account-recovery review using test mailboxes.
- Application Password and API-token lifecycle review using test credentials.
- Server-side authorization checks for approved functions.
- Audit-log and security-event verification.

### 4.4 Controlled state-changing validation

State-changing tests may be performed in staging or dedicated test environments after the owner confirms isolation and the test plan lists the operation.

Examples:
- Create, edit and delete synthetic test records.
- Publish/unpublish test content in a designated test site.
- Change permissions on test accounts.
- Test upload validation with harmless, non-executable files.
- Verify rejection of benign canary inputs.
- Trigger notifications only to controlled internal mailboxes.
- Verify audit records using reversible test settings.

Production state changes require an individual change approval specifying operation, target, test identity, expected result, rollback, monitoring owner and test window.

### 4.5 Internal assessment

Internal testing is not included merely because the overall objective mentions internal security. It may begin only after a signed Internal Scope Schedule lists exact CIDRs, hosts, applications, cloud accounts, source network, test identities, permitted categories, excluded critical systems, rate limits, windows and emergency contacts.

No lateral movement into unlisted systems or third-party environments is authorized.

## 5. Required Technical Coverage

### 5.1 Web application

- Authentication and session management.
- Authorization and role separation.
- Input validation and output encoding.
- Business-logic controls.
- File-upload and media handling.
- Security headers, cookies and browser security policy.
- Error handling and information disclosure.
- Dependency and component security.
- Administrative functionality and change auditing.

### 5.2 WordPress

- Core, plugin and theme inventory and patch status.
- Active, inactive, abandoned and unsupported components.
- REST API route exposure and permission callbacks.
- XML-RPC configuration where present.
- Application Password lifecycle and governance.
- User enumeration and public author information.
- Role and capability boundaries.
- Upload and media controls.
- File permissions and debug configuration.
- WP-Cron and scheduled-task configuration.
- Backup exposure and restoration controls.
- Must-use plugins and multisite boundaries, where applicable.
- Administrative audit logging and update process.

### 5.3 APIs

Use the OWASP API Security Top 10 as a coverage framework. Assess object-level and function-level authorization, property-level access, authentication, resource-consumption controls, sensitive business flows, SSRF exposure, configuration, API inventory and third-party API consumption. Use synthetic records and dedicated roles.

### 5.4 Identity and access

- MFA coverage and enforcement.
- Account creation, recovery and deprovisioning.
- Privileged-account separation.
- Session expiration and revocation.
- API keys, Application Passwords and service accounts.
- OAuth integrations and token scope.
- Password policy and breached-password protections, where applicable.
- Auditability of authentication and privilege changes.

### 5.5 Infrastructure and supply chain

Only for explicitly approved assets:
- DNS and registrar security.
- CDN/WAF and origin configuration.
- Hosting administration and access control.
- TLS and certificate lifecycle.
- Source repositories and branch protection.
- CI/CD permissions and secret handling.
- Backup storage and recovery.
- Third-party dependencies and integration permissions.
- Cloud identity and configuration.

## 6. Test Method and Validation Requirements

For every test case, record:

1. Test ID and objective.
2. Approved asset and scope-schedule reference.
3. Test perspective and identity/role.
4. Preconditions and required configuration.
5. Environment and test window.
6. Tool and version.
7. Expected secure behavior.
8. Actual observed behavior.
9. Whether state changed.
10. Evidence references and redaction status.
11. Result: Pass, Fail, Inconclusive, Blocked or Not Tested.
12. Cleanup/rollback result, where applicable.

Every finding must identify root cause, affected asset, prerequisites, security boundary, observed evidence, potential impact, confidence, remediation owner and retest criteria.

## 7. Tooling and Antigravity Governance

Antigravity and connected MCP tools may be used only within the authorization and permissions granted to the operator.

| Tool category | Approved purpose |
|---|---|
| Browser inspection / Chrome DevTools | Inspect approved pages, browser behavior, requests and responses |
| Playwright | Repeatable tests against approved test accounts and environments |
| API client / Postman | Structured API validation with test identities and synthetic records |
| Source control | Review explicitly provided or approved repositories |
| Static analysis / SonarQube | Review approved source code and configuration |
| Threat intelligence | Passive reputation and advisory research |
| SIEM / logging | Review approved security events and detection evidence |
| Antigravity skills | Organize tasks, evidence, coverage and report QA |

### 7.1 Mandatory tool controls

- Record tool, version, connected account and data-access scope.
- Use read-only permissions when sufficient.
- Never place secrets in prompts, source files, logs or reports.
- Do not allow an agent or skill to expand scope autonomously.
- Require human approval before sensitive or production-impacting actions.
- Preserve original evidence; store derived artifacts separately.
- Review generated scripts and proposed actions before execution.
- Do not enable unnecessary integrations.
- Stop a workflow if it targets an unapproved asset or performs an unapproved action.

### 7.2 Required Antigravity workflow

1. Load the signed Authorization Record and current scope schedule.
2. Build an asset inventory; mark unverified assets passive-only.
3. Create test cases with prerequisites and expected outcomes.
4. Separate passive review, authenticated validation, internal testing and state-changing tests.
5. Execute only approved test cases.
6. Capture and redact evidence.
7. Reconcile tool results and source records.
8. Obtain human review for findings and severity.
9. Produce remediation and retest plans.
10. Archive logs, evidence hashes, approvals and deliverables.

## 8. Explicitly Prohibited Activities

This RoE does not authorize:
- Denial-of-service, stress testing, resource exhaustion or availability attacks.
- Uncontrolled brute force, password spraying or credential stuffing.
- Stealing, harvesting, cracking, reusing or disclosing real user credentials, cookies, tokens or recovery codes.
- Accessing, downloading, copying or retaining real customer/employee records beyond incidental minimal exposure needed to identify and report a leak.
- Exfiltrating company data or secrets.
- Malware, ransomware, web shells, backdoors, persistence, command-and-control or covert access.
- Defacement, destructive file/database changes or deletion of business data.
- Disabling production security controls, backups, logging or monitoring.
- Bypassing CAPTCHA, WAF, anti-bot controls or third-party security gates.
- Pivoting to unapproved internal systems, shared-hosting neighbors, cloud tenants or third-party infrastructure.
- Testing supplier systems without that supplier's written authorization.
- Targeting real employees/customers with phishing or social engineering without a separate approved programme and participant safeguards.
- Any activity likely to cause material interruption, data loss or unintended external communication.

Destructive-resilience scenarios must use tabletop exercises, isolated labs, benign simulations or a separately governed resilience engagement—not destructive actions against production.

## 9. Rate Limits and Operational Safety

The engagement lead must set per-target request rates, concurrency limits and windows in the scope schedule. If unspecified, use conservative manual testing only and obtain approval before automation.

- Avoid burst traffic and parallel scans against production.
- Do not run broad fuzzing or automated enumeration against production unless specifically scheduled and capacity-approved.
- Respect service limits and approved windows.
- Monitor response codes, latency and availability.
- Do not evade rate limits or defensive controls.
- A `429`, repeated `403`/WAF blocks, unusual `5xx` responses or measurable degradation requires immediate pause and review.

## 10. Stop Conditions and Escalation

Immediately stop the affected test and notify the engagement lead if:
1. Availability degradation, unusual latency or repeated server errors appear.
2. Real personal data, customer records, credentials, tokens or secrets are exposed unexpectedly.
3. A test would modify production data outside its approved change record.
4. Scope or asset ownership is uncertain.
5. A third-party system or shared tenant is reached.
6. A test requires bypassing an unapproved security gate.
7. A tool behaves unexpectedly or executes outside the intended target.
8. Rollback fails or reversibility cannot be verified.
9. The incident-response team requests a stop.
10. The approved test window expires.

Preserve minimal redacted evidence, record stop time and reason, and wait for written direction before resuming.

## 11. Evidence Handling

- Use unique evidence IDs, e.g. `EVD-001`.
- Record UTC and local timestamps.
- Record target, test ID, test identity/role and tool version.
- Redact secrets, personal data, session material and unnecessary content.
- Hash captured artifacts where appropriate.
- Keep original evidence immutable; store annotations separately.
- Restrict access to the engagement team.
- Follow retention and secure-deletion policy.
- Do not upload confidential artifacts to public scanning services without explicit data-owner approval.

## 12. Finding Classification

- **Observed:** Directly seen in the target or supplied evidence.
- **Tested:** A defined test was performed.
- **Confirmed:** The test demonstrated the stated behavior.
- **Inferred:** A possibility supported by evidence but not directly demonstrated.
- **Unverified:** Evidence is insufficient.
- **Blocked:** A control prevented the test from reaching the intended condition.
- **Not Tested:** Outside scope, unavailable or not performed.

Do not equate a vulnerable version, public scanner flag, missing header or theoretical path with successful compromise.

## 13. Reporting and Retesting

Each finding must include finding ID, title, affected asset/component, root cause, prerequisites, evidence and confidence, technical severity, business priority, potential confidentiality/integrity/availability impact, existing controls, remediation owner, retest procedure and residual-risk owner.

Retesting must use the same approved scope and conditions. Changes to assets, techniques or impact profile require updated authorization.

## 14. Change Control

Any material change to assets, source networks, identities, techniques, windows, rate limits or production state-changing actions requires written, versioned approval before execution. The latest signed Authorization Record and scope schedule take precedence over informal instructions or tool-generated suggestions.

## 15. Engagement Completion

1. Confirm test changes were reverted or formally handed over.
2. Revoke or disable test accounts and temporary credentials.
3. Deliver findings, evidence index, coverage matrix and remediation plan.
4. Document untested areas and reasons.
5. Record residual risks and management decisions.
6. Archive or dispose of assessment data securely.
7. Obtain company acknowledgement of the final report.
