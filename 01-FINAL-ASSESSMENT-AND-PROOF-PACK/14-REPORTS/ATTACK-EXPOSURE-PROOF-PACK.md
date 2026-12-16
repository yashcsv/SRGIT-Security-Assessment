# Document 4 — Attack/Exposure Proof Pack (`14-REPORTS/ATTACK-EXPOSURE-PROOF-PACK.md`)

> **Schema Compliance (`1.md` §8.4):** Structured `PROOF-ATTACK-XXXX` records per confirmed external/schema exposure and transition without overstating `P1`/`P2` conditions as `P4` production compromise.

```yaml
proof_record_id: "PROOF-ATTACK-0001"
finding_id: "V8-FND-01"
attack_path_id: "AP-02"
transition_ids: ["AP-02-T01", "AP-02-T02"]
asset_id: "AST-002"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Authoritative DNS reachable at sunrise.earth.orderbox-dns.com"]
canary_id: null
test_objective: "Verify whether OrderBox DNS publishes valid single SPF, DMARC, CAA & DNSSEC controls"
expected_secure_result: "Single v=spf1 record + published v=DMARC1 + CAA + signed DS"
actual_observation: "OrderBox SOA 2026011403 returns TWO v=spf1 records (titan ~all & google -all -> PermError), absent _dmarc, absent CAA (ancount=0), delegationSigned:false, expiry 2026-12-19"
proof_level: "P2"
transition_status: "CONFIRMED"
path_status: "PARTIALLY_CONFIRMED"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-V8-004", "EVD-V19-001", "EVD-V19-002", "EVD-V19-002B"]
limitations: ["T03 controlled spoofed email delivery blocked by missing R2 test mailbox"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0002"
finding_id: "V8-FND-02"
attack_path_id: "AP-03"
transition_ids: ["AP-03-T01", "AP-03-T02"]
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Crawled homepage & 54 sitemap URLs accessible read-only"]
canary_id: null
test_objective: "Determine if Elementor Pro 4.2.1 (CVE-2026-32475) is live AND whether any public upload widget exposes unauth upload"
expected_secure_result: "Elementor Pro >= 4.2.2 OR zero unauthenticated dangerous upload widgets"
actual_observation: "frontend.min.js?ver=4.2.1 confirmed in CVE range <=4.2.1; audit of all 54 sitemap URLs found 0 <input type=file> widgets (T02 DISPROVED on current public surface)"
proof_level: "P1"
transition_status: "DISPROVED"
path_status: "DISPROVED_FOR_TESTED_CONFIGURATION"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-010", "EVD-018", "EVD-026", "EVD-V19-004"]
limitations: ["Private/non-sitemap pages untested; upgrading to >=4.2.2 remains P0 mandatory"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0003"
finding_id: "V8-FND-03"
attack_path_id: "AP-01"
transition_ids: ["AP-01-T01", "AP-01-T02"]
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Public script URL & response headers readable"]
canary_id: null
test_objective: "Confirm Max Mega Menu 3.10.6 version match (CVE-2026-134992 <=3.10.10) & public CSP absence"
expected_secure_result: "Plugin >= 3.10.11 + enforcing CSP"
actual_observation: "maxmegamenu.js?ver=3.10.6 + megamenu-pro 2.4.2 + 0 public CSP observed; active XSS canary skipped (BLK-03/10)"
proof_level: "P2"
transition_status: "CONFIRMED"
path_status: "PARTIALLY_CONFIRMED"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-010", "EVD-026", "EVD-V8-003", "EVD-V19-004"]
limitations: ["R3 staging XSS verification blocked"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0004"
finding_id: "V8-FND-04"
attack_path_id: "AP-04"
transition_ids: ["AP-04-T01", "AP-04-T02"]
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Yoast REST endpoint enabled"]
canary_id: null
test_objective: "Verify Yoast SEO Premium 26.8 (<28.9 CVE-2026-120413) & /yoast/v1/get_head anonymous availability"
expected_secure_result: "Yoast >= 28.9 & private content stripped"
actual_observation: "HTML comment confirms Yoast 26.8 and live GET /wp-json/yoast/v1/get_head?url=https://www.srgit.com/ returned 200 OK; synthetic private post check blocked (BLK-03)"
proof_level: "P2"
transition_status: "CONFIRMED"
path_status: "PARTIALLY_CONFIRMED"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-018", "EVD-V8-003", "EVD-V19-004"]
limitations: ["Unpublished private post disclosure untested without staging canary"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0005"
finding_id: "V8-FND-05 / V8-FND-06"
attack_path_id: "AP-08;AP-09"
transition_ids: ["AP-08-T01", "AP-08-T02", "AP-09-T01", "AP-09-T02"]
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Public web & wp-json endpoints"]
canary_id: null
test_objective: "Verify admin username disclosure, login perimeter MFA cues, Application Passwords, & Angie/MCP enforcement"
expected_secure_result: "No username leak, visible MFA, disabled unused App Passwords & admin execute routes"
actual_observation: "admin disclosed across 5 vectors; wp-login has_mfa_or_captcha_hint:false; authorize-application 302; Angie 1.1.19/MCP schema active & enforced 401/403/404 unauth across 12 probes"
proof_level: "P2"
transition_status: "CONFIRMED"
path_status: "PARTIALLY_CONFIRMED"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-014", "EVD-016", "EVD-026", "EVD-V8-003"]
limitations: ["Post-auth MFA/lockout & R2 Angie roles not tested (BLK-02/10)"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0006"
finding_id: "V8-FND-13"
attack_path_id: "AP-10"
transition_ids: ["AP-10-T01", "AP-10-T02"]
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["REST CORS enabled on /wp-json/*"]
canary_id: null
test_objective: "Reproduce arbitrary untrusted Origin & Origin: null reflection with ACAC: true"
expected_secure_result: "Untrusted/null origins rejected from ACAO+ACAC"
actual_observation: "Live curl confirmed ACAO: https://untrusted-audit-check.example + ACAC: true and ACAO: null + ACAC: true on 200 & 401"
proof_level: "P2"
transition_status: "CONFIRMED"
path_status: "PARTIALLY_CONFIRMED"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-026", "EVD-V8-005"]
limitations: ["Authenticated browser-read canary blocked by missing R2 session (BLK-02)"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0007"
finding_id: "V8-FND-11 / V8-FND-14"
attack_path_id: "AP-11;AP-12"
transition_ids: ["AP-11-T01", "AP-11-T02", "AP-12-T01", "AP-12-T02"]
asset_id: "AST-003/AST-005/AST-008"
scope_id: "SCP-01/SCP-OOS-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Homepage DOM & passive VT API"]
canary_id: null
test_objective: "Verify third-party browser dependencies, security header absence & related-domain VT flags"
expected_secure_result: "Pinned SRI assets, enforcing CSP/HSTS, clean linked domains"
actual_observation: "0/41 SRI, 17/17 missing noopener, @import studioux.in, unpkg CORB, 8 font CORS errors, 0 sec headers, srgit.in 3 mal/2 susp linked in robots.txt/admin JSON"
proof_level: "P2"
transition_status: "CONFIRMED"
path_status: "PARTIALLY_CONFIRMED"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-010", "EVD-011", "EVD-015", "EVD-V8-003", "EVD-V19-003"]
limitations: ["Active third-party/sibling probing out of scope (BLK-09)"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0008"
finding_id: "V8-FND-07"
attack_path_id: "AP-05"
transition_ids: ["AP-05-T01", "AP-05-T02"]
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Public HTML & REST schema"]
canary_id: null
test_objective: "Verify Elementor Core 4.2.3 version, vulnerable /elementor/v1/post schema args (CVE-2026-11905), and unauth 401 guard"
expected_secure_result: "Elementor >= 4.3.6 and unauthenticated denied"
actual_observation: "4.2.3 & is_public/keys_conversion_map schema verified live; unauth GET /elementor/v1/post?is_public=false returned 401 Unauthorized"
proof_level: "P1"
transition_status: "CONFIRMED"
path_status: "NOT_TESTED_R2"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-010", "EVD-016", "EVD-V8-003", "EVD-V19-004", "EVD-V19-012"]
limitations: ["Contributor CVE-2026-11905 private draft canary blocked by missing R2 account (BLK-02)"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0009"
finding_id: "V8-FND-08 / V8-FND-12"
attack_path_id: "AP-05"
transition_ids: ["AP-05-T01"]
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Multi-page DOM ?ver= query strings"]
canary_id: null
test_objective: "Confirm deployed Premium Addons 4.11.117 & Ultimate Addons 1.36.41 versions on live pages"
expected_secure_result: "Plugins updated >= 4.11.120 and >= 1.45.2.1"
actual_observation: "Both outdated ?ver=4.11.117 and ?ver=1.36.41 confirmed across /, /services/, /contact-us/ (EVD-V19-012)"
proof_level: "P1"
transition_status: "CONFIRMED"
path_status: "NOT_TESTED_R2"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-018", "EVD-V8-002", "EVD-V19-012"]
limitations: ["Contributor XSS widget verification requires R2 role & R3 staging (BLK-02/03)"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0010"
finding_id: "V8-FND-09"
attack_path_id: "AP-06"
transition_ids: ["AP-06-T01", "AP-06-T02"]
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Public plugin readme.txt & REST API"]
canary_id: null
test_objective: "Verify Image Optimizer 1.7.7 (CVE-2026-109889) & unauthenticated /stats /backups response"
expected_secure_result: "Version >= 1.7.8 & readme/admin routes protected"
actual_observation: "image-optimization/readme.txt returned 200 OK Live 2026-12-04 (Stable tag 1.7.7); /stats 401 & /backups 404 unauth"
proof_level: "P1"
transition_status: "CONFIRMED"
path_status: "PARTIALLY_CONFIRMED"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-026", "EVD-V8-003", "EVD-V8-005", "EVD-V19-004", "EVD-V19-010"]
limitations: ["Admin+ path-traversal delete canary blocked/prohibited on prod (BLK-02/03/10)"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0011"
finding_id: "V8-FND-10"
attack_path_id: "BL-01 (Non-AP Flow)"
transition_ids: []
asset_id: "AST-003"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Public Contact Form 7 DOM across pages"]
canary_id: null
test_objective: "Verify CF7 6.1.7 (< 6.2.5) and visible CAPTCHA/Turnstile presence on public enquiry forms"
expected_secure_result: "CF7 >= 6.2.5 and anti-bot challenge present"
actual_observation: "wpcf7-f2548 forms lack CAPTCHA/Turnstile and serve ?ver=6.1.7 live across /, /services/, /contact-us/"
proof_level: "P1"
transition_status: "CONFIRMED"
path_status: "BLOCKED_BY_PREREQUISITE"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-010", "EVD-015", "EVD-V8-003", "EVD-V19-010", "EVD-V19-012"]
limitations: ["Live enquiry submission rate-limit untested on production (BLK-03)"]
reviewer_status: "VERIFIED_QA"
```

