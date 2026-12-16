# SRGIT V19 — Test Envelope & Abort Thresholds (`12-AVAILABILITY-RESILIENCE/TEST-ENVELOPE-AND-ABORT-THRESHOLDS.md`)

| Parameter | Production Allowed Envelope | Staging Future Envelope (Draft Pending Owner Sign-Off) | Immediate Hard Abort Trigger |
|---|---|---|---|
| **HTTP Request Rate** | `<= 1` req / sec manual read-only verification (`R1`) | Tiered ramp `5 -> 15 -> 30` virtual users (read-only) | Any HTTP `502`/`503`/`504` spike > `2%`, p95 latency > `3000 ms`, DB connection saturation, or anti-bot cascade |
| **Auth Attempts (`wp-login.php`)** | **`0` brute-force/repeat attempts** (skipped per user & RoE) | `<= 10` total attempts in `60s` on **single synthetic account** | Any lockout spillover to other accounts or unexpected email notification |
| **Data Separation** | Public read only; zero PII writes | Synthetic data only (`example.invalid`) | Any external SMTP relay or production webhook trigger |
