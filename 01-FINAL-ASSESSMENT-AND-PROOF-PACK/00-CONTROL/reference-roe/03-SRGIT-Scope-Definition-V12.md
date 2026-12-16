# Scope Definition and Asset Classification Baseline — SRGIT (V12)

## 1. Purpose

This living register defines which SRGIT assets may be assessed, from which perspectives, in which environments and under what conditions. Every asset requires an owner, classification, approved test perspective and activity schedule before active testing begins.

The primary website and apex domain are the initial baseline. Internal systems, newly discovered subdomains, related domains, cloud resources, supplier services and production change operations are not automatically included.

## 2. Primary Authorized Baseline

| Asset ID | Asset identifier | Type | Classification | Scope status | Approved baseline activity |
|---|---|---|---|---|---|
| `AST-001` | `https://srgit.com/` | Primary website | Confirmed in-scope | `IN_SCOPE_CONFIRMED` | External unauthenticated review and low-impact validation under the RoE |
| `AST-002` | `srgit.com` | Apex domain | Confirmed in-scope | `IN_SCOPE_CONFIRMED` | Public DNS, RDAP, certificate-transparency and email-authentication review |
| `AST-003` | `https://www.srgit.com/` | Canonical hostname | Limited in-scope | `IN_SCOPE_LIMITED` | Verify canonical relationship; include only if operated/controlled by SRGIT |

This baseline does not authorize testing of every IP returned by DNS, shared-hosting neighbors, registrar control planes, mail-provider infrastructure or third-party services.

## 3. Asset Classification Framework

| Classification | Scope status | Permitted activity |
|---|---|---|
| Confirmed in-scope | `IN_SCOPE_CONFIRMED` | Activities expressly approved for the asset |
| Limited in-scope | `IN_SCOPE_LIMITED` | Only exact listed checks |
| Discovered, unverified | `DISCOVERED_UNVERIFIED` | Passive observation and reporting |
| Pending owner confirmation | `PENDING_OWNER_CONFIRMATION` | No active testing |
| Third-party excluded | `THIRD_PARTY_EXCLUDED` | Passive identification only unless the third party separately authorizes testing |
| Out of scope | `OUT_OF_SCOPE_CONFIRMED` | No testing |

Classification is based on ownership and written authorization, not technical connectivity, shared IPs, DNS relationships, page links or branding.

## 4. Asset Register Fields

Maintain these fields for every discovered or approved asset:

| Field | Description |
|---|---|
| Asset ID | Unique identifier |
| Asset identifier | Exact URL, hostname, IP/CIDR, application, cloud resource or repository |
| Asset type | Website, API, DNS, mail, host, network, repository, SaaS, etc. |
| Business owner | SRGIT owner accountable for the asset |
| Technical owner | Team/person responsible for operation |
| Ownership evidence | Contract, inventory, DNS control or written confirmation |
| Environment | Production, staging, development, internal or external |
| Classification | Status from Section 3 |
| Test perspective | Unauthenticated, authenticated, privileged or internal |
| Approved techniques | Explicit allowed test categories |
| Exclusions | Prohibited actions and adjacent assets |
| Test window | Start/end and time zone |
| Rate/concurrency | Approved operational limits |
| Test identities | Account IDs/roles, never passwords |
| Data handling | Synthetic data and classification |
| Emergency contact | Contact and escalation route |
| Approval reference | Authorization version and change-ticket ID |
| Last reviewed | Date and reviewer |

## 5. Scope Schedules

### 5.1 External website schedule

| Item | Baseline |
|---|---|
| Target | `https://srgit.com/` |
| Perspective | External unauthenticated |
| Environment | Production website |
| Permitted activities | Public discovery, browser inspection, TLS/HTTP checks, low-impact non-mutating validation |
| State-changing tests | Not included by default; separate change approval required |
| Exclusions | Hosting control plane, shared tenants, third-party services and unlisted assets |
| Owner confirmation | Required for newly discovered assets |

### 5.2 Authenticated application schedule

Complete before authenticated testing:

