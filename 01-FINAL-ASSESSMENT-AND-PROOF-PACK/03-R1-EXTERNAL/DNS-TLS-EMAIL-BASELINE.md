# SRGIT V19 — R1 DNS, TLS & Email Authentication Baseline (`03-R1-EXTERNAL/DNS-TLS-EMAIL-BASELINE.md`)

> **Fresh Live Verification Window:** `2026-12-03T22:27Z – 22:29Z` (`2026-12-04T03:57–03:59 IST`) | **Evidence:** `EVD-V19-001`, `EVD-V19-002`, `EVD-V19-002B`, `EVD-V19-005` + inherited `EVD-V8-004`, `005`, `006`, `EVD-V12-002`.

## 1. Domain Registration & Critical Operational Finding (`EVD-V19-001`)
- **Domain:** `SRGIT.COM` (`AST-002`) via Verisign RDAP (`https://rdap.verisign.com/com/v1/domain/srgit.com`).
- **Registration Date:** `2007-12-19T13:31:56Z` | **Last Changed:** `2025-12-19T17:26:31Z`.
- **Expiration Date:** **`2026-12-19T13:31:56Z`** (**`15` calendar days remaining** from `2026-12-04` -> urgent `P0` renewal/billing confirmation `REM-08`).
- **EPP Status:** `client transfer prohibited` | **DNSSEC `delegationSigned`:** **`false`**.
- **Authoritative Nameservers:** `SUNRISE.EARTH.ORDERBOX-DNS.COM`, `SUNRISE.MARS.ORDERBOX-DNS.COM`, `SUNRISE.MERCURY.ORDERBOX-DNS.COM`, `SUNRISE.VENUS.ORDERBOX-DNS.COM` (Cloudflare MCP confirmed `0` zones for `srgit.com` under connected account `EVD-V19-008`).

## 2. Live Authoritative DNS & Email Security (`EVD-V19-002`, `EVD-V19-002B`, `EVD-V19-014`)
- **SOA:** Primary `sunrise.mars.orderbox-dns.com`, `NameAdministrator: payment.srgit.com`, `SerialNumber: 2026011403` (unchanged from `2026-12-03` V8 baseline).
- **A / WWW:** `srgit.com` -> `91.232.125.62` (`www.srgit.com` -> `91.232.125.62`).
- **MX (`EVD-V19-014` Authoritative OrderBox Check):** All **`7` MX records point exclusively to Google Workspace** (`aspmx.l.google.com` `10`, `alt1/alt2.aspmx.l.google.com` `20`, `aspmx2..5.googlemail.com` `30`); neither Titan (`spf.titan.email`) nor Microsoft 365 hosts inbound mail.
- **MX / Identity Sprawl:** `TXT` contains **three** strings:
  1. `MS=B8A0B9F60C510CC730CD9CD921767C01999E6692` (Microsoft 365 domain verification).
  2. `v=spf1 include:spf.titan.email ~all`
  3. `v=spf1 include:_spf.google.com -all`
  - **Defect Confirmed (`E3`):** Multiple `v=spf1` TXT records trigger **RFC 7208 §3.2 `PermError`** at compliant receivers (`V8-FND-01`, `AP-02`).
- **DKIM:** Active `google._domainkey.srgit.com` (`2048`-bit RSA key) AND legacy `titan1._domainkey.srgit.com` (`EVD-V19-002`).
- **DMARC / MTA-STS / TLS-RPT / BIMI:** `_dmarc.srgit.com` returned SOA negative (`absent`); `_mta-sts` & `_smtp._tls` absent (`EVD-V8-004`, `EVD-V19-002`).
- **CAA & DNSSEC (`EVD-V19-002B`):** Direct raw UDP/TCP DNS queries for `CAA` (`Type 257`), `DNSKEY` (`Type 48`), and `DS` (`Type 43`) returned `ancount=0` / SOA-negative (`EVD-V19-002B`). Any public CA can issue certificates without CAA restriction (`V8-FND-15`).

## 3. Transport Layer Security (`EVD-V19-005`, `EVD-V19-014` & `EVD-V8-006`)
- **Protocol & Cipher Negotiation:** `www.srgit.com:443` accepts **`TLSv1.3`** (`TLS_AES_256_GCM_SHA384`, `alpn=h2`) and **`TLSv1.2`** (`ECDHE-RSA-AES256-GCM-SHA384`, `alpn=h2`); legacy `TLSv1.0`/`TLSv1.1`, weak ciphers (`RC4/3DES/DES/NULL/MD5`), static-RSA key exchange, and `TLSv1.2` CBC suites are strictly rejected (`EVD-V8-006`, `EVD-V19-014`).
- **X.509 Certificate:** Issued by Let's Encrypt, **`notAfter: Jan 30 08:05:15 2027 GMT`**, **`SAN_COUNT= 9`** (`CN=webmail.srgit.com` binding `autoconfig`, `autodiscover`, `cpanel`, `cpcalendars`, `cpcontacts`, `srgit.com`, `webdisk`, `webmail`, `www.srgit.com`). Sharing the public web certificate across cPanel/webmail endpoints conflates hosting control-plane metadata with the public website (`V8-FND-15`).

## 4. Canonical Redirect Chain, Extra DNS Records & Passive IP RDAP (`EVD-V19-016`)
- **HTTP -> HTTPS & Apex -> `www` Redirects:** `http://srgit.com/`, `https://srgit.com/`, and `http://www.srgit.com/` all issue HTTP `301` directly to `https://www.srgit.com/` (`200 Apache`), with **`Strict-Transport-Security: null`** on every hop (`REM-18`).
- **Cookie & Public File Posture (`halted_antibot: false`):** `/wp-login.php` sets `wordpress_test_cookie` with `Secure; HttpOnly` (absent `SameSite`); `/wp-content/uploads/` returned `404` on `2026-12-03T23:28Z`, whereas `/readme.html`, `/license.txt`, `/wp-links-opml.php` (`WordPress/7.1.5`), `robots.txt` (still advertising `https://srgit.in/sitemap*.xml`), `oEmbed`, `/feed/`, and `/author-sitemap.xml` (disclosing `admin`) all served HTTP `200`.
- **Additional DNS & IP ASN Ownership:** `AAAA`, `_mta-sts.srgit.com` TXT, and `default._bimi.srgit.com` TXT are absent; **`mta-sts.srgit.com` `A` record points to legacy `69.167.168.8`** (`LIQUIDWEB` `69.167.128.0/18`, ARIN); current web IP **`91.232.125.62` resolves to `Hosting-Heroes` (`91.232.124.0/23`, `GB`, `ORG-THHL1-RIPE`)**.
