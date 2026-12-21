---
version: "2.0"
name: "Soni — Image & Motion"
description: >
  Editorial portfolio design system for Võ Quang Minh (Soni) — Photographer &
  Filmmaker based in Lâm Đồng, Vietnam. Pure Editorial Light (default) paired
  with a deep obsidian Dark mode, minimalist monochrome palette, Logo 1A geometry,
  and two curated typefaces (Fraunces + Be Vietnam Pro).

themes:
  light_default:
    selector: "body.theme-light"
    bg: "#ffffff"
    surface: "#f2f1ed"
    fg: "#111111"
    muted: "rgba(17, 17, 17, 0.56)"
    faint: "rgba(17, 17, 17, 0.12)"
    header-bg: "rgba(255, 255, 255, 0.9)"
    overlay-bg: "rgba(255, 255, 255, 0.98)"
    toggle-bg: "rgba(17, 17, 17, 0.05)"
    card-bg: "#ffffff"
  dark:
    selector: ":root"
    bg: "#070707"
    surface: "#111111"
    fg: "#f5f5f4"
    muted: "rgba(245, 245, 244, 0.54)"
    faint: "rgba(245, 245, 244, 0.14)"
    header-bg: "rgba(7, 7, 7, 0.86)"
    overlay-bg: "rgba(7, 7, 7, 0.97)"
    toggle-bg: "rgba(255, 255, 255, 0.06)"
    card-bg: "#121212"
  fixed_surfaces:
    business-card-dark-bg: "#141414"
    business-card-dark-fg: "#F5F4F0"
    business-card-light-bg: "#F6F5F1"
    business-card-light-fg: "#111111"
    reel-card-bg: "#0d0d0d"
    backdrop-scrim: "rgba(5, 5, 5, 0.72)"
    zoom-overlay-bg: "rgba(5, 5, 5, 0.97)"
    error: "#dc2626"

typography:
  wordmark:
    fontFamily: "Fraunces, serif"
    fontWeight: 300
    fontVariationSettings: '"SOFT" 100, "WONK" 1, "opsz" 144'
    letterSpacing: "-0.04em"
  display_heading:
    fontFamily: "Fraunces, serif"
    fontWeight: 300
    fontVariationSettings: '"SOFT" 100'
    letterSpacing: "-0.02em"
  body:
    fontFamily: '"Be Vietnam Pro", system-ui, -apple-system, sans-serif'
    fontSize: "16px"
    fontWeight: 300
    lineHeight: 1.5
  micro_label:
    fontFamily: '"Be Vietnam Pro", system-ui, sans-serif'
    fontSize: "10px–11px"
    fontWeight: 500
    letterSpacing: "0.14em–0.32em"
    textTransform: uppercase

radii:
  media_tile: "0px"
  business_card: "4px"
  input: "10px"
  modal_card: "16px"
  sheet_top: "20px 20px 0 0"
  pill_circle: "9999px / 50%"

motion:
  engine: "GSAP 3.12.7 + CSS cubic-bezier(0.22, 1, 0.36, 1)"
  reduced_motion: "Honored in CSS (@media prefers-reduced-motion: reduce) and JS"
---

# Soni — Image & Motion · Design System (v2)

## 1. Design Philosophy

- **Quiet Editorial Monochrome:** No decorative accent color — photography and filmmaking carry all color and emotion. Contrast is built strictly from pure ink (`#111111` / `#f5f5f4`), clean paper/obsidian surfaces (`#ffffff` / `#070707`), and hairline borders (`var(--faint)`).
- **Light-First Dual Theme:** Opens in Pure Editorial Light (`body.theme-light`), switchable to Dark mode via the icon-only **Solar Eclipse Morph** toggle in the header.
- **Crisp Architectural Grids:** Gallery and Reel Bento tiles use `0px` border radius and a tight `4px` gap to mimic curated gallery contact sheets. Interactive buttons and pills use `9999px` full-round geometry to stay visually distinct from media.

---

## 2. Brand Mark — Logo 1A

Official vector assets live in `assets/brand/soni-mark-dark.svg` and `assets/brand/soni-mark-light.svg` (plus favicon/PWA exports at root and `assets/icons/`).

