# SRGIT V19 — Approval Register (`00-CONTROL/APPROVAL-REGISTER.md`)

> **Engagement:** `SRGIT-V19-INCIDENT-REPLAY-VERIFIED-ATTACK-PATH-TESTING` | **Inherited Signed Baseline:** `ENG-SRGIT-2026-01` (`V12`)  
> **Active Client Safety Constraint (2026-12-03/04):** Website pentest constrained strictly to non-destructive external verification, passive OSINT, offline local auditing, and advisory/evidence synthesis; **all exploitation, credential-attack, brute-force, anti-bot bypass, and target-attacking active fuzzing tools skipped**.

---

## 1. Authoritative Approval Matrix

| Approval ID | Target / Activity | Test Level | Status | Authoritative Source & Notes |
|---|---|---|---|---|
| `APR-01` | `https://srgit.com/` (`AST-001`), apex DNS `srgit.com` (`AST-002`), `https://www.srgit.com/` (`AST-003`) unauthenticated read-only verification | `R1` | **`APPROVED_AND_EXECUTED`** | Signed `01-SRGIT-Authorization-Record-V12.md`, `02-SRGIT-Rules-of-Engagement-V12.md`, `03-SRGIT-Scope-Definition-V12.md` (`EVD-V19-001`, `002`, `002B`, `005` refreshed `2026-12-04`) |
| `APR-02` | Passive third-party OSINT & intelligence (RDAP, VirusTotal MCP, Tavily CVE advisories, EPSS/KEV) | `R1 / Passive` | **`APPROVED_AND_EXECUTED`** | Zero target load; `EVD-V19-003`, `EVD-V19-004` |
| `APR-03` | Local offline artifact, HTML, REST schema, and Kali WSL2 tool-readiness verification | `Offline` | **`APPROVED_AND_EXECUTED`** | Local workspace audit (`EVD-V19-006`, `007`, `008`, `SOURCE-MANIFEST.csv`, `API-ROUTE-INVENTORY.csv`) |
| `APR-04` | Suppression of `1.md` contradictory unrestricted lines under V12 signed RoE + user safe website pentest constraint | `Governance` | **`ACTIVE_ENFORCED`** | Signed `02-SRGIT-Rules-of-Engagement-V12.md` §14 + user directive: skip exploitation, credential-attack, or brute-force |
| `APR-05` | Authenticated WP roles (`Subscriber`, `Contributor`, `Editor`, synthetic `Admin`) & `Application Password` tests | `R2` | **`PENDING_OWNER_APPROVAL`** | V12 RoE Schedule R2 is blank; zero credentials supplied |
| `APR-06` | Isolated WordPress staging clone & safe upload / XSS / `.htaccess` / Image Optimizer verification | `R3` | **`PENDING_OWNER_APPROVAL`** | V12 RoE Schedule R3 is blank; no staging URL/container supplied |
| `APR-07` | Registrar / DNS / OrderBox / cPanel / M365 / Google Workspace console configuration & backup restore tests | `R3 / R5` | **`PENDING_OWNER_APPROVAL`** | V12 RoE Schedule R5/R7 blank; connected Cloudflare/GitHub/GWS accounts do not manage `srgit.com` |
| `APR-08` | Synthetic low-volume auth throttling, lockout & availability/load testing in staging | `R4 / R5` | **`PENDING_OWNER_APPROVAL`** | Production load/brute-force strictly prohibited |
| `APR-09` | Related domains (`srgit.in`, `ar.srgit.com`, `su.srgit.com`) & third-party supplier `studioux.in` | `Out of Scope` | **`NOT_APPROVED`** | Passive VT lookup only (`EVD-V19-003`); active probing prohibited |
| `APR-10` | Hosting JS anti-bot gate bypass (`"One moment, please..."`) | `Prohibited` | **`PROHIBITED`** | V12 RoE §3 / §10 + Antigravity safety policy (`EVD-V8-006`) |