```yaml
proof_record_id: "PROOF-ATTACK-0012"
finding_id: "V8-FND-15"
attack_path_id: "AP-02;AP-08"
transition_ids: ["AP-02-T02"]
asset_id: "AST-001;AST-002;AST-003;AST-004"
scope_id: "SCP-01"
environment: "production"
test_level: "R1"
starting_access: "unauthenticated"
preconditions: ["Live RDAP, DNS, TLS ciphers & public info files"]
canary_id: null
test_objective: "Verify domain expiry countdown, DNS CAA/DNSSEC, TLS cipher hygiene, and public recon/info files"
expected_secure_result: "Expiry > 1 year, CAA+DS present, AEAD TLS only, info files 403/404, security.txt 200"
actual_observation: "RDAP expires 2026-12-19 (15d left), CAA ancount=0, DS absent, 9-SAN cert includes cpanel/webmail, readme.html 200, security.txt 404; positively TLSv1.3/1.2 AEAD only (RC4/RSA/CBC rejected)"
proof_level: "P2"
transition_status: "CONFIRMED"
path_status: "PARTIALLY_CONFIRMED"
real_sensitive_data_accessed: false
bulk_access_performed: false
state_change_performed: false
evidence_ids: ["EVD-V19-001", "EVD-V19-002B", "EVD-V19-005", "EVD-V19-010", "EVD-V19-012", "EVD-V19-014"]
limitations: ["Registrar portal billing & MFA state unverified without panel evidence (BLK-04/06)"]
reviewer_status: "VERIFIED_QA"
```

