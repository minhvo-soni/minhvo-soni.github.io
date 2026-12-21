# CLAUDE.md

This file provides guidance to AI coding agents when working with code in this repository.

## Project Overview

**Soni — Image & Motion** (`minhvo-soni.github.io`) is the v2 editorial portfolio of **Võ Quang Minh (Soni)** — an independent photographer and filmmaker based in Lâm Đồng, Vietnam, specializing in Event, Hospitality, F&B, Portrait, and Behind the Scenes.

- **Stack:** Pure static HTML, CSS, and vanilla JavaScript — **no build step, no framework, no `package.json`**.
- **Runtime dependency:** GSAP `3.12.7` loaded via jsDelivr CDN (`defer`) and Google Fonts (`Fraunces` + `Be Vietnam Pro`).
- **Hosting:** GitHub Pages (root directory published directly; `netlify.toml` and `_headers` are also kept for optional Netlify/Cloudflare mirrors).

## Working Rule

Always follow `.agents/AGENTS.md`: before planning or making any change to layout, features, or visual design, propose **2–3 distinct options** with pros and cons and wait for user approval.

## Repository Structure

```text
.
├── index.html                  # Complete markup, structured data (JSON-LD), gallery/reel datasets & JS
├── styles.css                  # Dual-theme design tokens, layouts, overlays, responsive rules
├── 404.html                    # Minimal Light-mode 404 page matching v2 editorial identity
├── manifest.json               # PWA manifest (Pure White theme, Logo 1A icons, og-preview.png)
├── sitemap.xml                 # Image sitemap referencing og-preview.png & curated .webp works
├── robots.txt                  # Crawl directives + Sitemap URL
├── og-preview.png              # 1200×630 Pure White Open Graph preview
├── favicon.ico / .svg / -32x32.png / apple-touch-icon.png  # Logo 1A icon suite (?v=2 cache-busted)
├── DESIGN.md                   # v2 Design System specification (tokens, typography, components)
├── CLAUDE.md                   # This guide
├── netlify.toml / _headers     # Optional static host cache/security headers
├── .agents/AGENTS.md           # Agent workflow rules
└── assets/
    ├── CV-SoniVQM.pdf          # Password-gated CV opened via #cvModal
    ├── lounge_1.mp4 / lounge_poster.jpg
    ├── about/                  # Portrait photos & bts/ clips used in the 11-item draggable collage
    ├── brand/                  # Official Logo 1A SVGs (soni-mark-dark.svg, soni-mark-light.svg)
    ├── gallery/                # 9 photo projects (.webp + 1 .mp4) & 9 social reels (.mp4 + posters)
    └── icons/                  # PWA icons (icon-192.png, icon-512.png)
```

## Running Locally

Always preview via a local HTTP server — **never open `index.html` directly via `file:///`** (browsers block video autoplay, fonts/CORS, and relative root links).

```bash
# Node
npx serve . --listen 5000

# or Python
python3 -m http.server 5000
```

Then open `http://localhost:5000`.

## Architecture of `index.html` & `styles.css`

### Dual-Theme System
- Default theme is **Pure Editorial Light** (`<body class="theme-light">` — `#ffffff` background, `#111111` ink).
- **Dark Mode** (`:root` fallback when `.theme-light` is removed — `#070707` background, `#f5f5f4` ink).
- Toggled via `#themeToggleBtn` (**Solar Eclipse Morph** icon-only button), which updates `<meta id="metaThemeColor">` and replays header/hero SVG motion.

### DOM Section Order
1. **`#introLayer`** — Fullscreen Opening Intro (Seamless 1:1 SVG Morph of `"Soni"` from center screen directly onto `#heroLogoBox`, then reveals header, hero, and showcase). Respects `prefers-reduced-motion: reduce`.
2. **`#siteHeader`** — Fixed 72px frosted glass header:
   - Top-left **Logo 1A** (`#navLogoBtn`) with GSAP stroke-draw animation (`playNavLogo()`).
   - Right actions: Solar Eclipse toggle (`#themeToggleBtn`), `Xem CV` pill (hidden below `520px`, accessible in menu), and `Menu` button (`#menuBtn`) opening `#fsMenu`.
3. **`#top` (Hero)** — `IMAGE [Logo 1A] MOTION` eyebrow, interactive pure-vector `"Soni"` wordmark (`#heroLogoBox` — click to replay, auto-replays on scroll-back via `IntersectionObserver`), 5 icon-only contact links (Facebook, Instagram, Behance, Email, Phone), and animated vertical scroll line.
4. **`#showcase` (Section 01 — Photo | Reel)** — Horizontal 2-panel swipe track (`#swipeViewport` / `#swipeTrack`):
   - Supports tab clicks (`switchMode(0 | 1)`), mouse drag, touch swipe, and horizontal trackpad wheel.
   - `syncSwipeHeight()` smoothly adjusts viewport height to match the active panel (Photo and Reel have independent heights).
   - Pagination via `#bentoPager` (`PHOTO_PER_PAGE = 12`, `REEL_PER_PAGE = 9`) and `Tất cả` button (`openArchive()`).
   - **Photo Panel (`#photoGrid`)**: 12-column Architectural Bento Grid (`4px` gap), rendered from `PHOTO_TOPICS` (**9 projects, 141 curated items**). Clicking a topic opens `#albumOverlay`.
   - **Reel Panel (`#reelGrid`)**: Independent fixed-height Compact Bento (`12-col`, `grid-template-rows: 1.12fr 1.12fr 1fr`, `4px` gap), rendered from `REELS` (**9 reels**). Hover plays muted preview; click opens `#zoomOverlay`.
