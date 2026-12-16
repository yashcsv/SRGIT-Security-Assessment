# SRGIT Website Security Assessment — Client Delivery Package

> **Confidentiality Notice:** Private client security assessment package prepared strictly for **SRGIT** under signed Authorization & Rules of Engagement (`ENG-SRGIT-2026-01`, `R1` Unauthenticated External Read-Only / Non-Mutating Validation). **Zero live production website files, DNS records, database tables, or hosting configurations were modified during this assessment.**

---

## Executive Navigation — Where to Start

| Deliverable | Audience | Direct Link |
|---|---|---|
| **Master Deep-Dive Report (Roman-Script Hinglish)** | Leadership, Engineering & Security (`13` visuals, `8` Mermaid diagrams, 8-point finding depth) | [SRGIT-MASTER-HINGLISH-SECURITY-REPORT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/SRGIT-MASTER-HINGLISH-SECURITY-REPORT.md) |
| **Executive Penetration Test Report (English)** | Management & Risk Owners | [EXECUTIVE-PENETRATION-TEST-REPORT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/EXECUTIVE-PENETRATION-TEST-REPORT.md) |
| **Technical Penetration Test Report (English)** | Engineering & SecOps | [TECHNICAL-PENETRATION-TEST-REPORT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/TECHNICAL-PENETRATION-TEST-REPORT.md) |
| **Hardening & Remediation Implementation Pack** | SysAdmins / WordPress Developers (`DNS`, `.htaccess`, WP snippets) | [HARDENING-IMPLEMENTATION-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/HARDENING-IMPLEMENTATION-PACK.md) |
| **Remediation & Retest Criteria (`PROOF-FIX-0001..0022`)** | Engineering & QA Verification | [REMEDIATION-FIX-PROOF-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/13-REMEDIATION-RETEST/RETEST-PROOF/REMEDIATION-FIX-PROOF-PACK.md) |
| **Attack-Path Validation Register (`AP-01`–`AP-12`)** | Security Analysts (`36` atomic transition cards) | [AP-01-AP-12-REGISTER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/10-ATTACK-PATH-VALIDATION/AP-01-AP-12-REGISTER.csv) |
| **Authoritative `25`-CVE Advisory Matrix** | Vulnerability Management (`CNA` + `EPSS` reconciled) | [ADVISORY-APPLICABILITY-MATRIX.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/04-VULNERABILITY-INTELLIGENCE/ADVISORY-APPLICABILITY-MATRIX.csv) |
| **Automated QA & Consistency Verdict (`9/9 PASS`)** | Independent Audit & Review | [REPORT-QA-RESULTS.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/15-QA/REPORT-QA-RESULTS.md) |

---

## Verified Scope & Key Assessment Metrics

- **Authorized Production Scope (`R1`):** `https://srgit.com/` (`AST-001`), authoritative `srgit.com` DNS (`AST-002`), and `https://www.srgit.com/` (`AST-003`).
- **Evidence & Traceability Baseline:** **`75`** SHA-256 verified evidence artifacts (`EVD-001`–`026`, `EVD-V8-001`–`006`, `EVD-V12-001`–`002`, `EVD-V19-001`–`017`) tracked in [EVIDENCE-LEDGER.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv), reconciled across **`175`** historical source inputs in [SOURCE-MANIFEST.csv](01-FINAL-ASSESSMENT-AND-PROOF-PACK/00-CONTROL/SOURCE-MANIFEST.csv).
- **Attack Surface Verified:** **`421`** WordPress REST API routes across `22` namespaces (`73` directly probed unauthenticated; `348` queued pending `R2` authenticated synthetic roles), **`25`** reconciled plugin CVEs (`0` placeholders), **`12`** canonical attack paths (`36` transition cards, **`0 / 12`** over-claimed as `P4` end-to-end), and **`13`** visual artifacts (`5` data charts + `8` live read-only Chromium proof captures).

> [!CAUTION]
> **Immediate Non-Code Priority:** Authoritative Verisign RDAP evidence ([EVD-V19-001](01-FINAL-ASSESSMENT-AND-PROOF-PACK/evidence/EVD-V19-001-rdap-live.json)) shows `srgit.com` expires on **`2026-12-19T13:31:56Z`**. Verify registrar renewal, billing method, and registrar MFA immediately alongside DNS `SPF`/`DMARC` remediation (`REM-01`, `REM-08`).

---

## Repository Directory Structure