```svg
<svg viewBox="0 0 44 44" fill="none">
  <path d="M 33.5 14.5 A 12 12 0 1 0 13.5 24.5" stroke="currentColor" stroke-width="3.8" stroke-linecap="round" />
  <path d="M 10.5 29.5 A 12 12 0 1 0 30.5 19.5" stroke="currentColor" stroke-width="3.8" stroke-linecap="round" />
  <circle cx="22" cy="22" r="2.58" fill="currentColor" />
</svg>
```

- Used in: top-left header (`34×34px` inside `44×44px` hit target), Hero eyebrow separator (`17×17px`, rotates `180deg` on hover), Business Cards (`24px` dark / `28px` light), `404.html`, and favicons/PWA icons.

---

## 3. Color Tokens

Defined in `styles.css`:

| CSS Variable | Light Default (`body.theme-light`) | Dark (`:root`) | Usage |
| :--- | :--- | :--- | :--- |
| `--bg` | `#ffffff` | `#070707` | Page & sheet background |
| `--surface` | `#f2f1ed` | `#111111` | Media placeholders, subtle fills, inputs |
| `--fg` | `#111111` | `#f5f5f4` | Primary text, strokes, active borders |
| `--muted` | `rgba(17, 17, 17, 0.56)` | `rgba(245, 245, 244, 0.54)` | Secondary labels, inactive tabs, captions |
| `--faint` | `rgba(17, 17, 17, 0.12)` | `rgba(245, 245, 244, 0.14)` | Hairline `1px` borders, dividers |
| `--header-bg` | `rgba(255, 255, 255, 0.9)` | `rgba(7, 7, 7, 0.86)` | Sticky frosted header & sheet bar |
| `--overlay-bg` | `rgba(255, 255, 255, 0.98)` | `rgba(7, 7, 7, 0.97)` | Fullscreen navigation menu |
| `--toggle-bg` | `rgba(17, 17, 17, 0.05)` | `rgba(255, 255, 255, 0.06)` | Subtle pill/icon hover background |
| `--card-bg` | `#ffffff` | `#121212` | Modal card surfaces (`#cvModal`) |

---

## 4. Typography Scale

Strictly **2 font families** loaded from Google Fonts:

1. **`Fraunces`** (Soft Editorial Serif — `weight: 300`, `SOFT 100`):
   - Hero/Intro SVG wordmark `"Soni"`: `138px` in `viewBox="0 0 380 176"`, `WONK 1`, `opsz 144`, `letter-spacing: -0.04em`.
   - Fullscreen Menu links: `clamp(2rem, 5vw, 3.4rem)`.
   - Bio Name `h2`: `clamp(2.1rem, 3.6vw, 2.95rem)` + italic alias `clamp(1.35rem, 2.2vw, 1.75rem)`.
   - Showcase Mode Tabs (`Photo` / `Reel`): `clamp(1.75rem, 3.2vw, 2.35rem)`.
   - Contact Heading `h3`: `clamp(1.65rem, 3vw, 2.3rem)`.
   - Exhibition Sheet Title: `clamp(1.35rem, 2.5vw, 1.95rem)`.
   - CV Modal Title: `1.55rem`.
2. **`Be Vietnam Pro`** (Primary Vietnamese Sans — `weights: 300, 400, 500, 600`):
   - Bio paragraph: `15.5px`, weight `300`, `line-height: 1.78`, `max-width: 44ch`.
   - Swiss spec values: `13.5px`, weight `400`.
   - Contact pills: `13px`.
   - Uppercase micro-labels (`Menu`, `Xem CV`, `Tất cả`, `IMAGE / MOTION`, `swiss-k`, footer): `10px–11px`, weight `400–500`, `letter-spacing: 0.14em–0.32em`.

---

## 5. Key Components & Layouts

### 5.1 Header (`.site-header`)
- Height `72px`, horizontal padding `clamp(20px, 4vw, 48px)`, `backdrop-filter: blur(16px)`, bottom hairline `1px solid var(--faint)`.
- **Solar Eclipse Toggle (`.eclipse-toggle`)**: `42×42px` circle; sun rays rotate/collapse and eclipse bite slides in to form a crescent moon when switching to dark mode.
- **CV Pill (`.header-cv`)**: Hidden at `≤ 520px` (remains available in `#fsMenu` and `#about`).

