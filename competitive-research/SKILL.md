---
description: Run a full competitive research sprint. Discovers competitors, downloads App Store screenshots, generates per-competitor analysis reports, a competitive landscape summary, and an interactive HTML comparison website — all without manual steps.
argument-hint: "<product category> [--competitors \"App A, App B, App C\"]"
allowed-tools: [Read, Write, Bash, WebSearch, WebFetch]
model: claude-sonnet-4-6
---

You are running a full competitive research sprint for: **$ARGUMENTS**

Execute all six phases below in order. Do not pause for confirmation between phases. Print a brief status line before each phase starts (e.g., "── Phase 1: Setup & Discovery ──"). Print a final summary when all phases are done.

---

## Phase 1 — Setup & Competitor Discovery

**Parse arguments:**
- Extract the product category name from `$ARGUMENTS` (everything before any `--competitors` flag)
- If `--competitors "App A, App B, App C"` is present, parse the quoted list as the competitor set
- Create `CATEGORY_SLUG`: lowercase the category, replace spaces and special chars with `-`, strip leading/trailing dashes
  - Example: `"pool billiards apps"` → `pool-billiards-apps`
  - Example: `"chess apps"` → `chess-apps`
- Set `OUTPUT_DIR` = `research/CATEGORY_SLUG/`
- Create the directory: `research/CATEGORY_SLUG/` and `research/CATEGORY_SLUG/screenshots/`

**If no `--competitors` flag was provided:**
Use WebSearch to discover 4–6 competitors spanning:
- The incumbent (largest user base or longest established)
- A quality/design benchmark (highest-rated or most polished)
- A budget or free option
- 1–2 adjacent tools (different approach, overlapping user need)

Search queries to use:
- `"best [category] apps 2025"`
- `"top [category] iOS apps"`
- `"[category] app review site:reddit.com"`

Internally confirm the final competitor list and proceed. Do not ask the user to confirm.

---

## Phase 2 — Deep Research Per Competitor (run sequentially, one at a time)

For each competitor, collect all of the following. Store it internally — it will be used in Phases 3, 4, 5, and 6.

### iTunes Search API (no key required)

Run a WebFetch to:
```
https://itunes.apple.com/search?term=[URL-encoded-app-name]&entity=software&limit=5&country=us
```

Extract from the first matching result:
- `trackId` — the App Store numeric ID
- `trackName` — exact app name as Apple has it
- `averageUserRating` — e.g., 4.6
- `userRatingCount` — e.g., 248
- `screenshotUrls[]` — array of iPhone screenshot URLs
- `ipadScreenshotUrls[]` — array of iPad screenshot URLs
- `artworkUrl512` — the app icon URL (512×512)
- `price` — numeric price
- `formattedPrice` — e.g., "Free" or "$2.99"
- `sellerName` — developer name
- `currentVersionReleaseDate` — ISO date string
- `trackViewUrl` — the App Store page URL (strip `?uo=4` suffix when using it)

**If the search returns no matching result:** retry with a shortened version of the name (first word only). If still nothing, mark competitor as "Not on App Store" and skip screenshot download. For competitors "Not on App Store", use WebSearch to find the Google Play URL (`https://play.google.com/store/apps/details?id=[bundle-id]`) and store it as the fallback store URL.

**Fallback:** If you discovered a known App Store numeric ID via WebSearch, use the lookup endpoint instead:
```
https://itunes.apple.com/lookup?id=[numeric-id]&country=us
```

### Web Research (use WebSearch per competitor)

Run these searches and synthesize findings:
- `"[app name] review"`
- `"[app name] features"`
- `"[app name] site:reddit.com"`
- `"[app name] complaints OR problems"`
- `"[app name] pricing"`

From the results, collect:
- **3–5 things users love** — with citation (Reddit post, review, forum)
- **3–5 user frustrations** — with citation
- **Core feature list** with specifics (not just category labels like "drawing tools" — say what kind)
- **Design impression** — color palette, UI style, overall polish level
- **Design Quality Score** — rate 1–10 based on screenshot quality, UI modernity, visual polish

---

## Phase 3 — Screenshot Download

Write a Python script to `/tmp/download_screenshots_[CATEGORY_SLUG].py`.

The script must:
1. Use all `screenshotUrls` and `ipadScreenshotUrls` collected in Phase 2 — embed them directly as Python lists (no new API calls)
2. For each URL, attempt hi-res substitution first:
   - `.replace("392x696bb", "1284x2778bb")` for iPhone
   - `.replace("552x414bb", "2048x1536bb")` for iPad