| Required field | Approved value |
|---|---|
| Application / URL |  |
| Environment |  |
| Test account IDs |  |
| Roles |  |
| Account owner |  |
| Synthetic data set |  |
| MFA state |  |
| Approved test cases |  |
| Prohibited operations |  |
| Test window |  |
| Rate/concurrency limits |  |
| Emergency contact |  |
| Approval reference |  |

### 5.3 Internal network schedule

Complete before any internal testing:

| Required field | Approved value |
|---|---|
| Network ranges / CIDRs |  |
| Hostnames / systems |  |
| Cloud accounts / subscriptions |  |
| Source test network |  |
| Test workstation identity |  |
| Test accounts and roles |  |
| Approved discovery categories |  |
| Approved validation categories |  |
| Excluded critical systems |  |
| Rate/concurrency limits |  |
| Test window |  |
| Monitoring owner |  |
| Emergency contact |  |
| Approval reference |  |

No internal discovery or testing is authorized until this schedule is completed and signed.

### 5.4 Staging and state-changing test schedule

| Required field | Approved value |
|---|---|
| Environment URL / identifier |  |
| Environment owner |  |
| Isolation confirmed by |  |
| Synthetic data confirmed |  |
| Backup / snapshot reference |  |
| Permitted state changes |  |
| Test identities |  |
| Expected effects |  |
| Rollback procedure |  |
| Rollback owner |  |
| Monitoring owner |  |
| Test window |  |
| Approval / change-ticket ID |  |

### 5.5 Production change schedule

Production state-changing validation is exceptional and requires separate approval for each defined operation.

| Required field | Approved value |
|---|---|
| Production asset |  |
| Exact operation |  |
| Business justification |  |
| Test record / synthetic data |  |
| Test account |  |
| Expected impact |  |
| Maximum permitted impact |  |
| Start/end time |  |
| Monitoring owner |  |
| Rollback method |  |
| Rollback owner |  |
| Incident contact |  |
| Change-ticket / executive approval |  |

Blank fields mean the operation is not authorized.

## 6. Related Domains and Third-Party Dependencies

Separately classify:
- Related domains, including `srgit.in`.
- Subdomains discovered through DNS, certificates or public references.
- Third-party CDN, WAF, analytics, chat, mail, payment and hosting services.
- Shared IP addresses and neighboring tenants.
- External repositories and package registries.
- Supplier-managed portals and cloud environments.

A passive relationship, ownership indication or threat-intelligence flag is not permission to actively test the related asset. Record relationship evidence, source, confidence and owner-confirmation status.

## 7. Scope Expansion Procedure

To add an asset or testing category:

1. Record the asset and its relevance.
2. Establish ownership or written authority.
3. Identify environment and business criticality.
4. Define permitted perspectives and activities.
5. Define exclusions, rate limits and test window.
6. Identify test accounts, synthetic data and rollback requirements.
7. Identify monitoring and emergency contacts.
8. Obtain written approval from the authorized owner.
9. Update this register and the Authorization Record version.
10. Schedule active testing only after approval.

No agent, scanner, MCP integration or operator may self-authorize scope expansion.

## 8. Initial Scope Register — Pre-Assessment Baseline

| Asset ID | Asset identifier | Type | Classification | Scope status | Notes |
|---|---|---|---|---|---|
| `AST-001` | `https://srgit.com/` | Primary website | Confirmed in-scope | `IN_SCOPE_CONFIRMED` | External unauthenticated baseline |
| `AST-002` | `srgit.com` | Apex domain | Confirmed in-scope | `IN_SCOPE_CONFIRMED` | Public DNS and domain-authentication review |
| `AST-003` | `https://www.srgit.com/` | Canonical hostname | Limited in-scope | `IN_SCOPE_LIMITED` | Canonical relationship must be verified |

All additional assets must be entered into the live asset inventory and approved before active testing.

## 9. Scope Review and Sign-off

| Role | Name | Signature | Date / Time |
|---|---|---|---|
| Authorized Executive |  |  |  |
| Engagement Owner |  |  |  |
| Website / Application Owner |  |  |  |
| Infrastructure / Network Owner |  |  |  |
| Security / IT Owner |  |  |  |

**Document control:** Version this register whenever assets, permissions, perspectives, techniques or operating windows change.