5. **`#about` (Section 02 — About)** — Two-column grid (`1.38fr 1fr`, stacks at `900px`):
   - Left: **11-item draggable BTS collage** (`#btsStage`, pointer-capture dragging, hover video playback, `↻ Xếp lại gọn` reset button `resetBTSCards()`).
   - Right: **Swiss Editorial Spec Bio** (name, bio, 3-row spec table, `Xem CV ↗` button).
   - Bottom full-span: **2 Side-by-Side Business Cards** (Dark `#141414` + Light `#F6F5F1`, `90/54` aspect ratio, multi-layer studio shadow).
6. **`#contact` & `<footer>`** — Minimal contact strip with pill links (`tel`, `mailto`, Instagram, Behance) and uppercase footer.
7. **Overlays & Modals:**
   - `#albumOverlay` (**Quiet Exhibition Sheet**): Bottom-anchored 94vh sheet with sticky title bar and orientation-aware 2-column dense grid (`is-opening` spans 2 cols, JS checks `naturalWidth / naturalHeight >= 1.12` for `is-landscape` vs `is-portrait`, revealed via `IntersectionObserver`).
   - `#archiveOverlay`: Full archive grid for all Photo topics (3 cols) or all Reels (4 cols).
   - `#zoomOverlay`: Dark single-layer Reel video lightbox with counter, prev/next buttons, and `Escape` / `ArrowLeft` / `ArrowRight` keyboard controls.
   - `#cvModal`: Dual-theme password modal opening `./assets/CV-SoniVQM.pdf` in a new tab on success (shakes card via GSAP on wrong password).

### Current Data Inventory (`index.html`)
- **`PHOTO_TOPICS` (9 projects, 141 items):**
  1. `Chăm Hoa MV` (26 items)
  2. `Silhouette & Silence` (12 items)
  3. `Hotel Atmosphere` (8 items)
  4. `Drinkery` (21 items)
  5. `Symphony of Lights` (12 items)
  6. `Waiting For You MV` (33 items)
  7. `Velvet Hour` (5 items — 4 `.webp` + 1 `.mp4`)
  8. `Concept Menu` (11 items)
  9. `Gem Center Weddings` (13 items)
- **`REELS` (9 items):** MONO (1), Golden Lounge (3), Golden Sun (3), La Maritza (2).

### Analytics (GA4 — `G-JGN1T44LS8`)
Custom events tracked in `index.html`:
- `open_gallery` (`{ gallery_name }`)
- `click_cv_button`
- `view_cv_success`

## Common Tasks & Conventions

### Adding a Photo Project
1. Place optimized `.webp` images in `assets/gallery/<project-slug>/` (avoid Vietnamese diacritics and spaces in new filenames; if present, URL-encode paths in JS).
2. Add an entry to `PHOTO_TOPICS` in `index.html`:
   ```js
   {
     name: "Project Title",
     cover: "./assets/gallery/<slug>/<cover>.webp",
     photos: ["./assets/gallery/<slug>/<cover>.webp", ...]
   }
   ```
3. Note: Desktop Bento spans are explicitly defined for `.t0` through `.t11` in `styles.css` (`PHOTO_PER_PAGE = 12`). Beyond 12 topics, `#bentoPager` automatically activates.
4. Update the `PHOTO_TOPICS` count comment and add a representative cover `<image:image>` entry to `sitemap.xml`.

### Adding a Reel
1. Add `.mp4` (and optional `.webp` poster) under `assets/gallery/<brand>/`.
2. Add an entry to `REELS` in `index.html`:
   ```js
   { brand: "Brand Name", title: "Reel Title", poster: "./assets/...", src: "./assets/..." }
   ```
3. Desktop compact grid defines `.r0`–`.r8` (`REEL_PER_PAGE = 9`). Beyond 9 reels, `#bentoPager` automatically paginates.

### Typography & Vietnamese Text
- **Only 2 font families are used:** `Fraunces` (editorial serif display/headings, `font-weight: 300`, `SOFT 100`) and `Be Vietnam Pro` (all UI, body copy, Vietnamese diacritics, labels).
- Do not introduce additional fonts or Tailwind CDN.

### Security & Cleanliness
- Keep CV strictly as `assets/CV-SoniVQM.pdf` gated behind `#cvModal`; never commit an unencrypted HTML CV version into public `assets/`.
- Keep `DESIGN.md` and `sitemap.xml` synchronized whenever design tokens or featured collections change.
