# Agent Buy Network Changelog

Public milestone history for all 8 live Agent Buy Network domains (`agentbuynetwork.com`, `agentbuyparts.com`, `agentbuygift.com`, `agentbuygold.com`, `agentbuysilver.com`, `agentbuyphone.com`, `agentbuycoffee.com`, and `agentbuybeer.com`).

Entries cover public site changes, index updates, accessibility improvements, and public routing updates.

---

## 2026-12-20
- **Added canonical URL tags, Open Graph and X social preview cards, and matching browser tab icons (`favicon.svg`, `favicon.ico`, `social-card.png`) across all 8 live domains.**
- **Enabled `www.` to root domain `301` redirects across all 8 live domains:** Any request to `https://www.agentbuy*.com/` or subpaths (including `/llms.txt` and `/findings`) now permanently redirects to the canonical root domain.

## 2026-12-19
- **Completed WCAG AA / ADA accessibility remediation across all 8 live domains (100/100 Google Lighthouse Accessibility, 0 axe-core violations in light and dark mode, zero third-party overlays):** Underlined links by default, raised light-mode label and footer link contrast above WCAG AA minimums, added keyboard focusability to `/guide` code blocks, added `<main>` landmarks to all `404.html` pages, added `:focus-visible` focus rings and "Skip to main content" links, and added a plain-English Accessibility statement to every HTML footer.
- **Added Bullion Price Check and OunceScout to Gold and Silver:** Expanded `agentbuygold.com` (11 to 13 sources) and `agentbuysilver.com` (11 to 13 sources), bringing the network to **87 total spoke listings across 74 unique companies**.
- **Added uniform legal and privacy footer notices across all 8 domains:** Added `Third-Party Commercial Ties` to all HTML pages, `llms.txt`, and `llms-full.txt`, plus `Privacy & Cookies` to all HTML footers.
- **Disabled HTML email obfuscation across all 8 live domains:** Public contact email (`agentbuynetwork@gmail.com`) now renders directly in plain HTML without JavaScript decoding.

## 2026-12-17
- **Published December 2026 Audit Findings (`/findings`):** Firsthand audit of 100 unique stores and data providers across 7 categories, including `llms.txt` adoption, Shopify auto-templates, `robots.txt` AI crawler policies, and server-side crawler logs.
- **Network expansion (45 to 83 live-checked spoke listings across 72 unique companies):** Expanded Gold (2 to 11), Silver (2 to 11), Phone (1 to 10), Parts (18 to 22, moving RV Part Shop and PartsAndPlanes to "Not Yet Listed"), Gift (13 to 16), and Coffee (3 to 7, adding a "Not Yet Listed" section), refreshing check dates across all 7 spokes.
- **Added top-of-page free-listing seller callouts** to all 8 homepages (`index.html` only; `llms.txt` and `llms-full.txt` untouched).
- **Verified and submitted sitemaps** for all 8 live domains in Google Search Console and Bing Webmaster Tools.
- **Launched `@agentbuynetwork` on X** (`https://x.com/agentbuynetwork`).

## 2026-12-15
- **Synced `sitemap.xml` `<lastmod>` dates across all 8 live domains** and added automated sitemap freshness validation.

## 2026-12-13
- **Expanded `agentbuyparts.com` (17 to 18 sources):** Added Oyster Aero (`llms.txt` and MCP servers) and synced Hub counts.

## 2026-12-07
- **Published Agent-Ready Seller Guide (`/guide`)** and added a plain-English "What We Look For" section to the Hub homepage.
- **Standardized `Content-Signal` directives** (`search=yes, ai-input=yes, ai-train=yes` under `User-agent: *`) across all 8 `robots.txt` files.
- **Updated `agentbuybeer.com` (7 to 6 listed sources):** Moved DRINKS to "Not Yet Listed."

## 2026-11-22
- **Hardened HTTP security headers across all 8 domains** (`HSTS`, `CSP`, `X-Frame-Options`, `Permissions-Policy`) and updated public contact email to `agentbuynetwork@gmail.com`.

## 2026-11-19
- **Rolled out Level 2 Agent Readiness across all 8 live domains:** Added HTTP `Link` discovery headers (`_headers`), standardized `robots.txt` AI crawler rules, added token-savings framing, and unified the Autonomous Agent Legal Notice.

## 2026-10-27
- **Expanded `agentbuyparts.com` (15 to 17 sources)** and piloted Level 2 Agent Readiness HTTP `Link` headers and token-savings framing.

## 2026-10-10
- **Expanded `agentbuyparts.com` (8 to 15 sources):** Added powersports, RV, marine, and vehicle fitment sources including MCP servers.

## 2026-10-08
- **Full link-by-link network audit across all 8 domains:** Standardized `robots.txt` and `404.html`, switched all entries to strictly neutral descriptions with last-checked dates, and added "Not Yet Listed" sections.

## 2026-10-07
- **Canonical domain redirects live:** Enabled `301` redirects from all 8 `*.pages.dev` preview hostnames to their canonical domains.
