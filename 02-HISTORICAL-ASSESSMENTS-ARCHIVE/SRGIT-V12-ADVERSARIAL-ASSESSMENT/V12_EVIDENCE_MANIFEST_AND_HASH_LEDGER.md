# SRGIT V12 — Evidence Manifest, Timestamp Normalization & Cryptographic Hash Ledger

> **Document ID:** `SRGIT-V12-EVIDENCE-LEDGER` | **Baseline Reference:** `SRGIT V12 §17.3–§17.5, §20.2, §21.1, Phase 1`  
> **Assessment Snapshot:** `2026-12-03` (`Asia/Kolkata`, `+05:30`) | **Primary Scope:** `SCP-01` (`https://srgit.com/`), `SCP-02` (`https://www.srgit.com/`), `SCP-03` (apex DNS `srgit.com`)  
> **Integrity Status:** `VERIFIED FROM DISK` — Every file size, SHA-256 digest, checksum audit (`EVD-025` `42/42`, `EVD-029` `47/47`, `0` mismatches), XML sitemap count (`54`), REST endpoint count (`421`), and timestamp was computed and inspected directly from the workspace files during this V12 execution.

---

## 1. Workspace Directory & File Count Reconciliation (`V12 §17.4`, `Phase 1`)

Earlier consolidated summaries cited approximate or superseded file/check counts without distinguishing working artifacts across report generations. The exact on-disk file inventory across all four preserved assessment directories is reconciled below:

| Workspace Directory | Purpose | Total On-Disk Files | File Type Breakdown | Preserved / Untouched |
|---|---|---|---|---|
| [SRGIT-RED-TEAM-ASSESSMENT](../SRGIT-RED-TEAM-ASSESSMENT/) | V1 & V2 baseline intelligence, threat model, Mode A/B evidence (`EVD-001`–`EVD-029`), independent V2 review | `114` (`0` archived in `99-ARCHIVE`) | `53 .md`, `25 .json`, `12 .csv`, `12 .txt`, `6 .html`, `6 .xml` | Yes (`EVD-025` `42/42` & `EVD-029` `47/47` SHA-256 `0` mismatches) |
| [SRGIT-V8-ADVERSARIAL-ASSESSMENT](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/) | V8 live browser/DNS/TLS/curl/MCP corroboration & `EVD-V8-001`–`006` | `38` | `32 .md`, `6 .json` | Yes |
| [SRGIT-V11-ADVERSARIAL-ASSESSMENT](../SRGIT-V11-ADVERSARIAL-ASSESSMENT/) | V11 narrative consolidation (`15` modular reports + `1` master) | `16` | `16 .md` | Yes |
| [SRGIT-V12-ADVERSARIAL-ASSESSMENT](./) | V12 live CVE/EPSS/KEV (`EVD-V12-001`), authoritative DNS/DKIM/DNSSEC (`EVD-V12-002`), & V12 reconciled reports | `6` (`2` evidence `.json` + `4` `.md` deliverables) | `4 .md`, `2 .json` | Active V12 authoritative workspace |

### Critical Count & Metadata Corrections Applied in V12

1. **Sitemap URL Reconciliation (`EVD-014` -> `54` URLs, NOT overlapping counts):**
   - [EVD-014-page-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-014-page-sitemap.xml): `28` `<loc>` entries (`EVD-022` sampled `30` URLs = `28` pages + first `2` blog posts).
   - [EVD-014-post-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-014-post-sitemap.xml): `17` `<loc>` entries (`2` checked in `EVD-022` + remaining `15` checked in `EVD-024` = `17` posts).
   - [EVD-014-category-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-014-category-sitemap.xml): `8` `<loc>` entries (`EVD-026` `archive_audit`).
   - [EVD-014-author-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-014-author-sitemap.xml): `1` `<loc>` entry (`/author/admin/`, checked in `EVD-026`).
   - **Exact Total:** `28 + 17 + 8 + 1 = 54` sitemap URLs (`EVD-022` `30` + `EVD-024` `15` + `EVD-026` `9` = `54`).