3. Fall back to original URL if hi-res request fails (non-200 or exception)
4. Name files exactly:
   - iPhone: `[AppName]-iphone-01.jpg`, `[AppName]-iphone-02.jpg`, etc.
   - iPad: `[AppName]-ipad-01.jpg`, `[AppName]-ipad-02.jpg`, etc.
   - Icon: `[AppName]-icon.png` (download from `artworkUrl512`)
5. Save to: `research/[CATEGORY_SLUG]/screenshots/[AppName]/`
6. Rate limit: `time.sleep(0.2)` between every download
7. Use `requests` with `User-Agent: Mozilla/5.0` header and 15-second timeout
8. Print progress: `✅ filename (NNkb)` or `❌ filename — error message`
9. Skip competitors marked "Not on App Store" or with empty screenshot arrays
10. Use absolute path for `OUTPUT_BASE` based on the current working directory

After writing the script, run it via Bash:
```bash
python3 /tmp/download_screenshots_[CATEGORY_SLUG].py
```

Wait for it to complete and report the result.

---

## Phase 4 — Markdown Reports (one file per competitor)

Write `research/[CATEGORY_SLUG]/[competitor-slug]-analysis.md` for each competitor.

The `competitor-slug` is the competitor name lowercased with spaces replaced by dashes (e.g., `chess-titans` → `chess-titans`).

Use this exact template for each file — fill every section with real researched data (no placeholder text):

```markdown
# [App Name] — Competitive Analysis

**App:** [exact trackName from iTunes]
**Platform:** [iOS / Android / Web — list all]
**Developer:** [sellerName + any context found in research]
**App Store Rating:** [X.X/5 ([N] ratings)] — or "Not on App Store"
**Pricing:** [formattedPrice + pricing model description]
**Last Updated:** [currentVersionReleaseDate formatted as Month YYYY]

---

## What It Is

[2–3 sentences describing the app's core purpose and value proposition. Not a feature list — the "what and why" in plain language.]

---

## Core Features

- [Feature 1 with specifics]
- [Feature 2 with specifics]
- [Feature 3 with specifics]
[Continue for all significant features]

---

## What Users Love

- **[Thing 1]** — [evidence or quote, cite source]
- **[Thing 2]** — [evidence or quote, cite source]
- **[Thing 3]** — [evidence or quote, cite source]
[3–5 items minimum]

---

## What Frustrates Users

- **[Frustration 1]** — [evidence or quote, cite source]
- **[Frustration 2]** — [evidence or quote, cite source]
- **[Frustration 3]** — [evidence or quote, cite source]
[3–5 items minimum]

---

## Visual Design

**Design Quality Score: [X]/10**

[One paragraph describing the visual language: color palette, typography choices, UI density, overall feel. Base this on screenshots and any design observations from web research.]

| Design Element | Observation |
|---|---|
| **Color palette** | [colors and mood] |
| **Typography** | [font style, weight, size choices] |
| **UI chrome** | [navigation, toolbars, menus] |
| **Animation / polish** | [micro-interactions, transitions, or lack thereof] |
| **Overall feel** | [single adjective or phrase] |

---

## Screenshots

[If downloaded: "See: `screenshots/[AppName]/`"]
[If not on App Store: "Not on App Store — no screenshots available"]
[If empty array: "No App Store screenshots available for this app"]

---

## [App Name] vs. [Product Category]

| [App Name] Limitation | Opportunity for [Product Category] |
|---|---|
| [Real gap found in research] | [Specific opportunity] |
| [Real gap 2] | [Opportunity 2] |
[Only genuine gaps — do not pad with obvious points]

---

## What to Learn From [App Name]

**Borrow:**
- [UX pattern, design element, or workflow worth adopting — be specific]
- [Another item if applicable]

**Don't underestimate:**
- [Risk this competitor represents, or strength that's hard to beat]

---

## Strategic Summary

[3–4 sentences. Distill the single most important strategic insight about this competitor. Why does it matter? What does it mean for the product being researched? Be opinionated.]

---

## Sources

1. [Source title](URL)
2. [Source title](URL)
[All URLs consulted, numbered]

*Researched: [YYYY-MM-DD — use today's date]*
```

---

## Phase 5 — Competitive Landscape Summary

Write `research/[CATEGORY_SLUG]/competitive-landscape.md`.

Use this structure (fill every section with real synthesized data):

