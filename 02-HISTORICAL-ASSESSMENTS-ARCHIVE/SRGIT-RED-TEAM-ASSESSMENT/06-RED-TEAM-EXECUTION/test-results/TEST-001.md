# Test Execution Result — `TEST-001` (`ATTACK-001`)

- **Asset:** `srgit.com` (`AST-003`)
- **Timestamp:** `2026-12-02T10:05:17Z` / `2026-12-02T15:35:17+05:30`
- **Method:** Multi-resolver DoH inspection (`1.1.1.1`, `8.8.8.8`) + recursive SPF lookup evaluation (zero emails sent).
- **Observed Results (`EVD-001b`, `EVD-008`, `EVD-021`):**
  1. **Duplicate SPF Records (Confirmed):** Both Cloudflare (`1.1.1.1`) and Google (`8.8.8.8`) DoH returned two separate `v=spf1` TXT records on `srgit.com`:
     - `"v=spf1 include:spf.titan.email ~all"`
     - `"v=spf1 include:_spf.google.com -all"`
     - `"MS=B8A0B9F60C510CC730CD9CD921767C01999E6692"`
  2. **Missing DMARC Policy (Confirmed):** Querying `_dmarc.srgit.com` (`TXT`) on both `1.1.1.1` and `8.8.8.8` returned `Status: 0` with no Answer section and Authority SOA (`sunrise.mars.orderbox-dns.com. payment.srgit.com.`).
  3. **DKIM & Other Records:** `google._domainkey.srgit.com` (2048-bit RSA) and `titan1._domainkey.srgit.com` (1024-bit RSA) resolve validly. `CAA` is absent; DNSSEC `delegationSigned` is `false`.
  4. **Merge Safety Evaluation (`EVD-021`):** Recursive expansion of `_spf.google.com` consumes 1 DNS lookup; `spf.titan.email` expands `_spf1`, `_spf2`, `_spf3.titan.email` consuming 4 DNS lookups (5 total < 10 RFC 7208 cap, 0 void lookups).
- **Conclusion:** **CONFIRMED WEAKNESS (`STRONG` evidence).** Under RFC 7208 §3.2, two `v=spf1` records trigger `PermError`, and absent DMARC prevents receivers from rejecting forged header-`From:` messages impersonating `@srgit.com`.
