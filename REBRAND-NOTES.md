# Insight Editor — Vercel Variant Rebrand Notes

Deployment origin for this variant: https://insighteditor-web.vercel.app
Built from `~/workspace/insight-editor/rebuild/` (source untouched). This folder
intentionally excludes the APK binary and the `assets/` folder — all screenshots
are hot-linked from the public source repo's raw file URLs, using the exact same
URL mapping as the GitHub Pages variant.

## New palette (light theme)

| Role | Value |
| --- | --- |
| Page background | #FDFBF7 (warm off-white) |
| Secondary background | #F6F1E7 (warm sand tint) |
| Card background | #FFFFFF / rgba(255, 255, 255, 0.88) |
| Glass / header background | rgba(253, 251, 247, 0.88) |
| Primary accent (teal) | #0F766E |
| Teal dark (hover/pressed) | #115E59 |
| Teal mid | #0D9488 |
| Teal bright (gradient start) | #14B8A6 |
| Teal pale tints | #2DD4BF, #5EEAD4, #99F6E4 |
| Secondary accent (amber) | #D97706 (deep hover #B45309, bright #F59E0B in icon) |
| Primary text | #1E293B (dark slate) |
| Secondary text | #475569 |
| Muted text | #64748B |
| Borders / dividers | rgba(30, 41, 59, 0.08–0.12) |
| Accent border | rgba(15, 118, 110, 0.35) |
| Image wells (behind screenshots) | #E7E0D2 |
| Modal scrims | rgba(30, 41, 59, 0.72) |
| Shadows | soft slate, rgba(30, 41, 59, 0.10–0.18) |
| Alert red (semantic only) | #DC2626 / #E11D48 |

The favicon was redrawn on the new palette (teal tile, ivory bars, amber peak),
the web-app manifest now uses an off-white background with a teal theme colour,
and every page's browser theme-colour meta is the off-white background value.
Buttons, cards, header, footer, badges, FAQ wells, phone mockup and overlays all
follow the light theme.

## Page titles — old → new

- **index.html**
  - Old: Insight Editor — Instagram Insights Editor App & APK Download (Free for Android)
  - New: Insight Editor App — Free Instagram Insights Editor & APK Download for Android
- **insights-editor-apk.html**
  - Old: Insight Editor APK Download — Instagram Insights Editor APK (Free, Latest Version)
  - New: Download Insight Editor APK — Free Instagram Insights Editor for Android (Latest)
- **instagram-analytics-editor.html**
  - Old: Instagram Analytics Editor — Edit Reel Retention, Reach & Demographics Free
  - New: Instagram Analytics Editor App — Change Reel Retention, Reach & Audience Stats Free
- **instagram-insights-editor-apk-for-whop.html**
  - Old: Instagram Insights Editor APK for Whop — Video Proof for Content Approval
  - New: Insights Editor APK for Whop Creators — Record Video Proof That Gets Approved

On every page the meta description, H1 and first intro paragraph were also
rewritten in fresh wording (same facts, same target keywords), the old
title/description strings were replaced everywhere else they appeared
(social meta tags, schema names), and several section headings were varied.
Facts are unchanged: app version v2.4.0, size 24.1 MB, and the Telegram
download link are exactly as in the source.

## Verification results (grep over this whole folder)

- Origin placeholder tokens remaining: **0** — every occurrence replaced with
  https://insighteditor-web.vercel.app (sitemap lists exactly the 4 pages on
  this origin; robots.txt and llms.txt reference this origin for the site's
  own URLs).
- Previous dark-theme hex codes (near-black background, violet and indigo
  accent codes) remaining: **0** in styles.css, the HTML files, the manifest
  and the favicon. The purple/indigo rgba families are likewise at **0**.
- Banned schema types (article-style types, how-to type) present: **0**.
  Schema types in use are evergreen only: WebSite, WebPage,
  SoftwareApplication, FAQPage, Organization, BreadcrumbList (plus their
  standard sub-types such as Question/Answer, ListItem, Offer, ImageObject,
  ContactPoint).
- Publication/modification date fields in schema or anywhere else: **0**.
- Local screenshot references remaining: **0** — the set of
  raw.githubusercontent image URLs is identical to the set used by the
  GitHub Pages variant; no unencoded (literal-space) image URLs.
- sitemap.xml parses as well-formed XML; manifest.json and vercel.json parse
  as valid JSON; every JSON-LD block on all 4 pages parses as valid JSON.
- Telegram download links intact on all pages; APK redirect rules in
  vercel.json unchanged.