```markdown
# [Product Category] — Competitive Landscape

*Last updated: [YYYY-MM-DD]*

---

## The Gap

**[One bold sentence stating the single most important unmet need in this market.]** [1–2 sentences of supporting context.]

---

## Market Map

### Direct Competitors

| | [Competitor A] | [Competitor B] | [Competitor C] |
|---|---|---|---|
| **Platform** | | | |
| **Pricing** | | | |
| **[Key feature]** | | | |
| **[Key feature]** | | | |
| **[Key feature]** | | | |
| **Mobile UX** | | | |
| **Last updated** | | | |
| **Community** | | | |

### Adjacent Competitors

| | [Competitor D] | [Competitor E] |
|---|---|---|
| **Platform** | | |
| **Pricing** | | |
| **Approach** | | |
| **[Key differentiator]** | | |
| **Target user** | | |

---

## What Each Competitor Does Best

| Competitor | Strength to respect |
|---|---|
| **[Name]** | [One crisp sentence] |
[All competitors]

---

## Universal Weaknesses Across All Competitors

| Gap | How [Product Category] Solves It |
|---|---|
| **[Gap 1]** | [Solution] |
| **[Gap 2]** | [Solution] |
[All genuine cross-cutting gaps]

---

## Competitive Position

### What the ideal product is
> **"[Positioning statement in quotes]"**

### What it is NOT
- Not [thing competitor A does]
- Not [thing competitor B does]
[One line per competitor being differentiated from]

### The core workflow no one else solves
1. [Step 1]
2. [Step 2]
[Full user journey that defines the differentiated value]

### Competitive advantages
1. **[Advantage 1]** — [brief explanation]
2. **[Advantage 2]** — [brief explanation]
3. **[Advantage 3]** — [brief explanation]

---

## UX Patterns Worth Borrowing

| Pattern | From | Notes |
|---|---|---|
| [Pattern] | [Competitor] | [How to use it] |
[All worthy patterns found in research]

---

## Pricing Landscape

| Competitor | Model | Price |
|---|---|---|
| [Name] | [Free / Freemium / Subscription / One-time] | [Price] |
[All competitors]

**Implication:** [2–3 sentences on what the pricing landscape means for positioning a new entrant.]

---

## Key Technical Findings

[Any CV, AI, on-device processing, API, or technical limitations discovered in research. If none are relevant, omit this section.]

---

## Detailed Analysis Files

- [[Competitor A]](./ [competitor-a-slug]-analysis.md)
- [[Competitor B]](./ [competitor-b-slug]-analysis.md)
[All competitors, relative links]

---

*This document summarizes research across [N] competitors. See individual files for full details.*
```

---

## Phase 6 — HTML Dashboard

Write `research/[CATEGORY_SLUG]/index.html` as a fully self-contained single file. No external data files. CDN links for fonts are acceptable. All JSON data must be embedded inline in JavaScript.

### CSS Design System

Use these exact CSS custom properties and global rules:
```css
:root {
  --bg: #0a0c12;
  --surface: #141720;
  --surface-raised: #1a1e2b;
  --border: #242840;
  --text: #e2e6f0;
  --text-secondary: #9299b0;
  --text-muted: #5c6280;
  --accent: #4f8cff;
  --accent-dim: rgba(79,140,255,0.12);
  --green: #34d399;
  --green-dim: rgba(52,211,153,0.10);
  --red: #f87171;
  --red-dim: rgba(248,113,113,0.10);
  --yellow: #fbbf24;
  --yellow-dim: rgba(251,191,36,0.10);
  --purple: #a78bfa;
  --radius: 10px;
  --radius-lg: 16px;
  --shadow: 0 4px 16px rgba(0,0,0,0.5);
  --transition: 0.15s ease;
}

/* Consistent section spacing — do NOT add section + section { padding-top: 0 } */
section { padding: 5rem 0; }
```

### Required Sections (in order)

**1. Sticky Nav**
- Fixed to top of viewport
- Left: logo/product name text
- Right: anchor links to each major section
- Blur backdrop: `backdrop-filter: blur(12px); background: rgba(10,12,18,0.85)`
- Add class `scrolled` (box-shadow) when page scrolled past 50px — via JS

**2. Hero**
- Category title as `<h1>`
- Subtitle: "[N] competitors · [date]"
- Key-finding badge: green pill with subtle pulse animation
- Fade-in-up CSS animation on page load, staggered: h1 at 0s, subtitle at 0.1s, badge at 0.2s

**3. Competitor Cards Grid**
- CSS Grid: `repeat(auto-fill, minmax(220px, 1fr))`
- Each card contains:
  - App icon `<img class="app-icon">` — `src="screenshots/[AppName]/[AppName]-icon.png"`, `onerror` fires canvas fallback
  - Category badge pill: "Direct" (accent color) or "Adjacent" (yellow)
  - App name as heading
  - Metadata rows: Platform, Price, Rating, Status
  - Design score badge if applicable
- Each card is wrapped in `<a class="card" href="[store-url]" target="_blank" rel="noopener noreferrer">` — iOS App Store URL (`trackViewUrl`, strip `?uo=4`) first; fall back to Google Play URL if no iOS app; omit `<a>` wrapper (keep plain `<div class="card">`) if no store URL found
- `.card` CSS must include `text-decoration: none; display: block; color: inherit;` to prevent default link styles
- Hover: `border-color: var(--accent)`, `transform: translateY(-2px)`, shadow increase — CSS transitions only, no JS

