# Company Profile — SRGIT

## 1. Organization Overview

| Attribute | Verified Observation | Source / Evidence Class |
|---|---|---|
| **Brand / Trade Name** | SRGIT (SunRise Group of International Technology) | Official website (`https://www.srgit.com/`) + Third-party business registries (`E2`, `E3`) |
| **Primary Website** | `https://srgit.com/` -> canonical `https://www.srgit.com/` | Direct HTTP observation (`EVD-005`, `EVD-010`) (`E1`, `E2`) |
| **Industry** | Information Technology & Services — Web Design, WordPress, Mobile (Flutter), AI Integrations, API Integrations, SEO | Official website (`/services`, `/about-us`) + LinkedIn/Tavily (`E2`, `E3`) |
| **Business Model** | B2B Offshore Software, Web, Mobile App & Digital Marketing Consultancy | Official website + public business directories (`E2`, `E3`) |
| **Founding Year (Reported)** | 2007 / 2008 | Public registries (Tracxn, IndiaMART, The Company Check, Tavily Knowledge) (`E3`) |
| **Reported Leadership / Founders** | Shraddha Pathak, Vipin Pathak (per external business profiles; not listed on corporate site's About page) | Public business profiles (`Tracxn`, `The Company Check`) (`E3`) |
| **Operational Locations** | 1) Bengaluru: `C11 Legacy Ariston Apartments, Site no.82&85, Ananthapura, Yelahanka, Bengaluru, Karnataka 560064`<br>2) Jabalpur: `385 "Shubham" New Adarsh Colony, MR-4 Rd, I/F, Gajannan Park, Jabalpur, Madhya Pradesh 482001` | Official website (`/contact-us` and `/portfolio` / `/services` footers via `tavily_extract`) (`E2`) |
| **Public Contact Channels** | Email: `contact@srgit.com`<br>Phone: `+91 761 4031437`<br>Contact Form: Contact Form 7 (`wpcf7-f2548`) across homepage, About, Services, Portfolio, Contact Us | Official website HTML (`EVD-010`, `EVD-015`, `EVD-018`) (`E2`) |
| **Official Social Links** | Facebook (`facebook.com/srgit`), LinkedIn (`linkedin.com/company/srgit`), X (`x.com/srgit`), Instagram (`instagram.com/srgit`) | Homepage HTML & Tavily OSINT (`E2`, `E3`) |

## 2. Publicly Marketed Services vs. Verified Website Technology

> Per `main_prompt.md` §8.1, public marketing claims must be strictly separated from verified technology powering the authorized target (`https://www.srgit.com/`).

### 2.1 Advertised Capabilities (Marketing Statements)
- Custom Web Design & Redesign, Responsive Web Design, UI/UX (Figma, Adobe XD, Sketch, InVision)
- WordPress Development, Webflow Design & Development, E-Commerce (Magento, WooCommerce/custom stores)
- Flutter Mobile App Development, iOS/Android, Unity/Unreal/Web3 Game Development
- Enterprise API Development & Integration, OpenAI / ChatGPT Chatbot Development, Cloud-Native, IoT, SEO & Digital Marketing

### 2.2 Verified Website Technology (Direct Technical Observation)
- **CMS / Platform:** WordPress `7.1.5` with `hello-elementor` theme `3.4.6` (`EVD-010`, `EVD-018`)
- **Web Server & Hosting:** Apache HTTP Server on `69.167.168.8` (Liquid Web Inc. `69.167.128.0/18`, PTR `host.creativethemes.co.in.`, cPanel/WHM environment) (`EVD-001b`, `EVD-005`, `EVD-006`, `EVD-008`)
- **DNS & Registrar:** PublicDomainRegistry.com (`PDR Ltd.`), OrderBox DNS (`sunrise.*.orderbox-dns.com`), SOA admin `payment.srgit.com` (`EVD-002`, `EVD-001b`)
- **Email & Collaboration Providers:** Google Workspace MX (`aspmx.l.google.com`) + Google DKIM (`google._domainkey`); Titan Email SPF include + Titan DKIM (`titan1._domainkey`); Microsoft 365 domain verification TXT (`MS=B8A0B9F60C510CC730CD9CD921767C01999E6692`) (`EVD-001b`, `EVD-008`)
- **Active Site Plugins (Observed in DOM & `wp-json`):** Elementor `4.2.3`, Elementor Pro `4.2.1`, Contact Form 7 `6.1.7`, Yoast SEO Premium `26.8`, Max Mega Menu `3.10.6` / Pro `2.4.2`, Ultimate Addons for Elementor `1.36.41`, Premium Addons for Elementor `4.11.117`, Marquee Addons for Elementor `3.9.93`, Ally (`pojo-accessibility`) `4.1.4`, Elementor MCP Composer `v1.0.19`, Angie (`angie/v1`), Elementor AI (`elementor-ai/v1`), CookieYes (`cookiez/v1`), Image Optimizer (`image-optimizer/v1`), plus custom/niche plugins (`elementor-image-accordion`, `elementor-services-list`, `elementor-skin-steps`, `elementor-stacking-cards`, `mivon-hover-list`, `scalinghawk-smooth-scroll`, `work-process-elementor`).
