# Insight Editor — Rebuild Optimization Report

Built 2026-12-02 from `~/workspace/insight-editor/source/` into `~/workspace/insight-editor/rebuild/`.
The source clone was not modified. Data basis: GSC last 3 months for insighteditor.vercel.app
(1,300 clicks / 4,524 impressions / avg pos 4.1) — see
`~/workspace/goals/insight-editor-homepage-indexing/hidden_files/gsc-3month-vercelapp-2026-12-02.md`.

## Site structure (4 pages)

| URL path | File | Purpose |
|---|---|---|
| `/` | `index.html` | Homepage (was 1,218 clicks, pos 3.94 — now "Crawled – currently not indexed") |
| `/insights-editor-apk` | `insights-editor-apk.html` | **Restored standalone APK download page** (was 117 clicks, pos 6.1, the only indexed page) |
| `/instagram-insights-editor-apk-for-whop` | `instagram-insights-editor-apk-for-whop.html` | NEW — Whop/Clipster cluster |
| `/instagram-analytics-editor` | `instagram-analytics-editor.html` | NEW — "instagram analytics editor" cluster |

## Changes made and why

### 1. Killed the redirect that was eating the only indexed page (critical)
- Source `vercel.json` 301-redirected `/insights-editor-apk` → `/` — i.e. the one page Google had
  indexed (117 clicks, pos 6.1) was being permanently redirected into the homepage Google had
  dropped ("Crawled – currently not indexed"). Both redirect rules (`/insights-editor-apk`,
  `/insights-editor-apk.html`) are **removed** from the rebuild's `vercel.json`.
- `/insights-editor-apk` is again a real standalone page with substantial original content targeting
  the APK query cluster: "insight editor apk" (112 clicks, pos 3.11), "instagram insights editor apk"
  (38 clicks), "instagram insights editor apk latest version", "instagram insights editor free"
  (18 clicks), "instagram insights editor apk mod" (12 clicks — answered honestly: no mod exists or
  is needed, official app is free). Download buttons point to https://t.me/insighteditorapk/113,
  matching the existing setup.
- The APK binary redirects were **kept**: on Vercel, `/instagram-insight-editor.apk` (and the
  dot-variant) still redirect to the Telegram post.

### 2. Sitemap rebuilt
- Source sitemap listed **only the homepage**. Rebuild sitemap lists exactly the 4 pages above,
  keeps the homepage image-sitemap entries, and drops `<changefreq>weekly</changefreq>` (a freshness
  signal — the site is evergreen) and `<lastmod>` (omitted rather than risk an inaccurate date).

### 3. Homepage strengthened (kept design/content as base)
- **Title:** `Insight Editor — Instagram Insights Editor App & APK Download (Free for Android)`
  (targets "insight editor" 170 clicks, "instagram insights editor" 129, "instagram insight editor app" 69).
