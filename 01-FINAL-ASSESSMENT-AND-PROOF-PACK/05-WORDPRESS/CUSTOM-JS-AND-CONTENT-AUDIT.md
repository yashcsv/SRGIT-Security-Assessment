# SRGIT V19 — Custom JS Supply-Chain & Public REST Content Audit (`05-WORDPRESS/CUSTOM-JS-AND-CONTENT-AUDIT.md`)

> **Captured UTC:** `2026-12-03T23:05:48.681149+00:00` | **Anti-Bot Halted:** `False` | **Sources:** `EVD-V19-013`, `EVD-V19-014`.

## 1. Custom / Client-Side Plugin JavaScript Static Audit (`EVD-V19-013`)

| Script URL | HTTP | Bytes | Static Sink / Hardcoded URL / Secret Pattern Hits |
|---|---:|---:|---|
| `https://www.srgit.com/wp-content/plugins/elementor-image-accordion/assets/js/image-accordion.js?ver=1.0.0` | `200` | `2446` | `None detected` |
| `https://www.srgit.com/wp-content/plugins/megamenu-pro/assets/public.js?ver=2.4.2` | `200` | `26483` | `jquery_html=2` |
| `https://www.srgit.com/wp-content/plugins/megamenu/js/maxmegamenu.js?ver=3.10.6` | `200` | `48083` | `None detected` |
| `https://www.srgit.com/wp-content/plugins/scalinghawk-smooth-scroll/assets/js/scalinghawk-smooth-scroll.js?ver=1.0.0` | `200` | `16740` | `None detected` |
| `https://www.srgit.com/wp-content/plugins/scalinghawk-smooth-scroll/assets/js/vendor/lenis.min.js?ver=1.1.18` | `200` | `13020` | `None detected` |
| `https://www.srgit.com/wp-content/plugins/work-process-elementor/assets/js/work-process.js?ver=1.0.0` | `200` | `3121` | `None detected` |

## 2. Public WordPress REST Collections Audit (`/wp/v2/{pages,posts,comments,categories}`)

| Endpoint | HTTP | Count Returned | Third-Party / Flagged Domain Refs | Status |
|---|---:|---:|---:|---|
| `https://www.srgit.com/wp-json/wp/v2/pages?per_page=20` | `200` | `N/A` | `0` (``) | Observed Read-Only |
| `https://www.srgit.com/wp-json/wp/v2/posts?per_page=20` | `200` | `16` | `0` (``) | Observed Read-Only |
| `https://www.srgit.com/wp-json/wp/v2/comments?per_page=20` | `200` | `0` | `0` (``) | Observed Read-Only |
| `https://www.srgit.com/wp-json/wp/v2/categories?per_page=20` | `200` | `11` | `0` (``) | Observed Read-Only |

## 3. Extended TLS Cipher Suite & ALPN Verification (`EVD-V19-014`)

| Probe | Accepted? | Negotiated Version / Cipher / ALPN |
|---|---|---|
| `tlsv1_3_default` | `True` | `TLSv1.3 / ('TLS_AES_256_GCM_SHA384', 'TLSv1.3', 256) / alpn=h2 ` |
| `tlsv1_2_default` | `True` | `TLSv1.2 / ('ECDHE-RSA-AES256-GCM-SHA384', 'TLSv1.2', 256) / alpn=h2 ` |
| `tlsv1_2_weak_rc4_des_null` | `False` | ` /  / alpn= [SSL: NO_CIPHERS_AVAILABLE] no ciphers available (_ssl.c:1006)` |
| `tlsv1_2_static_rsa` | `False` | ` /  / alpn= [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] sslv3 alert handshake failure (_ssl.c:1006)` |
| `tlsv1_2_cbc` | `False` | ` /  / alpn= [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] sslv3 alert handshake failure (_ssl.c:1006)` |

## 4. Remaining Bespoke `1.0.0` Add-On Public Stylesheet Audit (`EVD-V19-015`)

| Asset URL | HTTP | Bytes | External URLs / Secret / Sink Hits |
|---|---:|---:|---|
| `https://www.srgit.com/wp-content/plugins/elementor-services-list/assets/css/services-list.css?ver=1.0.0` | `200` | `4437` | `None detected` |
| `https://www.srgit.com/wp-content/plugins/elementor-skin-steps/assets/css/skin-steps.css?ver=1.0.0` | `200` | `4352` | `None detected` |
| `https://www.srgit.com/wp-content/plugins/elementor-stacking-cards/assets/css/stacking-cards.css?ver=1.0.0` | `200` | `2455` | `None detected` |
| `https://www.srgit.com/wp-content/plugins/mivon-hover-list/assets/css/mivon-hover-list.css?ver=1.0.0` | `200` | `3927` | `None detected` |
