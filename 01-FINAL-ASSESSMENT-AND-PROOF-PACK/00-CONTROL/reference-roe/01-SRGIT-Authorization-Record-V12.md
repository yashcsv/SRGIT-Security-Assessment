# Authorization Record — SRGIT Adversarial Security Assessment (V12)

## 1. Engagement Metadata

| Field | Value |
|---|---|
| Engagement ID | `ENG-SRGIT-2026-01` |
| Document version | V12 |
| Target organization | SRGIT |
| Primary authorized target | `https://srgit.com/` |
| Canonical hostnames | `srgit.com`, `www.srgit.com` (subject to canonical-host verification) |
| Engagement owner / authorizer | CEO of SRGIT |
| Assessment type | Authorized external adversarial security assessment and penetration test |
| Execution environment | Google Antigravity |
| Testing perspectives | External unauthenticated; authenticated and internal only where separately scheduled |
| Authorization source | Master Engagement Directive (`main_prompt.md`) and this signed record |
| Engagement start | `2026-12-02T14:50:57+05:30` |
| Local time zone | India Standard Time (UTC+05:30) |

> **Authorization control:** A business objective, senior-management instruction, or discovery of an asset does not by itself authorize testing of that asset or technique. This record and its signed schedules define the authorized boundaries.

## 2. Purpose and Objectives

SRGIT authorizes an adversarial assessment to measure the security of its approved systems and improve its ability to prevent, detect and respond to attacks. Objectives are to:

1. Identify externally reachable weaknesses and exposed trust boundaries.
2. Assess unauthenticated and authenticated security controls.
3. Validate authorization boundaries using company-provided test identities and synthetic data.
4. Assess approved internal systems listed in a signed Internal Scope Schedule.
5. Validate approved state-changing workflows in staging or specifically designated test environments.
6. Assess security monitoring, alerting, escalation and incident-response capabilities.
7. Document evidence-backed attack paths, prerequisites, potential business impact and defensive controls.
8. Deliver prioritized remediation and repeatable retest criteria.

The objective is to measure resilience, not to cause an outage, destroy production information, obtain real users' credentials, or access or retain real customer or employee information.

## 3. Authorized Testing Perspectives

| Perspective | Status | Permitted purpose |
|---|---|---|
| External unauthenticated | Approved for the primary target under the RoE | Public pages, endpoints, authentication boundaries and exposed services |
| External authenticated | Requires named test accounts and role schedule | Role permissions, session controls, account lifecycle and approved application functions |
| Internal network | Not included by default; requires signed internal schedule | Assessment of specifically listed internal assets |
| Administrative / privileged | Requires purpose-limited test accounts and explicit approval | Privileged controls, segregation of duties and auditability |
| Staging / test | Requires environment-owner confirmation | Approved state-changing validation with synthetic data |
| Production state-changing | Requires separate written change approval for each operation | Narrow, reversible, low-impact validation with rollback and monitoring |

## 4. Authorized Asset Scope

### 4.1 Confirmed baseline

| Asset ID | Asset | Type | Initial status |
|---|---|---|---|
| `AST-001` | `https://srgit.com/` | Primary website | `IN_SCOPE_CONFIRMED` |
| `AST-002` | `srgit.com` | Apex domain and public DNS/email-authentication records | `IN_SCOPE_CONFIRMED` |
| `AST-003` | `https://www.srgit.com/` | Canonical hostname | `IN_SCOPE_LIMITED` pending canonical verification |

### 4.2 Additional assets

Subdomains, IP addresses, APIs, administrative portals, cloud resources, mail systems, repositories, internal networks, staging environments and supplier services must be recorded in an approved scope schedule before active testing.

Each entry must specify exact identifier, owner, environment, testing perspective, permitted techniques, exclusions, test window, rate limits, test identities, data classification, emergency contact and rollback owner.

### 4.3 Scope classifications

| Classification | Meaning | Permitted activity |
|---|---|---|
| `IN_SCOPE_CONFIRMED` | Explicitly listed and approved | Only scheduled techniques and windows |
| `IN_SCOPE_LIMITED` | Approved for specified checks | Only expressly listed checks |
| `DISCOVERED_UNVERIFIED` | Discovered but not approved | Passive observation and reporting |
| `PENDING_OWNER_CONFIRMATION` | Ownership or authority unconfirmed | No active testing |
| `THIRD_PARTY_EXCLUDED` | Supplier or other third-party asset | No testing without that party's written authorization |
| `OUT_OF_SCOPE_CONFIRMED` | Explicitly excluded | No testing |

Discovery never automatically expands scope. Shared IPs, DNS relationships, common hosting, embedded scripts and links do not establish authorization over neighboring systems or provider infrastructure.

## 5. Test Identities and Data

The company may provide dedicated test identities for relevant roles. Each must have a documented owner, role, validity period, MFA configuration, revocation procedure and synthetic records.

Credential-control testing may use synthetic credentials, company-approved test accounts and controlled authentication events. This authorization does not permit collecting, cracking, reusing, disclosing or retaining real employee/customer passwords, session cookies, access tokens or recovery codes.

## 6. State-Changing Validation

State-changing validation is permitted only when the environment and exact operation are approved.

### 6.1 Default authorization

- Staging and dedicated test environments may be used after the owner confirms isolation, synthetic data, backup/snapshot and rollback.
- Production checks are read-only unless a separate change authorization identifies the exact action, account, target record, time window, expected effect, rollback and monitoring.
- Make only the minimum change necessary to validate the control.
- Record and revert test changes where applicable.

### 6.2 Actions requiring separate approval

Examples include editing or publishing content, changing access-control settings, creating/deleting test users, changing plugin/theme configuration, modifying DNS or mail records, changing firewall/WAF policy, altering production files, changing backups or triggering outbound communications.

Approval must identify the exact asset, operation, test data, operator, window, expected effect, rollback and stop criteria.

### 6.3 Not authorized

This engagement does not authorize destructive testing, denial-of-service, uncontrolled resource exhaustion, malware/web-shell deployment, persistence, command-and-control, destructive file/database operations, real credential theft, real-user impersonation, exfiltration of company data, or attacks on unrelated systems.

Destructive-resilience scenarios must instead use tabletop exercises, isolated labs or a separately governed resilience engagement.

## 7. Approval and Governance

Complete before activity beyond the confirmed baseline:

| Approval item | Required value |
|---|---|
| Authorizing executive | Name, title and signature |
| Engagement lead | Name and contact |
| Technical owner | Name and contact |
| Security / IT owner | Name and contact |
| Approved asset schedule | Attached and versioned |
| Approved techniques schedule | Attached and versioned |
| Test accounts and roles | Securely managed; no passwords in this document |
| Approved source IPs / test network | Exact values |
| Test window | Start/end and time zone |
| Rate and concurrency limits | Explicit values |
| Production change approvals | Change-ticket references |
| Emergency contact | 24/7 contact and escalation path |
| Rollback owner | Name and contact |
| Data handling and retention | Approved policy |

Authorization is valid only for the listed assets, named personnel, approved techniques and stated time window. Material changes require written approval and a versioned update.

## 8. Sign-off

| Role | Name | Signature | Date / Time |
|---|---|---|---|
| CEO / Authorized Executive |  |  |  |
| Engagement Owner |  |  |  |
| Technical Owner |  |  |  |
| Security / IT Owner |  |  |  |

**Document control:** Store this record with engagement evidence. Never store credentials, secrets, private keys or recovery codes in this file.
