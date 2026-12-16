# Remediation and Fix Proof Pack (`13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md`)

> **§0.7 Proof Package 4 / §8.5 / §13 Document 5 Compliance:** Structured `PROOF-FIX-0001` through `PROOF-FIX-0022` records covering every remediation item (`REM-01`–`REM-22`) tracked in [REMEDIATION-TRACKER.csv](../REMEDIATION-TRACKER.csv). Per §9 and §14, no item is marked `VERIFIED` until the original test condition is repeated after deployment with SHA-256 after-evidence and a clean functional regression check.

---

```yaml
proof_record_id: "PROOF-FIX-0001"
finding_id: "V8-FND-01"
attack_path_id: "AP-02"
remediation_id: "REM-01"
root_cause: "Two simultaneous v=spf1 TXT records at OrderBox NS causing RFC 7208 PermError + absent _dmarc TXT"
change_owner: "Domain/Mail Owner"
change_ticket: "PENDING"
environment: "production-read-only"
before_evidence_ids: ["EVD-V8-004", "EVD-V19-002", "EVD-V19-002B", "EVD-V19-014"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "OrderBox authoritative NS returns exactly ONE valid v=spf1 record, active DKIM key, and v=DMARC1 policy"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Confirm Google Workspace mail delivery passes SPF/DKIM/DMARC alignment"
residual_risk: "Monitor rua= aggregate reports before advancing p=none -> p=quarantine -> p=reject"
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
before_evidence_ids: ["EVD-010", "EVD-018", "EVD-V19-004", "EVD-V19-010", "EVD-V19-012"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "DOM frontend.min.js reports >= 4.2.2; PHP execution blocked in uploads/; benign upload validation enforced in staging"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Verify Contact Form 7 and Elementor Pro templates render without console errors"
residual_risk: "Inspect wp-content/uploads/ internally for pre-existing unexpected scripts"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0003"
finding_id: "V8-FND-03"
attack_path_id: "AP-01"
remediation_id: "REM-03"
root_cause: "Max Mega Menu 3.10.6 (< 3.10.11 CVE-2026-134992 Stored XSS) + unpatched 19-month-old megamenu-pro 2.4.2"
change_owner: "CMS Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-010", "EVD-026", "EVD-V19-004", "EVD-V19-012", "EVD-V19-013"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "maxmegamenu.js reports ?ver>=3.10.11; megamenu-pro upgraded or cleanly decommissioned; jquery_html sinks mitigated"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Verify header/mobile navigation menus across /, /services/, /contact-us/"
residual_risk: "Deploy CSP (REM-18) as defense-in-depth against DOM/stored XSS"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0004"
finding_id: "V8-FND-04"
attack_path_id: "AP-04;AP-07"
remediation_id: "REM-04"
root_cause: "Yoast SEO / Premium v26.8 (< 28.9 / < 27.6.1) exposing unauth /yoast/v1/get_head & Author+ .htaccess RCE advisory"
change_owner: "CMS Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-018", "EVD-026", "EVD-V8-003", "EVD-V19-004", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "HTML comment/meta reports Yoast >= 28.9 (Core) / >= 27.6.1 (Premium); staging private post /yoast/v1/get_head returns 404/stripped"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Verify canonical tags, OpenGraph metadata, and sitemaps remain intact"
residual_risk: "Audit WordPress Author+ role membership (REM-09)"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0005"
finding_id: "V8-FND-09"
attack_path_id: "AP-06"
remediation_id: "REM-05"
root_cause: "Image Optimizer by Elementor 1.7.7 (< 1.7.8 fix for CVE-2026-109889 CWE-22 arbitrary file deletion)"
change_owner: "CMS Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-026", "EVD-V8-005", "EVD-V19-004", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "readme.txt >= 1.7.8 (or restricted/removed); path traversal payloads rejected in staging canary"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Verify media library image compression operates cleanly"
residual_risk: "Restrict readme.txt public access (REM-19)"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0006"
finding_id: "V8-FND-07;V8-FND-08;V8-FND-10;V8-FND-12;V8-UNK-07;V8-UNK-09"
attack_path_id: "AP-05"
remediation_id: "REM-06"
root_cause: "Outdated Elementor Core 4.2.3, Premium Addons 4.11.117, UAE 1.36.41, CF7 6.1.7 plus unverified CookieYes / The Plus Addons / 7 custom 1.0.0 add-ons"
change_owner: "CMS Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-010", "EVD-018", "EVD-V19-004", "EVD-V19-012", "EVD-V19-015"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Elementor >= 4.3.6, Premium Addons >= 4.11.120, UAE >= 1.45.2.1, CF7 >= 6.2.5; CookieYes >= 3.5.8 & The Plus Addons >= 6.6.0/6.3.7 verified"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Visual & REST rendering parity across homepage, /services/, /portfolio/, /contact-us/"
residual_risk: "Bespoke 7 PHP plugins still require SAST review (REM-21)"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0007"
finding_id: "V8-FND-05"
attack_path_id: "AP-09"
remediation_id: "REM-07"
root_cause: "Angie AI Assistant 1.1.19 registers /angie/v1/super-admin/* and /mcp/* surfaces in wp-json schema"
change_owner: "App Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-014", "EVD-016", "EVD-V8-003", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Unused Angie/MCP plugins deactivated or restricted to allowlisted admin roles with audit logging verified in /wp-json/ schema"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Editor/Author workflows function cleanly with low-priv R2 denial verified"
residual_risk: "Audit prior Angie AI prompt/execution history"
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
functional_regression_check: "OrderBox NS resolution unchanged across apex & www"
residual_risk: "Confirm registrar auto-renew billing card and hardware MFA"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0009"
finding_id: "V8-FND-05"
attack_path_id: "AP-08"
remediation_id: "REM-09"
root_cause: "WordPress /wp-login.php lacks visible MFA/challenge; cPanel & OrderBox panel MFA/account hygiene unverified"
change_owner: "Identity/Hosting Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-V8-003", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "MFA challenge confirmed for synthetic Admin/Editor logins in staging; privileged roster pruned and signed"
actual_retest_result: "PENDING_OWNER_DEPLOYMENT"
functional_regression_check: "Authorized admins retain smooth SSO/TOTP login with break-glass recovery codes"
residual_risk: "Rotate shared legacy credentials and session salts"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0010"
finding_id: "V8-FND-05"
attack_path_id: "AP-08;AP-09"
remediation_id: "REM-10"
root_cause: "WordPress Application Passwords active (/wp-admin/authorize-application.php 302); uninventoried integration tokens"
change_owner: "CMS/Integration Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-026", "EVD-V8-003", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Application Passwords disabled via filter if unused (or 100% inventoried) and authorize-application returns 403/disabled"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Essential REST/CMS admin integrations unaffected"
residual_risk: "Verify 90-day rotation schedule for retained keys"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0011"
finding_id: "V8-FND-06"
attack_path_id: "AP-08"
remediation_id: "REM-11"
root_cause: "Generic admin username (id=1) disclosed via wp/v2/users, /author/admin/, author-sitemap.xml, oEmbed & RSS feeds"
change_owner: "CMS Owner"
change_ticket: "PENDING"
environment: "production-read-only"
before_evidence_ids: ["EVD-014", "EVD-026", "EVD-V8-003", "EVD-V8-006", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "All 5 unauthenticated R1 vectors omit generic admin login slug and map posts to non-privileged display aliases"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Blog posts, RSS readers, and SEO authorship schema render cleanly without exposing login username"
residual_risk: "Ensure ?author=1 redirect/enumeration also disabled"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0012"
finding_id: "V8-FND-05;V8-FND-10"
attack_path_id: "BL-01;AP-08"
remediation_id: "REM-12"
root_cause: "CF7 wpcf7-f2548 forms lack visible Turnstile/CAPTCHA; wp-login.php rate limiting & lockout policy unverified"
change_owner: "App/Hosting Owner"
change_ticket: "PENDING"
environment: "staging then production-read-only"
before_evidence_ids: ["EVD-010", "EVD-V8-003", "EVD-V19-012"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "CF7 DOM includes active Turnstile widget; staging <=10-attempt synthetic login test confirms progressive throttling/lockout + alert"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Legitimate enquiry submission completes cleanly in staging with Turnstile token"
residual_risk: "Validate server-side Turnstile verification cannot be stripped by POST tampering"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0013"
finding_id: "V8-FND-11"
attack_path_id: "AP-12"
remediation_id: "REM-13"
root_cause: "Related domains srgit.in (3 mal / 2 susp) & ar.srgit.com (1 mal) retain VirusTotal flags and live links inside robots.txt/contact-us/admin JSON"
change_owner: "Domain/Security Owner"
change_ticket: "PENDING"
environment: "production-read-only & passive_osint"
before_evidence_ids: ["EVD-010", "EVD-011", "EVD-026", "EVD-V19-003"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Dead/malicious srgit.in & ar.srgit.com references removed from robots.txt, user metadata & pages; signed disposition on srgit.in"
actual_retest_result: "PENDING_OWNER_ACTION"
functional_regression_check: "No broken canonical links on www.srgit.com"
residual_risk: "Monitor VT/Safe Browsing reputation re-scans post-cleanup"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0014"
finding_id: "V8-FND-11"
attack_path_id: "AP-11"
remediation_id: "REM-14"
root_cause: "Bare unpkg.com script CORB/redirect, external studioux.in CSS @import without SRI, 0/41 scripts with SRI, 17/17 missing noopener"
change_owner: "Web/Vendor Owner"
change_ticket: "PENDING"
environment: "production-read-only"
before_evidence_ids: ["EVD-010", "EVD-015", "EVD-V8-003", "EVD-V19-012"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "0 Chrome console CORB/CORS errors; unpkg.com & external studioux.in CSS hosted locally or SRI-pinned; external links include rel=noopener noreferrer"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Zero styling or font regressions across /, /services/, /portfolio/, /contact-us/"
residual_risk: "Third-party Google Fonts & CDN scripts remain governed by CSP allowlist"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0015"
finding_id: "BH-01..BH-04"
attack_path_id: "ALL"
remediation_id: "REM-15"
root_cause: "Zero verified backup schedule, off-server immutability ACL, RPO/RTO metrics, or clean restore proof in workspace (BLK-04)"
change_owner: "Infra Owner"
change_ticket: "PENDING"
environment: "isolated-staging-recovery"
before_evidence_ids: ["BLOCKER-REGISTER.md"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Signed off-server immutable backup policy & timed clean staging restore verification log"
actual_retest_result: "BLOCKED_ON_OWNER_EVIDENCE"
functional_regression_check: "Restored staging clone serves live homepage & DB cleanly with zero injected files"
residual_risk: "Ensure backup credentials are isolated from cPanel/WP runtime"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0016"
finding_id: "DET-01..DET-05"
attack_path_id: "ALL"
remediation_id: "REM-16"
root_cause: "No centralized Apache, WAF, WP auth, file-integrity or DMARC log pipeline verified; 54-route Chrome sweep caused 0 alerts observed"
change_owner: "Security/IT Owner"
change_ticket: "PENDING"
environment: "staging & siem"
before_evidence_ids: ["EVD-V8-003", "DETECTION-VALIDATION-MATRIX.csv"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Controlled benign auth & admin change events correlate cleanly to SIEM alerts within defined SLA"
actual_retest_result: "BLOCKED_ON_TELEMETRY_ACCESS"
functional_regression_check: "Log ingestion & alert routing operate without overwhelming noise"
residual_risk: "Retain >=90 days searchable audit history off-host"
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
before_evidence_ids: ["EVD-026", "EVD-V8-005", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "OPTIONS/GET /wp-json/* with Origin: https://untrusted.example or Origin: null omits ACAC: true and omits untrusted ACAO"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Same-origin wp-admin block editor & www.srgit.com widgets operate normally"
residual_risk: "Verify X-WP-Nonce enforcement on authenticated REST endpoints"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0018"
finding_id: "V8-FND-14;V8-FND-15"
attack_path_id: "AP-01;AP-11"
remediation_id: "REM-18"
root_cause: "Web server omits HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy & CSP on public responses; 9-SAN cert overlaps cPanel/webmail"
change_owner: "Website/Hosting Owner"
change_ticket: "PENDING"
environment: "production-read-only"
before_evidence_ids: ["EVD-010-HDR", "EVD-V8-003", "EVD-V8-006", "EVD-V19-005", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Live Chrome & curl header sweep confirm all 6 security headers + HSTS across srgit.com -> www.srgit.com; cPanel SAN isolated"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Zero blocked scripts/styles or console CSP errors on core pages"
residual_risk: "Transition Content-Security-Policy-Report-Only to enforced mode"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0019"
finding_id: "V8-FND-15"
attack_path_id: "Recon"
remediation_id: "REM-19"
root_cause: "readme.html, license.txt, wp-links-opml.php, plugin readme.txts return 200; internal library items surface in ?s= search; security.txt returns 404"
change_owner: "Web/Content Owner"
change_ticket: "PENDING"
environment: "production-read-only"
before_evidence_ids: ["EVD-026", "EVD-V8-006", "EVD-V19-010", "EVD-V19-012"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "readme.html, license.txt, wp-links-opml.php return 403/404; .well-known/security.txt returns 200 RFC 9116; library drafts hidden"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Public site search & pages continue serving intended content cleanly"
residual_risk: "Keep WordPress core updates from restoring readme.html via .htaccess rewrite"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0020"
finding_id: "V8-FND-15"
attack_path_id: "AP-02;Availability"
remediation_id: "REM-20"
root_cause: "/wp-cron.php exposed to public HEAD/GET triggers; CAA record count=0 & DNSSEC delegationSigned=false; internal wp-config/FS unverified"
change_owner: "CMS/Hosting Owner"
change_ticket: "PENDING"
environment: "production-read-only & cpanel"
before_evidence_ids: ["EVD-026", "EVD-V19-001", "EVD-V19-002B", "EVD-V19-010"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "DISABLE_WP_CRON enabled with OS cron; OrderBox CAA returns Let's Encrypt record & RDAP delegationSigned: true; /wp-cron.php blocks unauth hits"
actual_retest_result: "PENDING_FIX_DEPLOYMENT"
functional_regression_check: "Scheduled WordPress posts & backups continue firing on OS cron cadence"
residual_risk: "Monitor DNSSEC DS rollover keys carefully"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0021"
finding_id: "V8-UNK-01..09"
attack_path_id: "SupplyChain"
remediation_id: "REM-21"
root_cause: "Connected GitHub account holds 0 SRGIT web repos (BLK-07); 7 custom 1.0.0 PHP plugins lack version control or SAST evidence"
change_owner: "Dev Owner"
change_ticket: "PENDING"
environment: "source_repo & ci"
before_evidence_ids: ["EVD-V19-008", "EVD-V19-013", "EVD-V19-015"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "Git repository & CI SAST/dependency pipeline cleanly scan custom PHP/JS plugins before staging deployment"
actual_retest_result: "BLOCKED_NO_SOURCE_REPO"
functional_regression_check: "Rollback test cleanly reverts a benign staging tag change"
residual_risk: "Enforce branch protection & signed releases"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```

```yaml
proof_record_id: "PROOF-FIX-0022"
finding_id: "ALL"
attack_path_id: "ALL"
remediation_id: "REM-22"
root_cause: "Governance sign-off and isolated R2/R3/R4 staging addendum remain pending after safe R1 completion"
change_owner: "Security Owner"
change_ticket: "PENDING"
environment: "governance & staging"
before_evidence_ids: ["FINAL-CONSISTENCY-CHECK.csv", "REPORT-QA-RESULTS.md"]
after_evidence_ids: []
original_test_condition_repeated: false
expected_secure_result: "All P0/P1 fixes verified via repeat tests; explicit R2/R3 staging approval executed or residual risks formally signed off"
actual_retest_result: "IN_PROGRESS"
functional_regression_check: "Independent QA gate passes post-retest reconciliation"
residual_risk: "Remaining BLK-02..09 tracks stay open until owner supplies prerequisites"
status: "NOT_VERIFIED"
reviewer_status: "PENDING"
```
