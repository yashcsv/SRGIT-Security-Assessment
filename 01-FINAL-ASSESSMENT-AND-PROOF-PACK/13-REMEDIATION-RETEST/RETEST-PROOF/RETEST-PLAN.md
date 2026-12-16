# SRGIT V19 — Remediation & Retest Proof Plan (`13-REMEDIATION-RETEST/RETEST-PROOF/RETEST-PLAN.md`)

> **QA Mandate (`1.md` §9 & §14):** No finding moves to `VERIFIED` based on version numbers or owner statements alone. Repeat the exact original condition, record before/after SHA-256 evidence, and run a functional regression test.

## Sample Formal Retest Proof Templates (`PROOF-FIX-0001` .. `0005` + `0008` + `0017` + `0018`)

```yaml
proof_record_id: "PROOF-FIX-0001"
finding_id: "V8-FND-01"
attack_path_id: "AP-02"
remediation_id: "REM-01"
root_cause: "Two simultaneous v=spf1 TXT records at OrderBox NS causing RFC 7208 PermError + absent _dmarc TXT"
change_owner: "Domain/Mail Owner"
change_ticket: "PENDING"
environment: "production-read-only"
before_evidence_ids: ["EVD-V8-004", "EVD-V19-002"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "OrderBox authoritative NS returns exactly ONE valid v=spf1 record, active DKIM key, and v=DMARC1 policy"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Send legitimate business test mail via authorized relay and verify PASS SPF/DKIM/DMARC headers"
residual_risk: "Monitor rua= aggregate reports until transitioning p=none -> p=quarantine -> p=reject"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0002"
finding_id: "V8-FND-02"
attack_path_id: "AP-03"
remediation_id: "REM-02"
root_cause: "Elementor Pro 4.2.1 deployed (< 4.2.2 fix for CVE-2026-32475 CWE-434 file upload validation bypass)"
change_owner: "CMS Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-010", "EVD-V19-004"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "DOM frontend.min.js reports >= 4.2.2; PHP execution blocked in uploads/; benign upload validation enforced in staging"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Verify Contact Form 7 and Elementor widgets render cleanly"
residual_risk: "Confirm zero leftover unauthorized PHP files inside wp-content/uploads/"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0008"
finding_id: "V8-FND-15 (Domain Expiry)"
attack_path_id: "AP-02"
remediation_id: "REM-08"
root_cause: "RDAP expiration date 2026-12-19T13:31:56Z within 15-day criticality window"
change_owner: "Domain Owner"
change_ticket: "PENDING"
environment: "production-read-only"
before_evidence_ids: ["EVD-V19-001"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Live rdap.verisign.com query returns updated expiration >= 2027-12-19 and clientTransferProhibited active"
actual_retest_result: "PENDING_OWNER_RENEWAL"
functional_regression_check: "DNS resolution across OrderBox NS unchanged"
residual_risk: "Confirm registrar account MFA and auto-renew payment method"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0017"
finding_id: "V8-FND-13"
attack_path_id: "AP-10"
remediation_id: "REM-17"
root_cause: "WordPress REST CORS dynamically mirrors untrusted Origin & Origin: null alongside ACAC: true"
change_owner: "Application Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-026", "EVD-V8-005"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "OPTIONS/GET /wp-json/* with Origin: https://untrusted.example or Origin: null omits ACAC: true and omits untrusted ACAO"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Same-origin wp-admin block editor & www.srgit.com fonts/widgets function normally"
residual_risk: "Keep X-WP-Nonce CSRF enforcement verified"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0018"
finding_id: "V8-FND-14"
attack_path_id: "AP-01;AP-11"
remediation_id: "REM-18"
root_cause: "Web server omits HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy & CSP on public responses"
change_owner: "Website/Hosting Owner"
change_ticket: "PENDING"
environment: "production-read-only"
before_evidence_ids: ["EVD-010-HDR", "EVD-V8-003", "EVD-V8-006"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Live Chrome & curl header sweep confirm all 6 security headers + HSTS across srgit.com -> www.srgit.com"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Zero broken assets or console errors across homepage, services, portfolio, contact-us"
residual_risk: "Migrate report-only CSP cleanly to enforced mode"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```