- **H1:** `Insight Editor — Instagram Insights Editor App & APK` (exactly one H1).
- **Meta description** rewritten around the same cluster + the free/offline/no-login proof points.
- **New content sections** so the page is not thin (the likely reason for "Crawled – not indexed"):
  - `#how-it-works` — 4-step how-it-works (download → open a screen → edit live → record & share).
  - `#who-its-for` — Whop creators & Whop India sellers, Clipster editors, agencies/social media
    managers, creators building a portfolio (audiences named in the source's own llms.txt/specs).
  - `#guides` — internal-link hub to all three subpages with descriptive anchors.
- **Internal links added:** nav (APK Download, Analytics Editor), the Whop section and features area
  now link onward, the snippet box links to the APK page, footer links to all pages. All FAQ answers
  that previously linked to the old homepage URL now link to the relevant internal page.
- **FAQ kept** (16 visible questions grounded in real queries: free, mod, Whop, install, latest
  version, profile insights, insights download).

### 4. NEW page — `/instagram-insights-editor-apk-for-whop`
- The query "instagram insights editor apk for whop" earned 36 clicks at pos 5.15 from nothing more
  than a homepage fragment (`#whop-clipster`). A dedicated page — why Whop wants video proof, what
  reviewers check, a 4-step record-and-submit workflow, creator tips, Whop India + Clipster angles,
  FAQ — gives that cluster a real target that should push toward top 3. Links to the APK page,
  the analytics page and home.

### 5. NEW page — `/instagram-analytics-editor`
- "instagram analytics editor" sits at pos 3.35 with 153 impressions but only 17.0% CTR — a ranking
  that is already won and a snippet that is not. Dedicated page with a click-worthy title
  ("Instagram Analytics Editor — Edit Reel Retention, Reach & Demographics Free") and real content
  covering only features the source site itself describes: retention graph editor, average watch
  time, reach/views editor, engagement statistics (likes/comments/shares/saves), the "when people
  liked your Reel" graph, audience demographics (countries, age, gender, follower split) and traffic
  sources. FAQ + screenshots included; links to APK page and Whop guide.

### 6. Schema — EVERGREEN ONLY (Alex's hard rule)
- **Removed from source schema:** `HowTo` and `ItemList` (not on the allowed list), `SearchAction`
  (the site has no search function — it was fictitious), `SpeakableSpecification`.
- **Kept/used on every page, and only these:** `WebSite`, `WebPage`, `SoftwareApplication`
  (+ `MobileApplication`), `Organization`, `FAQPage`, `BreadcrumbList`.
- **No publication / modification date fields anywhere.** No article-type schemas anywhere —
  verified by grep (0 matches, including in comments).
- FAQPage schema on each subpage matches that page's visible FAQ word-for-word in substance;
  homepage FAQ schema is a 12-question subset of its visible FAQ topics.
- All JSON-LD blocks parse as valid JSON (verified programmatically).

### 7. Kept intact
- Google verification file `google97f74c7569492916.html` (see deploy note — it verifies the OLD
  property), `favicon.svg`, `manifest.json`, `llms.txt`, `robots.txt`, all assets, `main.js`,
  `styles.css` (plus a small appended block for subpage hero/breadcrumb/prose), and the APK binary
  (copied byte-identical, md5 `c177ae2b366f3d1c3705c90f590bcdc2`, 24,258,351 bytes).
- `llms.txt` updated: all URLs parametrised (see below), the APK-page reference now points to the
  real `/insights-editor-apk`, and the Whop + Analytics guide URLs were added to the header block.
- `robots.txt`: unchanged crawler policy (allow all, `.apk` disallowed); only the Sitemap line and
  header comment were parametrised.
- `manifest.json`: `start_url`, `scope` and the icon path changed from root-absolute (`/`) to
  relative (`./`) so the PWA works under the GitHub Pages subpath as well as a domain root.

### 8. Mobile
- 83% of clicks are mobile. The stylesheet already had breakpoints at 992/768/600/480px (mobile nav
  drawer, stacked grids, full-width CTAs); all new pages reuse the homepage's existing responsive
  classes, and the two new components (`.page-hero`, `.prose-card`) ship with their own ≤768px rules.
  Verified structurally (shared CSS + class reuse); a device/headless render was not possible in
  this environment (no browser available) — spot-check on a phone after deploy.

## Per-host URL checklist (deploy time) — IMPORTANT

No file in the rebuild hardcodes the old domain (grep-verified: 0 occurrences of
`insighteditor.vercel.app`). Instead, every absolute URL uses the literal placeholder token
**`https://insighteditor-web.vercel.app`**. Deploying to a host = one find-and-replace of `https://insighteditor-web.vercel.app` across the repo,
with the host's origin (**no trailing slash**):

| Host | Replace `https://insighteditor-web.vercel.app` with |
|---|---|
| GitHub Pages | `https://raushanmaurya75.github.io/insighteditor-web` |
| Vercel (new project) | the new project's origin, e.g. `https://<project-name>.vercel.app` |

Files containing `https://insighteditor-web.vercel.app` (replace in all of them): `index.html` (28), `insights-editor-apk.html`
(25), `instagram-insights-editor-apk-for-whop.html`, `instagram-analytics-editor.html`, `sitemap.xml`
(11 — canonical + image locs), `robots.txt` (3 — the `Sitemap:` line must be the full absolute
sitemap URL after replacement), `llms.txt` (77).

What those tokens feed: `<link rel="canonical">`, `og:url`, `og:image`, `twitter:url`,
`twitter:image`, hreflang (homepage), every JSON-LD `@id`/`url`/`downloadUrl`, sitemap `<loc>`s and
robots' `Sitemap:` line. Everything else (nav, internal links, CSS/JS/assets) is relative and works
unchanged on both hosts, including under the GitHub Pages subpath.

### Host-specific behaviour to know
- **APK file:** GitHub Pages serves `instagram-insight-editor.apk` directly from the repo (24 MB —
  within Pages limits). On Vercel, `.vercelignore` excludes `*.apk` from the deployment bundle and
  `vercel.json` redirects `/instagram-insight-editor.apk` → https://t.me/insighteditorapk/113
  (unchanged from source). Download buttons on all pages go to the Telegram post on both hosts.
- **`vercel.json` is ignored by GitHub Pages** — harmless to keep in the repo.
- **Clean URLs:** internal links are extensionless (`./insights-editor-apk`). Vercel resolves them
  via `cleanUrls: true` (kept); GitHub Pages resolves `name.html` at the extensionless path natively.
- **Search Console:** each host is a NEW property — the bundled
  `google97f74c7569492916.html` verifies the old vercel.app property only. Add each new host as its
  own GSC property (URL-prefix), verify (HTML file or meta tag method), then submit `sitemap.xml`.
  Do not expect the old property's rankings to transfer; the win is a crawlable, content-rich site
  whose homepage can earn indexing instead of sitting at "Crawled – currently not indexed".

## Facts that could NOT be verified

- **App claims are sourced from the site's own copy, not independently tested:** version "v2.4.0",
  package name `com.insightseditor.instagram.whop`, Android 7.0–15+ support, "VirusTotal & Google
  Play Protect clean", and feature behaviour all come from the source site's index.html/llms.txt.
  The APK file size claim (24.1 MB) is consistent with the actual binary (24,258,351 bytes).
  No fake version or feature claims were added; the rebuild only re-uses what the source states.
- **Pre-existing unverified marketing claims kept from the source homepage:** the "4.9 / 5 Rating"
  badge and "trusted by over 50,000+ creators" CTA line. They were in the source design and were
  left untouched — flagging here because they are not backed by anything in the GSC data.
- **`sw.js` warning:** the source contains a service-worker file that imports a third-party script
  from `5gvci.com` (an ad-network pattern). Nothing in the site registers it, so it is inert as
  shipped, but it was copied over unchanged. **Recommendation: delete `sw.js` before deploying** —
  it has no legitimate role on this site.
- **llms.txt "(Build 2026.10)"** label kept verbatim from source (a build label in a text file, not
  a schema freshness field).
- The GSC export itself notes anonymised queries: listed queries sum to 794 of 1,300 clicks, so
  keyword targeting is based on the visible majority, not the full query set.
