# Proof Package 1 — Historical Incident Reconstruction Pack (`14-REPORTS/HISTORICAL-INCIDENT-RECONSTRUCTION-PACK.md`)

> **Mandate (`1.md` §0.7, §5.5, §5.6, §6.10):** One of four mandatory final proof packages. Reconstruct the prior compromise/outage timeline and competing hypotheses from empirical evidence **without fabricating a root cause where historical server logs are absent**.  
> **Companion Registers:** [INCIDENT-RECONSTRUCTION.md](../11-DETECTION-IR/INCIDENT-RECONSTRUCTION.md), [HISTORICAL-ATTACK-HYPOTHESES.csv](../11-DETECTION-IR/HISTORICAL-ATTACK-HYPOTHESES.csv) (`BH-01..04` + `HYP-01..14`), [ATTACK-CLASS-EVIDENCE-MATRIX.csv](../11-DETECTION-IR/ATTACK-CLASS-EVIDENCE-MATRIX.csv), and [TIMELINE-EVIDENCE-CROSSWALK.csv](../11-DETECTION-IR/TIMELINE-EVIDENCE-CROSSWALK.csv).

---

## 1. Forensic Verdict (`2026-12-04`)
- **Historical Initial Access & Outage Mechanism:** **`UNVERIFIED` (Zero Incident-Window Server/WAF/WP/Hosting Logs Supplied — `BLK-04`)**.
- **Public Timeline Evidence Observed (`EVD-002`, `003`, `026`, `027b/c`, `V8-001/006`, `V19-001/003/011/012`):**
  1. Wayback CDX captures (`2008–2020`, `200` rows) & RDAP (`2007-12-19`) confirm long-running domain history, with expiring renewal at **`2026-12-19T13:31:56Z` (`15` days left)** (`EVD-V19-001`, `011`).
  2. `ar.srgit.com` (`1` malicious VT `2026-05-07`), historical IPs `45.81.23.22/33` (`1` mal / `1` susp `2026-05` & `2026-11-26`), and sibling `srgit.in` (`3` mal / `2` susp `2026-11-26`, still linked in `/robots.txt`, `/contact-us/`, & `admin` profile JSON `EVD-V19-012`) carry external threat flags.
  3. Meanwhile, production `www.srgit.com` runs restored/patched **WordPress `7.1.5`** (`2026-11-18`) and evaluates **`0/92` clean** on VirusTotal (`EVD-V19-003`), **yet critical plugins remain pinned at older builds** (`Elementor Pro 4.2.1` vulnerable to `CVE-2026-32475`, `Elementor 4.2.3`, `Max Mega Menu 3.10.6` + `Pro 2.4.2`, `Yoast 26.8`, `Image Optimizer 1.7.7`).
  4. **Dynamic Asset Drift Observed During Assessment (`EVD-V19-012`):** *The Plus Addons* assets on `/services/` switched cache epoch timestamp (`?ver=1796066535` on `12-03` -> `?ver=1796301866` on `12-04`) while exact version remained obscured behind the hosting JS anti-bot challenge.

## 2. All Four Mandatory Proof Packages Crosswalk (`§0.7`)
1. **Historical Incident Reconstruction Pack:** This document + `11-DETECTION-IR/` (`BH-01..04` + all `14` `HYP-01..14` hypotheses separated into `supporting`, `contradicting`, and `unknown`).
2. **Current Security & Attack-Path Proof Pack:** [ATTACK-EXPOSURE-PROOF-PACK.md](ATTACK-EXPOSURE-PROOF-PACK.md) + `10-ATTACK-PATH-VALIDATION/` (`AP-01..12`, `36` transition cards).
3. **Authentication & Availability Resilience Pack:** [AUTHENTICATION-AND-AVAILABILITY-RESILIENCE-REPORT.md](AUTHENTICATION-AND-AVAILABILITY-RESILIENCE-REPORT.md) + `12-AVAILABILITY-RESILIENCE/`.
4. **Remediation & Retest Pack:** [REMEDIATION-AND-RETEST-REPORT.md](REMEDIATION-AND-RETEST-REPORT.md) + `13-REMEDIATION-RETEST/` (`HARDENING-IMPLEMENTATION-PACK.md` & `RETEST-PLAN.md`).