**4. Feature Comparison Matrix**
- Sticky first column: `position: sticky; left: 0; background: var(--surface);`
- Sticky header row: `position: sticky; top: [nav-height]px`
- Color-coded cells: `.yes` = green text + green-dim background, `.no` = red text + red-dim background, `.partial` = yellow text + yellow-dim background
- Alternating row backgrounds
- Wrapped in horizontal scroll container

**5. Screenshot Galleries**
- One block per competitor
- Horizontally scrollable strip: `display: flex; overflow-x: auto; gap: 0.5rem`
- Thumbnails: `height: 200px; width: auto; flex-shrink: 0; cursor: pointer`
- Thin custom scrollbar: `scrollbar-width: thin; scrollbar-color: var(--border) transparent`
- Click thumbnail → opens lightbox
- Image paths: `screenshots/[AppName]/[AppName]-iphone-01.jpg` etc. (relative, matching Phase 3 output exactly)

**6. Lightbox**
- Fixed overlay covering full viewport
- Centered `<img>` with `max-width: 90vw; max-height: 90vh`
- Fade-in transition
- Caption bar at bottom showing alt text
- Close: click overlay or press ESC
- Navigate: left/right arrow buttons + keyboard arrow keys
- Tracks current gallery and index for prev/next

**7. Competitor Deep-Dives**
- One collapsible section per competitor
- Click header → toggle `.open` class on parent; close all others first (accordion behavior)
- `max-height` CSS transition: `0 → 4000px` with `cubic-bezier(0.4, 0, 0.2, 1)`
- Chevron icon (▼) rotates 180° when open
- Section body contains: what it is, what users love (list), what frustrates them (list), key insight callout box, mini comparison table

**8. Strategic Position**
- Card style: `border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 3rem;` — no background fill
- Positioning statement as `<blockquote>` with left accent border
- Core workflow as horizontal pill strip (flex, wrap on mobile)
- Competitive advantages as bulleted list with green accent bullets
- "What we are NOT" list in `var(--text-muted)` color

**9. UX Patterns Table**
- 3 columns: Pattern | Source | Notes
- Source column in `var(--purple)` accent color

**10. Footer**
- Category name · date · "Internal Reference — Not for Distribution"
- Centered, muted text, border-top

### JavaScript (single `<script>` block at bottom of `<body>`)

Include all of the following functions:

```javascript
// 1. Scroll → add 'scrolled' class to nav
window.addEventListener('scroll', () => {
  document.querySelector('nav').classList.toggle('scrolled', window.scrollY > 50);
});

// 2. Accordion for competitor deep-dives
// Click .detail-header → toggle .open on parent .competitor-detail
// Close all other .competitor-detail elements first

// 3. Lightbox
// - openLightbox(imgEl, galleryEl, index)
//   Sets lightbox img src and caption, stores current gallery imgs array and index, shows lightbox
// - closeLightbox()
//   Hides lightbox
// - navigateLightbox(direction) — direction is +1 or -1
//   Wraps around at ends of gallery
// - Keydown: ESC → closeLightbox(), ArrowLeft → navigateLightbox(-1), ArrowRight → navigateLightbox(1)

// 4. App icon onerror fallback
// If .app-icon fails to load:
//   Create a <canvas> element
//   Draw a rounded rectangle in a color derived from the app name (hash the name to pick from a palette)
//   Draw the first letter of the app name centered in white
//   Replace the <img> with the canvas
```

Wire up screenshot thumbnails like this (each `<img>` in a gallery):
```html
<img src="screenshots/AppName/AppName-iphone-01.jpg"
     alt="AppName screenshot 1"
     onclick="openLightbox(this, this.closest('.screenshot-gallery'), 0)">
```

### Important HTML Details

- `<html lang="en">`
- `<meta charset="UTF-8">`
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- `<title>[Category] — Competitive Research</title>`
- All CSS in a single `<style>` block in `<head>`
- All JS in a single `<script>` block at end of `<body>`
- No external JS libraries (vanilla JS only)
- No external CSS files
- Font: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif`

---

## Final Output

After all phases complete, print:

```
══════════════════════════════════════════
  Competitive Research Complete
══════════════════════════════════════════

📁 Output: research/[CATEGORY_SLUG]/

Files created:
  ✅ competitive-landscape.md
  ✅ [competitor-1-slug]-analysis.md
  ✅ [competitor-2-slug]-analysis.md
  [one line per competitor]
  ✅ index.html
  📸 screenshots/ ([N] images downloaded)

Open the site:
  open research/[CATEGORY_SLUG]/index.html
══════════════════════════════════════════
```