2. **REST API Inventory (`EVD-016-wpjson.json`):** Exact file size on disk is **`356,946` bytes** (`SHA-256: 963b9af3c77194255cfadeadc0cc2ed7b76c65b4004dfdbcc0546841312dd1e8`), correcting V8 `EVIDENCE_REGISTER.md`'s `356,949`-byte typo (`-3` bytes). Contains **`421` routes** across **`21` namespaces**.
3. **V8 Evidence Timestamp Normalization (`V12 §17.3`):**
   - `EVD-V8-003` (`chrome-devtools-live.json`): V11 mistakenly wrote `14:08–14:13Z`. Actual recorded window is `2026-12-03T14:08:52+05:30 to 14:13:40+05:30` = **`2026-12-03T08:38:52Z–08:43:40Z` (UTC)**.
   - `EVD-V8-002` (`tavily-and-schema-audit.json`): JSON field `generated_utc` stored `+05:30` string `2026-12-03T00:22:30+05:30` = **`2026-12-02T18:52:30Z` (UTC)**.
   - `EVD-V8-004` (`15:00:59` naive IST) = **`2026-12-03T09:30:59Z`**; `EVD-V8-005` (`15:01:47` naive IST) = **`2026-12-03T09:31:47Z`**.
4. **Chronological Sequence Integrity:** All HTTP/DNS live reads took place across two bounded windows (`2026-12-02` V1/V2 + `2026-12-02T18:43Z–2026-12-03T09:42Z` V8), followed by `2026-12-03T15:27Z` V12 public CVE/EPSS/KEV & authoritative DNS reconciliation (`EVD-V12-001`, `EVD-V12-002`) — zero anti-bot bypass or active WP HTTP flood after the `EVD-V8-006` JS gate stop condition.

---

## 2. Complete V12 Newly Captured Evidence Ledger (`SRGIT-V12-ADVERSARIAL-ASSESSMENT/evidence/`)

| Evidence ID | Filename | Size (Bytes) | SHA-256 Digest | Capture Time (UTC) | Capture Time (IST) | Provenance & Scope |
|---|---|---:|---|---|---|---|
| `EVD-V12-001` | [EVD-V12-001-cve-epss-kev.json](evidence/EVD-V12-001-cve-epss-kev.json) | `45,808` | `cd124861f33417b172ba70b045a10e23842b2be9a1a50c34abf955387d0ab2fd` | `2026-12-03T15:27:36Z` | `2026-12-03T20:57:36+05:30` | Live `api.first.org/data/v1/epss` + CISA KEV (`2026.11.30`) + `CVEProject/cvelistV5` for all `25` cited CVEs |
| `EVD-V12-002` | [EVD-V12-002-dns-reconciliation.json](evidence/EVD-V12-002-dns-reconciliation.json) | `16,118` | `869e15079e83b188da734041e6b8e1b150b84c55e5a2194b8f34cedd18a8000f` | `2026-12-03T15:27:48Z` | `2026-12-03T20:57:48+05:30` | Authoritative `sunrise.earth.orderbox-dns.com`, `8.8.8.8`, & `.com` GTLD `192.5.6.30` DNS reconciliation (`www`, SPF, `9` DKIM selectors, DMARC, BIMI, `DNSKEY`/`DS`) |

---

## 3. V8 Preserved Evidence Ledger (`SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/`)

| Evidence ID | Filename | Size (Bytes) | SHA-256 Digest | Normalized UTC | Normalized IST | Timestamp Reconciliation Note |
|---|---|---:|---|---|---|---|
| `EVD-V8-001` | [EVD-V8-001-virustotal-passive.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-001-virustotal-passive.json) | `2,430` | `fa1e24a471eed306a65e2095d4dcba5eabea1c974dbd2a20ee9a229b3467e287` | `2026-12-02T18:43:34Z–59Z` | `2026-12-03T00:13:34–59+05:30` | Preserved MCP range |
| `EVD-V8-002` | [EVD-V8-002-tavily-and-schema-audit.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-002-tavily-and-schema-audit.json) | `9,544` | `b618d20d0efd57dc638d9393c2852a6feae7465ae6d8e31adfd8061dc45f97df` | `2026-12-02T18:52:30Z` | `2026-12-03T00:22:30+05:30` | Corrected: JSON key generated_utc held +05:30 offset |
| `EVD-V8-003` | [EVD-V8-003-chrome-devtools-live.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-003-chrome-devtools-live.json) | `5,578` | `1cbb3d8468119f369f0a9148ef79a83f0596f3d1a022277c2bfdf944d7020b9a` | `2026-12-03T08:38:52Z–08:43:40Z` | `2026-12-03T14:08:52–14:13:40+05:30` | Corrected V11 14:08Z typo to true UTC |
| `EVD-V8-004` | [EVD-V8-004-live-dns.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-004-live-dns.json) | `16,746` | `6308e9b2c7b509afaf58947d0763b2bd55e8a155809f163469860647b5087e99` | `2026-12-03T09:30:59Z` | `2026-12-03T15:00:59+05:30` | Normalized naive IST timestamp |
| `EVD-V8-005` | [EVD-V8-005-live-curl-and-caa.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-005-live-curl-and-caa.json) | `4,249` | `aac028330340efff649eaa7b563c3878b954809d5e60f15e61357cd9a3062470` | `2026-12-03T09:31:47Z` | `2026-12-03T15:01:47+05:30` | Normalized naive IST timestamp |
| `EVD-V8-006` | [EVD-V8-006-tls-hygiene-plugins.json](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVD-V8-006-tls-hygiene-plugins.json) | `29,282` | `84a561973126487c8162fc251053cbeff9c526c40d2720e22063b6858406de98` | `2026-12-03T09:39:57Z–09:42:43Z` | `2026-12-03T15:09:57–15:12:43+05:30` | Verified start/finish UTC |
| `EVIDENCE_REGISTER` | [EVIDENCE_REGISTER.md](../SRGIT-V8-ADVERSARIAL-ASSESSMENT/14-EVIDENCE/EVIDENCE_REGISTER.md) | `5,941` | `ec9cbe14dd00bf6d4780a6df3bc83ffd073eec6bb7d742f9cbcc3f5bef5a09ce` | `2026-12-03T09:46:27Z` | `2026-12-03T15:16:27+05:30` | Filesystem mtime |

