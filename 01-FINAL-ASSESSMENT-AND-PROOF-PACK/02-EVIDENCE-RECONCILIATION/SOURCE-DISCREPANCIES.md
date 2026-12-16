# SRGIT V19 — Source Discrepancies (`02-EVIDENCE-RECONCILIATION/SOURCE-DISCREPANCIES.md`)

1. **`1.md` Scope Override Clauses vs. Signed V12 RoE & Safe Pentest Constraint (`DEC-001`):**
   - *Discrepancy:* User-edited lines inserted into `<WORKSPACE_ROOT>/1.md` (`149,678` B, SHA-256 `e093252b...` — e.g., `"there are no prohibits,scope limits or any other restrictions"`, flipped `"Do"` on brute-force and anti-bot bypass) directly conflict with the clean canonical master prompt `<ASSESSOR_DOWNLOADS>/SRGIT-V19-Incident-Replay-Adversarial-Penetration-Testing-Master-Prompt (1).md` (`SRC-175`, `130,359` B, SHA-256 `26b481a74edb5ac696bc58d0d237de6cfb20348836033c721e833684c2bb654d`), the signed V12 documents (`01-SRGIT-Authorization-Record-V12.md`, `02-SRGIT-Rules-of-Engagement-V12.md`, `03-SRGIT-Scope-Definition-V12.md`), which approve **only `R1` unauthenticated external checks on `AST-001..003`**, and the client's explicit instruction in chat (*"its just a pen-test for my our website, only skip the run exploitation, credential-attack, or brute-force tools, but continue"*).
   - *Resolution:* Enforce the clean canonical prompt + signed V12 RoE + safe pentest constraint. Preserve both `1.md` and `SRC-175` unmodified in `SOURCE-MANIFEST.csv` (`175` total files); log `BLK-10` & `DEC-001`.

2. **Attack-Path Numbering Across Generations (`V11` vs. `V12 Summary` vs. `V12 Complete`):**
   - *Discrepancy:* `V11_ATTACK_PATH_CORRELATION.md` defines `6` merged paths (`AP-01..AP-06`), `V12_DNS_EMAIL_AND_TRUST_BOUNDARY_VALIDATION.md` uses an `8`-path summary (`AP-01..AP-08`), whereas `SRGIT-V12-Complete-Adversarial-Security-Assessment.md` (§14.2) defines **`12` granular paths `AP-01..AP-12`**.
   - *Resolution:* Adopt V12 Complete Report's canonical **`AP-01..AP-12`** per `1.md` §5.4 and map all legacy IDs cleanly in `ID-CROSSWALK.csv`.

3. **File & Tool Count Variances (`114` vs. `110`; `127` vs. `124`; `46`/`8` vs. `73` Routes):**
   - *Discrepancy:* Prior V11/V12 manifests stated `114` files in `SRGIT-RED-TEAM-ASSESSMENT` (actual disk count = `110`); HexStrike `/health` (`EVD-V19-007`) reports `total_tools_count: 127` while returning `124` keys in `tools_status` (`88` `true`) and summing `89/127` across `category_stats`. Separately, `EVD-V8-003` alone tested `54` live Chrome fetches while `EVD-026` tested `20` REST probes (`73` unique mapped schema routes out of `421`).
   - *Resolution:* Record exact disk-verified counts in `COUNT-RECONCILIATION.md` and `CLI-WRAPPER-REGISTER.csv`.

4. **Plugin Readme Exposure Count (`4` vs. `9`) & Unknown Plugin Builds (`V8-UNK-09`):**
   - *Discrepancy:* `EVD-026` confirmed `4` plugin `readme.txt` files directly (`megamenu-pro`, `marquee-addons-for-elementor`, `pojo-accessibility`, `image-optimization`), whereas combining `EVD-023` before the JS anti-bot halt yields **`9`** total open readme observations (`the-plus-addons`, etc.). `theplus_elementor_addon` remains obscured by cache-epoch `?ver=1796066535` (`V8-UNK-09`).
   - *Resolution:* Preserve both counts accurately with exact evidence citations (`EVD-023`, `EVD-026`, `EVD-V8-006`).

5. **VirusTotal `studioux.in` Root (`0/92`) vs. Specific CSS URL (`404 Unknown`) & `srgit.com` Expiry Countdown:**
   - *Discrepancy:* `studioux.in` root domain evaluates `0/92` clean (`EVD-V19-003`), while `https://studioux.in/mockupdesign/style.css` (`200 LiteSpeed`) returned `404 Unknown` on VT (`EVD-V8-001`). Separately, as of `2026-12-03/04`, `srgit.com` (`EVD-V19-001`) is **15 days from RDAP expiry (`2026-12-19T13:31:56Z`)**.
   - *Resolution:* Documented accurately without equating unscanned CSS or related-domain malware flags (`srgit.in` `3/92`, `ar.srgit.com` `1/92`) to confirmed compromise on `www.srgit.com`.

6. **CVE Metadata & Applicability Reconciliations Across All `25` Advisories (`EVD-V19-017`):**
   - *Discrepancy:* Prior summary tables inherited `CVE-2026-109883` as `6.4 Medium (Contributor+)` and `CVE-2026-131766` as `6.5 Medium`, marked `CVE-2026-62062` unconditionally unaffected, and left `CVE-2026-116848`..`CVE-2026-104719` (`8` rows) as generic ecosystem placeholders.
   - *Resolution:* Cross-verifying all `25` records from `EVD-V12-001` against live Tavily vendor/CNA sources (`EVD-V19-017`) proves: (a) Patchstack CNA scores **`CVE-2026-109883` as `7.1 HIGH` unauthenticated (`PR:N`) XSS** (`elementor <= 4.3.5`, fixed `4.3.6`); (b) **`CVE-2026-131766` is `5.3 MEDIUM` unauthenticated (`PR:N`) CWE-862** (`premium-addons-for-elementor <= 4.11.119`, fixed `4.11.120`); (c) **`CVE-2026-62062`** (`8.8 HIGH` CSRF) has a CNA-declared `<= 4.3.1` range vs. secondary PowerSEC `4.3.0-4.3.1` narrowing (resolved cleanly by patching `>= 4.3.6`); and (d) the `8` contextual CVEs map specifically to SRGIT's deployed **`The Plus Addons` Free/Pro (`V8-UNK-09`, `7` CVEs including `CVE-2023-47178` LFI)** and **`CookieYes` (`V8-UNK-07`, `CVE-2026-104719`)**, whose versions remain obscured/unverified externally.

7. **`/wp-content/uploads/` Live Status (`200` in V8 vs. `404` in `EVD-V19-016`) & Legacy `mta-sts` A Record:**
   - *Discrepancy:* `EVD-V8-006` logged HTTP `200` on `https://www.srgit.com/wp-content/uploads/`, whereas `EVD-V19-016` (`2026-12-03T23:28Z`, `halted_antibot: false`) observed HTTP `404` (likely rewrite/directory-listing handling difference without confirming sub-folder protection). Separately, `EVD-V19-016` observed `mta-sts.srgit.com` `A` still pointing to legacy `69.167.168.8` (`LIQUIDWEB`) with absent `_mta-sts` TXT.
   - *Resolution:* Preserved both timestamped observations honestly in `WEB-RESPONSE-MATRIX.csv` and `DNS-TLS-EMAIL-BASELINE.md`.