### 5.2 Opening Intro & Hero (`.intro-layer`, `.hero`)
- Seamless 1:1 morph: vector glyphs `S`, `o`, `n`, `i` draw with stroke rim + soft-wipe fill mask at viewport center, then translate/scale directly onto `#heroLogoBox` (`width: min(88vw, 390px)`) while the curtain fades.
- Hero rhythm (`min-height: 46svh`, `padding: 128px 24px 48px`): Eyebrow (`16px` gap) → `"Soni"` SVG → 5 circular `44×44px` social links (`24px` top margin, `3px` dot separators) → `40px` vertical drop line (`32px` top margin).

### 5.3 Showcase Section (`.showcase-section`, `max-width: 1380px`)
- **Mode Head:** `Photo` / `Reel` tabs with animated `1.5px` underline (`.mode-underline`), optional pager (`.bento-pager`), and `Tất cả` pill (`.archive-btn`).
- **Photo Bento (`.photo-masonry`):** 12-column grid, `grid-auto-rows: clamp(185px, 21vw, 290px)`, `gap: 4px`. Explicit spans `.t0`–`.t11` (`t0` is hero `7×2`). Hover reveals dark gradient scrim, centered `44×44px` `+` glass circle, and bottom title.
- **Reel Compact Bento (`.reel-grid`):** 12-column grid, `grid-template-rows: 1.12fr 1.12fr 1fr`, fixed height `calc(4 * clamp(175px, 20vw, 270px) + 12px)`, `gap: 4px`. Explicit spans `.r0` (`5×2`) through `.r8`. Hover plays video and shows centered `46×46px` `▶` badge + brand/title.

### 5.4 About Section (`.about-section`, `max-width: 1280px`)
- **11-Item BTS Collage (`.bts-stage`):** `aspect-ratio: 11 / 10` (`min-height: 500px`), 11 rotated cards (`.bts-c1`–`.bts-c11`) with soft shadows, draggable via pointer events, plus `↻ Xếp lại gọn` pill.
- **Swiss Editorial Bio (`.about-bio`):** Hairline-bordered `.swiss-list` rows (`112px 1fr`) + `Xem CV ↗` pill.
- **Side-by-Side Business Cards (`.bc-showcase`):** 2-column grid (`90 / 54` aspect ratio, `4px` radius, 3-layer studio elevation shadow). Dark card (`#141414`) displays centered wordmark + corner rails; Light card (`#F6F5F1`) displays lockup + right-aligned contact details.

### 5.5 Overlays & Modals
- **Quiet Exhibition Sheet (`#albumOverlay` / `#archiveOverlay`):** `94vh` bottom sheet (`max-width: 1320px`, `border-radius: 20px 20px 0 0`), sticky frosted header with single `44×44px` rotate-on-hover close button. Album content uses a 2-column dense grid (`.album-orient-grid`, `max-width: 1020px`) with scroll-triggered fade/zoom reveal.
- **Reel Lightbox (`#zoomOverlay`):** Fixed dark canvas (`rgba(5, 5, 5, 0.97)`), `78vh` max media height, `44×44px` circular controls.
- **CV Modal (`#cvModal`):** `min(400px, 100%)` card, `16px` radius, adaptive light/dark tokens, `#dc2626` inline error message, GSAP horizontal shake on wrong password.

---

## 6. Responsive Breakpoints

| Breakpoint | Behavior |
| :--- | :--- |
| `≤ 900px` | `.about-section` stacks to 1 column (`gap: 40px`, `padding: 72px 20px`). |
| `≤ 820px` | Archive Photo & Reel grids collapse to 2 columns. |
| `≤ 760px` | `.bc-showcase` business cards stack to 1 column. |
| `≤ 720px` | Photo Bento becomes 2-col (`170px` rows, `t0` spans `2×2`); Reel Bento becomes 2-col auto height (`9/15` aspect, `r0` spans 2 cols at `9/13`). |
| `≤ 640px` | Exhibition Sheet `.album-orient-grid` collapses to 1 column (`gap: 18px`). |
| `≤ 600px` | `.bts-stage` switches to `aspect-ratio: 4 / 5` (`min-height: 410px`). |
| `≤ 520px` | `.header-cv` hides from top header (still reachable in `#fsMenu` and `#about`). |
| `prefers-reduced-motion: reduce` | Disables intro animation, scroll line animation, solar eclipse transitions, and sheet reveal transitions. |