---

## 4. V1 / V2 Preserved Evidence Ledger (`SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/`)

All `51` preserved files (`EVD-001`–`EVD-029` + `evidence-index.md`) remain byte-identical on disk (`EVD-025` `42/42` matched, `EVD-029` `47/47` matched, `0` mismatches verified `2026-12-03`).

| Filename | Size (Bytes) | SHA-256 Digest | Timestamp (UTC) | Timestamp (IST) | Source |
|---|---:|---|---|---|---|
| [EVD-001-dns-records.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-001-dns-records.json) | `3,409` | `31f968d1b6aec0476f82bc436b82a8ad9a2824a5d49c28fc0dde4250d68e0465` | `2026-12-02T09:22:19Z` | `2026-12-02T14:52:19+05:30` | Internal `captured_utc` |
| [EVD-001b-dns-resolve.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-001b-dns-resolve.json) | `39,062` | `91a314fd8b7ddf6db4541aabc27bccb484def18a4114f8c72fbb45150b8202c0` | `2026-12-02T09:24:21Z` | `2026-12-02T14:54:21+05:30` | Internal `captured_utc` |
| [EVD-002-rdap-srgit.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-002-rdap-srgit.json) | `2,762` | `37ae2257c73e5df3bc0869a8f4401590e1206958e3d3a794dac3357684bfe481` | `2026-12-02T09:22:23Z` | `2026-12-02T14:52:23+05:30` | Filesystem mtime |
| [EVD-003-crtsh-srgit.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-003-crtsh-srgit.json) | `50,040` | `622f5bfa327caae428ff03753a8ddf3f08475f1fc2bc44d47a97f6d6a3ea4604` | `2026-12-02T09:22:40Z` | `2026-12-02T14:52:40+05:30` | Filesystem mtime |
| [EVD-004-tls-posture.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-004-tls-posture.json) | `4,495` | `f13a5bccb9dc8a3dacf4f9723768a5ed7569e4066e55dde163c068819ca4c44e` | `2026-12-02T09:23:37Z` | `2026-12-02T14:53:37+05:30` | Internal `captured_utc` |
| [EVD-005-http-headers-initial.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-005-http-headers-initial.txt) | `1,271` | `124bf6a2e9df1b53d37c394ef46f5e94e6175006daf8379e536aacd57ca222db` | `2026-12-02T09:24:31Z` | `2026-12-02T14:54:31+05:30` | Filesystem mtime |
| [EVD-006-ip-rdap.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-006-ip-rdap.json) | `7,315` | `2bcf82d04f566bd8f0332f424868c07e61790f1eadf26af4b614b0842aa850f5` | `2026-12-02T09:25:12Z` | `2026-12-02T14:55:12+05:30` | Filesystem mtime |
| [EVD-007-subdomain-dns.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-007-subdomain-dns.json) | `3,711` | `73d37004b5573eeb569fd0c2fb782891b08ba5bc34e200acc7d6a6a4280d228b` | `2026-12-02T09:25:13Z` | `2026-12-02T14:55:13+05:30` | Filesystem mtime |
| [EVD-008-doh-extended.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-008-doh-extended.json) | `33,668` | `e9df97b216842e2438fcf36d47e2834104e0c7c162de39548b02648e1a9c475d` | `2026-12-02T09:26:00Z` | `2026-12-02T14:56:00+05:30` | Filesystem mtime |
| [EVD-009-ip-45-rdap.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-009-ip-45-rdap.json) | `9,769` | `f3da73cc0522c74ac5fc24c2c9376251295e21c24efedded652fac2c8a4e8dbf` | `2026-12-02T09:26:04Z` | `2026-12-02T14:56:04+05:30` | Filesystem mtime |
| [EVD-010-home-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-010-home-headers.txt) | `414` | `8204c332e8cd182471fc9395973669c3581f47c5825c963f6f49930fa35eb341` | `2026-12-02T09:26:06Z` | `2026-12-02T14:56:06+05:30` | Filesystem mtime |
| [EVD-010-home.html](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-010-home.html) | `253,043` | `9d5b1f4c6a8ed6780be1f698b2186c2f9706de291807ac09948928e25b715885` | `2026-12-02T09:26:07Z` | `2026-12-02T14:56:07+05:30` | Filesystem mtime |
| [EVD-011-robots-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-011-robots-headers.txt) | `247` | `40991d8a3cd03ba3a5fa38243c5ccf2ce6ed68c150426a1b8a0e6f4398a4fd38` | `2026-12-02T09:26:08Z` | `2026-12-02T14:56:08+05:30` | Filesystem mtime |
| [EVD-011-robots.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-011-robots.txt) | `98` | `57b56b5a45f5e2f2f5cefe5a4f7ea11f350230c46b7025a0fdb6a809a04ea3fd` | `2026-12-02T09:26:08Z` | `2026-12-02T14:56:08+05:30` | Filesystem mtime |
| [EVD-012-sitemap-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-012-sitemap-headers.txt) | `231` | `0710e9b78c2d8841a4ee6ac6ca8d4a00728ee4aa5e8310f199f1ee040ac50d50` | `2026-12-02T09:26:09Z` | `2026-12-02T14:56:09+05:30` | Filesystem mtime |
| [EVD-012-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-012-sitemap.xml) | `770` | `bc4b02e31967f4aebaa003d6ebf4d60cb7f806abfa452a04dd879af36bacd1b5` | `2026-12-02T09:26:09Z` | `2026-12-02T14:56:09+05:30` | Filesystem mtime |
| [EVD-013-wpsitemap-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-013-wpsitemap-headers.txt) | `284` | `c2b9526984b21e2c7f92656522197391a000a9ccb38c44e289e15aaadf006085` | `2026-12-02T09:26:11Z` | `2026-12-02T14:56:11+05:30` | Filesystem mtime |
| [EVD-013-wpsitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-013-wpsitemap.xml) | `0` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` | `2026-12-02T09:26:11Z` | `2026-12-02T14:56:11+05:30` | Filesystem mtime |
| [EVD-014-author-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-014-author-sitemap.xml) | `726` | `9ffc041ff1be719a1508047d6f150a74c4a4bdee9a850065ce3090e300903965` | `2026-12-02T09:28:23Z` | `2026-12-02T14:58:23+05:30` | Filesystem mtime |
| [EVD-014-category-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-014-category-sitemap.xml) | `1,611` | `58d091944348c038e6a1d79fa80d9576dcaaebda83cd1e2aebcbc7e0c4fdc41e` | `2026-12-02T09:28:22Z` | `2026-12-02T14:58:22+05:30` | Filesystem mtime |
| [EVD-014-page-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-014-page-sitemap.xml) | `35,631` | `800b1271618cc15dd6cee9f314b11eb507dcaac9f627e3a983c6f2e3e5a8e32f` | `2026-12-02T09:28:20Z` | `2026-12-02T14:58:20+05:30` | Filesystem mtime |
| [EVD-014-post-sitemap.xml](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-014-post-sitemap.xml) | `5,171` | `a2ad60bac0b5e2a74d192e08f1dbeed0b3cdbd75e9c2e37ceb8ca8b04bbcf79b` | `2026-12-02T09:28:19Z` | `2026-12-02T14:58:19+05:30` | Filesystem mtime |
| [EVD-015-about-us-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-about-us-headers.txt) | `659` | `0b6b96235a1e82205fc1104ee40d52db86f3cc4bd0e2fe86be7077b80b13df94` | `2026-12-02T09:28:27Z` | `2026-12-02T14:58:27+05:30` | Filesystem mtime |
| [EVD-015-about-us.html](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-about-us.html) | `157,189` | `31dfaa150cfa55c34c05bc709792a9029d5e100c15349b12007bc7a6828d78fc` | `2026-12-02T09:28:28Z` | `2026-12-02T14:58:28+05:30` | Filesystem mtime |
| [EVD-015-blog-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-blog-headers.txt) | `501` | `ee5882bddad26fa79a57c6710cbe85c3bfa16dc67eaa4542c009d3c507c2cc56` | `2026-12-02T09:28:38Z` | `2026-12-02T14:58:38+05:30` | Filesystem mtime |
| [EVD-015-blog.html](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-blog.html) | `112,891` | `c0fa4ac75d3819bf26579b41d6890001a9c42ed543e90dcf7dc284ae045a908f` | `2026-12-02T09:28:39Z` | `2026-12-02T14:58:39+05:30` | Filesystem mtime |
| [EVD-015-contact-us-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-contact-us-headers.txt) | `661` | `c9755e9293796a9c844684132d375890bec5d880fd8de12b13adc09452b49980` | `2026-12-02T09:28:24Z` | `2026-12-02T14:58:24+05:30` | Filesystem mtime |
| [EVD-015-contact-us.html](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-contact-us.html) | `114,470` | `7d489a051f4c39dc0828e198d49620342b4681a4a94f4d9c9c6f610717fed59a` | `2026-12-02T09:28:25Z` | `2026-12-02T14:58:25+05:30` | Filesystem mtime |
| [EVD-015-portfolio-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-portfolio-headers.txt) | `660` | `7199bbd1086dbf82a9e768a956ffd98fe88e0e6d521b0fcef05c7f9027668817` | `2026-12-02T09:28:35Z` | `2026-12-02T14:58:35+05:30` | Filesystem mtime |
| [EVD-015-portfolio.html](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-portfolio.html) | `130,642` | `dd360b97de34f64dc9337f4b1bcbd8da6cc6692000cd95d131f08982a0ae1ec2` | `2026-12-02T09:28:36Z` | `2026-12-02T14:58:36+05:30` | Filesystem mtime |
| [EVD-015-services-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-services-headers.txt) | `661` | `14e7a5a0288daa83e61aa9a95a577f0afaa43fc6a4d47f8db87e0471485e16df` | `2026-12-02T09:28:31Z` | `2026-12-02T14:58:31+05:30` | Filesystem mtime |
| [EVD-015-services.html](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-015-services.html) | `201,635` | `8270ef1a61e1872e16fa8f968bd482dee2093e137c9af6fd3fe08e7d4e485564` | `2026-12-02T09:28:32Z` | `2026-12-02T14:58:32+05:30` | Filesystem mtime |
| [EVD-016-wpjson-headers.txt](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-016-wpjson-headers.txt) | `520` | `cfafff37a71a0ca0047233f8b9757810c4a6902115a02b7df1fcb0263305d7a0` | `2026-12-02T09:28:41Z` | `2026-12-02T14:58:41+05:30` | Filesystem mtime |
| [EVD-016-wpjson.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-016-wpjson.json) | `356,946` | `963b9af3c77194255cfadeadc0cc2ed7b76c65b4004dfdbcc0546841312dd1e8` | `2026-12-02T09:28:42Z` | `2026-12-02T14:58:42+05:30` | Filesystem mtime |
| [EVD-017-srgit-in-passive-dns.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-017-srgit-in-passive-dns.json) | `1,615` | `ceee55e06d0a792eed2f4a92df70c8964785c18a96b261b07682ff587b19c5a4` | `2026-12-02T09:28:48Z` | `2026-12-02T14:58:48+05:30` | Filesystem mtime |
| [EVD-018-parsed-surface.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-018-parsed-surface.json) | `165,161` | `b744c82abeab90e497d2a486603791bf3d0ef86a7c95525c75797762ad8890b6` | `2026-12-02T09:28:48Z` | `2026-12-02T14:58:48+05:30` | Filesystem mtime |
| [EVD-019-wp-surface-checks.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-019-wp-surface-checks.json) | `57,142` | `77253bb08398497dc149555868f92cc116c0c942a16babc39f12746c72a09115` | `2026-12-02T09:38:18Z` | `2026-12-02T15:08:18+05:30` | Internal `captured_utc` |
| [EVD-020-studioux-passive-dns.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-020-studioux-passive-dns.json) | `1,480` | `771e84286986b84ebcdff854408792b50dec6f9da5aedaa12fbf19e3d5eac63a` | `2026-12-02T09:39:49Z` | `2026-12-02T15:09:49+05:30` | Filesystem mtime |
| [EVD-021-test001-email-dns.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-021-test001-email-dns.json) | `11,728` | `8bd3f7901ebd324a73769186e46e7470866416fcc83ec3795520d9ab3ae8a2cc` | `2026-12-02T10:05:17Z` | `2026-12-02T15:35:17+05:30` | Internal `captured_utc` |
| [EVD-022-test002-page-audit.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-022-test002-page-audit.json) | `24,067` | `e86d5be2d8de02a0e00e466ab6f0e87b34d24378fcaa4256ad3894e3fb31faa1` | `2026-12-02T10:07:46Z` | `2026-12-02T15:37:46+05:30` | Internal `captured_utc` |
| [EVD-023-targeted-validation.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-023-targeted-validation.json) | `54,231` | `013156357ddf6ecc14cbc65ece26bccda3f61e9da0a215eada06b460ff2d8c92` | `2026-12-02T10:08:56Z` | `2026-12-02T15:38:56+05:30` | Internal `captured_utc` |
| [EVD-024-final-surface-checks.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-024-final-surface-checks.json) | `24,082` | `b094897e1c3a36765844ea67968fa68ad4335cfb607113547a6d4a3d4b20655c` | `2026-12-02T10:13:18Z` | `2026-12-02T15:43:18+05:30` | Internal `generated_utc` |
| [EVD-025-evidence-checksums.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-025-evidence-checksums.json) | `7,242` | `d5a74faf1ec6ab9f677ec42cdb70de6c36213a86deceb7a3f9bcac03b3753906` | `2026-12-02T10:13:18Z` | `2026-12-02T15:43:18+05:30` | Internal `generated_utc` |
| [EVD-026-v2-mode-b-validation.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-026-v2-mode-b-validation.json) | `39,288` | `028f08b502b8132671bbca0d482f702cd5f329496132992d04d64ed322cb89fa` | `2026-12-02T17:03:33Z` | `2026-12-02T22:33:33+05:30` | Internal `generated_utc` |
| [EVD-027-v2-authoritative-dns-rdap.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-027-v2-authoritative-dns-rdap.json) | `15,394` | `d3a9888291f29ad3a2d1a9738c6326093204b9b156af9500cc9246d15d47eedf` | `2026-12-02T17:03:24Z` | `2026-12-02T22:33:24+05:30` | Internal `generated_utc` |
| [EVD-027b-rdap-srgit-in.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-027b-rdap-srgit-in.json) | `16,266` | `99fd159c01d4ef03031e28a70d8810acbee6452e9edb4962d9dc0e8e62d8a77c` | `2026-12-02T17:04:01Z` | `2026-12-02T22:34:01+05:30` | Filesystem mtime |
| [EVD-027c-rdap-studioux-in.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-027c-rdap-studioux-in.json) | `16,410` | `cae91ce48cfa2b9a92fcf63775d9f579a60adac6d051ffaed572186aa1f7c0bc` | `2026-12-02T17:04:01Z` | `2026-12-02T22:34:01+05:30` | Filesystem mtime |
| [EVD-028-v2-micro-checks.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-028-v2-micro-checks.json) | `2,056` | `bfc20caab7c123b9fcb449baa07d4f72526fdc2e7e9c692e18fde2ce8a1f7c6a` | `2026-12-02T17:10:27Z` | `2026-12-02T22:40:27+05:30` | Internal `generated_utc` |
| [EVD-029-v2-evidence-checksums.json](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/EVD-029-v2-evidence-checksums.json) | `8,127` | `3cac77e5461f73b0cd4807eea502793e9868416d8d39af354a511d7be3844835` | `2026-12-02T17:10:37Z` | `2026-12-02T22:40:37+05:30` | Internal `generated_utc` |
| [evidence-index.md](../SRGIT-RED-TEAM-ASSESSMENT/06-RED-TEAM-EXECUTION/evidence/evidence-index.md) | `7,418` | `e1b566240b5d0e6278bb5e2ce4d84fb8e70767f4f64d774fa78b56607809b331` | `2026-12-02T10:14:58Z` | `2026-12-02T15:44:58+05:30` | Filesystem mtime |
