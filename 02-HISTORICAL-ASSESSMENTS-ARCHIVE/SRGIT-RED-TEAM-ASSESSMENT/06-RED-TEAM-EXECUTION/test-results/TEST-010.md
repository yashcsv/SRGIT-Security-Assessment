# Test Execution Result — `TEST-010` (`ATTACK-010`)

- **Asset:** `https://www.srgit.com/` (`AST-002`)
- **Timestamp:** `2026-12-02T10:08:56Z` (`EVD-023`) through `2026-12-02T10:13:18Z` (`EVD-024`)
- **Method:** Independent multi-artifact plugin version corroboration via HTTP `GET` on `/wp-content/plugins/<slug>/readme.txt`, `Last-Modified` timestamps, DOM asset `?ver=` strings, and `window.angiePlugin` / HTML comments.
- **Observed Version Matrix (`EVD-018`, `EVD-023`, `EVD-024`):**
  - **Elementor Pro:** Asset `?ver=4.2.1`; `readme.txt` `200 OK` (`Last-Modified: Mon, 03 Aug 2026`, omits stable tag) -> `4.2.1` (`CVE-2026-32475`, fixed `4.2.2`).
  - **Max Mega Menu (`megamenu`):** JS `?ver=3.10.6`; `readme.txt` `200 OK` (`Stable tag: 3.10.5`, `Last-Modified: Thu, 06 Aug 2026`) -> Both `3.10.5` and `3.10.6` fall inside vulnerable range `<= 3.10.10` (`CVE-2026-134992` Stored XSS, fixed `3.10.11`).
  - **Elementor:** `readme.txt` `Stable tag: 4.2.3` (`25 Aug 2026`) & meta/assets `4.2.3` -> Vulnerable (`<= 4.3.5`, `CVE-2026-109884` / `109883` / `120850`, fixed `4.3.6`).
  - **Yoast SEO Premium:** `readme.txt` `Stable tag: 26.8` (`23 Jan 2026`) & HTML comment `v26.8` -> Vulnerable (`CVE-2026-10821` `< 27.6.1`, `CVE-2026-120413` `< 28.9`, `CVE-2026-1293` `<= 26.8`).
  - **Premium Addons for Elementor:** `readme.txt` `Stable Tag: 4.11.117` (`06 Nov 2026`) & asset `4.11.117` -> Vulnerable (`<= 4.11.119`, `CVE-2026-131766`, `CVE-2026-131743`, `CVE-2026-129012`, fixed `4.11.120`).
  - **Contact Form 7:** `readme.txt` `Stable tag: 6.1.7` (`25 Aug 2026`) & asset `6.1.7` -> Vulnerable (`< 6.2.5`, `CVE-2026-120406` / `120407`; NOT affected by `CVE-2026-114432`).
  - **Ultimate Addons for Elementor:** Asset `?ver=1.36.41`; `readme.txt` returns `404` -> Vulnerable (`<= 1.45.2`, `CVE-2026-66688`, fixed `1.45.2.1`; patched against `CVE-2024-37455`).
  - **Angie (`angie`):** `readme.txt` `Stable tag: 1.1.19` (`06 Oct 2026`) & `window.angiePlugin` `1.1.19`.
- **Conclusion:** **CONFIRMED OUTDATED VULNERABLE PLUGINS (`STRONG` multi-source version corroboration).**