```text
.
├── README.md                                  # This handover index
├── SECURITY.md                                # Confidentiality, scope boundaries & handling policy
├── .gitignore                                 # Ignores caches, logs, local temp files, & secrets
│
├── 01-FINAL-ASSESSMENT-AND-PROOF-PACK/        # Active V19 deliverables, proofs, visuals & QA (151 files)
│   ├── 00-CONTROL/                            # Governance, RoE copies, task ledger, tool & skill specs
│   ├── 01-SCOPE-ASSETS/                       # Asset inventory, trust boundaries & data-flow model
│   ├── 02-EVIDENCE-RECONCILIATION/            # Master SHA-256 ledger, ID crosswalk & discrepancy log
│   ├── 03-R1-EXTERNAL/                        # Live DNS, TLS, redirect & public perimeter checks
│   ├── 04-VULNERABILITY-INTELLIGENCE/         # Reconciled 25-CVE applicability matrix & Tavily/CNA proof
│   ├── 05-WORDPRESS/                          # Core 7.1.5, plugin inventory & obscured version blind-spots
│   ├── 06-API-AUTHORIZATION/                  # 421-route REST schema audit & unauthenticated boundary checks
│   ├── 07-IDENTITY/                           # Auth perimeter, Application Passwords & service identity map
│   ├── 08-BUSINESS-LOGIC/                     # Contact Form 7 & public workflow validation
│   ├── 09-INFRA-SUPPLY-CHAIN/                 # Third-party script/CSS integrity, CDN & sibling domain checks
│   ├── 10-ATTACK-PATH-VALIDATION/             # Canonical AP-01..12 register + 36 YAML transition cards
│   ├── 11-DETECTION-IR/                       # Historical incident reconstruction (BH-01..04) & telemetry gaps
│   ├── 12-AVAILABILITY-RESILIENCE/            # Isolated availability baseline & WP-Cron observations
│   ├── 13-REMEDIATION-RETEST/                 # Copy-paste hardening snippets, tracker & retest baselines
│   ├── 14-REPORTS/                            # Hinglish Master Report, English reports & visuals/ (13 PNGs)
│   ├── 15-QA/                                 # Automated cross-file consistency & hash QA verdict
│   └── evidence/                              # 18 V19 JSON live captures (EVD-V19-001..017)
│
└── 02-HISTORICAL-ASSESSMENTS-ARCHIVE/         # Preserved multi-generation evidence chain (170 files)
    ├── SRGIT-V12-ADVERSARIAL-ASSESSMENT/      # V12 baseline & CNA CVE feed dump (EVD-V12-001..002)
    ├── SRGIT-V11-ADVERSARIAL-ASSESSMENT/      # V11 historical breach reconstruction & WP review
    ├── SRGIT-V8-ADVERSARIAL-ASSESSMENT/       # V8 Chrome 158 live DOM/CORS capture (EVD-V8-001..006)
    └── SRGIT-RED-TEAM-ASSESSMENT/             # V1/V2 recon, 54-URL crawl & REST dump (EVD-001..026)
```

---

## Proof Packs & Supporting Evidence Index

- **Historical Incident Reconstruction Pack:** [HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md)
- **Attack & Exposure Proof Pack:** [ATTACK-EXPOSURE-PROOF-PACK.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/ATTACK-EXPOSURE-PROOF-PACK.md)
- **Authentication & Availability Resilience Report:** [AUTHENTICATION-AND-AVAILABILITY-RESILIENCE-REPORT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/AUTHENTICATION-AND-AVAILABILITY-RESILIENCE-REPORT.md)
- **Evidence & Chain of Custody Register:** [EVIDENCE-AND-CHAIN-OF-CUSTODY-REGISTER.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/EVIDENCE-AND-CHAIN-OF-CUSTODY-REGISTER.md)
- **Tool Utilization & Coverage Report:** [TOOL-UTILIZATION-AND-COVERAGE.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/TOOL-UTILIZATION-AND-COVERAGE.md)

---

## Known Limitations & Remaining Scope Items (`BLK-01` – `BLK-10`)

As documented in [BLOCKER-REGISTER.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/00-CONTROL/BLOCKER-REGISTER.md) and [EXECUTION-AND-BLOCKER-REPORT.md](01-FINAL-ASSESSMENT-AND-PROOF-PACK/14-REPORTS/EXECUTION-AND-BLOCKER-REPORT.md):
- **Exploitation, Brute-Force & Edge Anti-Bot Bypass:** Strictly skipped on production per signed RoE and safe-testing boundaries (`BLK-01`, `BLK-10`).
- **Role-Based API / Plugin Validation (`R2` / `R3`):** `348 / 421` REST routes, MFA/lockout resilience, `The Plus Addons` (`V8-UNK-09`) / `CookieYes` (`V8-UNK-07`) exact plugin versions, and custom `1.0.0` PHP plugin source audits await an isolated staging clone, synthetic WordPress accounts (`Subscriber`–`Admin`), and plugin source access (`BLK-02`, `BLK-03`, `BLK-07`).
- **Historical Forensics (`BH-01`–`BH-04`) & Detection (`DET-01`–`05`):** Root cause of the prior security incident remains unconfirmed until server/WAF/cPanel/Google Workspace logs are supplied (`BLK-04`).
- **Related Domains (`srgit.in`, `ar.srgit.com`, `cpanel.srgit.com`):** Out of current authorized scope (`BLK-09`).

---

## Independent Verification Instructions

You can independently verify the cryptographic integrity of all `75` evidence artifacts against `01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv` using Python from the repository root:

```python
import csv, hashlib, pathlib

root = pathlib.Path(".")
with open("01-FINAL-ASSESSMENT-AND-PROOF-PACK/02-EVIDENCE-RECONCILIATION/EVIDENCE-LEDGER.csv", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        fp = row["file_path"]
        p = root / fp if (root / fp).exists() else root / "01-FINAL-ASSESSMENT-AND-PROOF-PACK" / fp
        digest = hashlib.sha256(p.read_bytes()).hexdigest()
        assert digest == row["sha256"], f"Mismatch: {row['evidence_id']}"
print("All 75 evidence SHA-256 checksums verified.")
```
