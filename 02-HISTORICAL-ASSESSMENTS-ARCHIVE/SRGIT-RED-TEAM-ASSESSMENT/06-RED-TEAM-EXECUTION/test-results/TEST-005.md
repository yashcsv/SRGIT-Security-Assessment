# Test Execution Result — `TEST-005` (`ATTACK-005`)

- **Asset:** `https://www.srgit.com/` (`AST-002`)
- **Timestamp:** `2026-12-02T10:07:46Z` through `2026-12-02T10:13:18Z`
- **Method:** HTML/DOM dependency inspection across all 45 sitemap URLs (`EVD-022`, `EVD-024`), external domain passive DNS (`EVD-017`, `EVD-020`), VirusTotal passive reputation lookup, and `target="_blank"` `rel` audit (`EVD-024`) without actively probing excluded third-party servers.
- **Observed Results:**
  1. **Unpinned Bare CDN Script Tag:** `<script src="https://unpkg.com"></script>` (no package name, no pinned version, no Subresource Integrity `integrity`, no `Content-Security-Policy`) is embedded on **45 / 45** audited pages and blog posts (`EVD-022`, `EVD-024`).
  2. **External CSS Import Dependency:** `@import url("https://studioux.in/mockupdesign/style.css");` loads cross-origin CSS from `studioux.in` (`91.232.125.62`) on `/`, `/home-changes/`, and `/home-2-2/` (`EVD-010`, `EVD-018`, `EVD-022`) without SRI or CSP restrictions.
  3. **VirusTotal-Flagged Sibling Domain References (`srgit.in`):** `robots.txt` declares `Sitemap: https://srgit.in/sitemap.xml` & `sitemap_1.xml` (`EVD-011`); `contact-us` `og:image`, Yoast author `sameAs`, and public pages/posts reference `srgit.in` (`EVD-015`, `EVD-019`, `EVD-022`, `EVD-024`). Passive VirusTotal check (`2026-12-02`) showed `srgit.in` flagged with `3 malicious / 2 suspicious` detections (`2026-11-26`), hosted on the same IP (`91.232.125.62`) and nameservers (`ns1/ns2.studioux.in`) as `studioux.in` (`EVD-017`, `EVD-020`).
  4. **`target="_blank"` Missing `rel="noopener"` (`EVD-024`):** 13 of 13 `target="_blank"` anchors on homepage and 4 of 4 footer social links across `/about-us/`, `/services/`, `/portfolio/`, `/contact-us/`, `/blog/` omit `noopener`/`noreferrer`. (Modern browsers default `target="_blank"` to implicit `noopener`, making this Low/hygiene severity for legacy browser support.)
- **Conclusion:** **CONFIRMED WEAKNESS (`STRONG` evidence).** Significant client-side supply-chain governance gap and brand/reputation exposure from referencing external/flagged infrastructure.
