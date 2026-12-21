# DESIGN.md — My Portfolio Design System

> Combines the personal brand identity (**a** monogram, `#D7F166` lime / `#0B0B0C` ink palette, `Mona Sans` + `Fira Code`) with a Swiss editorial layout, micro-interaction, and scroll choreography system inspired by Möbius (`https://mobius.framer.website/`).
>
> *Status: Living reference — page structure and optional sections remain flexible and can be refined during implementation.*

---

## 1. Brand Identity & Logo
- **Brand Mark:** Monogram **a** with an angled corner accent.
- **Source Asset:** `assets/logo/Logo.svg`.
- **Variants:**
  - Dark square (`#0B0B0C`) with white glyph (`#FFFFFF`) and lime accent (`#D7F166`).
  - Lime square (`#D7F166`) with dark glyph (`#0B0B0C`) and white accent (`#FFFFFF`).
  - Light square (`#FFFFFF`) with dark glyph (`#0B0B0C`) and lime accent (`#D7F166`).

---

## 2. Color Palette & Surface Philosophy

### Core Brand & Editorial Neutral Scale
| Role | Value | Usage |
| :--- | :--- | :--- |
| Accent / Primary | `#D7F166` | Primary CTAs, highlights, active states, monogram accent |
| Ink / Dark Surface | `#0B0B0C` | Primary text, headings, dark buttons, high-contrast surfaces, dividers |
| Subtle Surface | `#F5F5F5` | Secondary backgrounds, skill/metadata pill tags, form fills, watermark text |
| Pure Surface | `#FFFFFF` | Base canvas, light surfaces, footer blinds, inverted text |
| Body Copy Secondary | `#444444` | Long-form body paragraphs and secondary readable copy |
| Muted / Captions | `#757575` | Section captions, dates, helper descriptions |
| Placeholders / Gridlines | `#999999` | Input placeholders, dashed structural guides, timeline indices, subtle link hover |
| Subtle Dividers | `#EEEEEE` | Hairline horizontal rules between rows, awards, FAQs, and ledger items |
| Scrim Overlay | `rgba(11, 11, 12, 0.5)` | Bottom gradient mask overlay revealed on card hover |

### Surface, Geometry & Blend Mode Rules
- **Flat Editorial Aesthetic:** Zero decorative `box-shadow` or `backdrop-filter` glassmorphism on cards, containers, or surfaces.
  - *Intentional Exception:* Primary CTA pill buttons feature the signature multi-layered iridescent **Hover Rainbow Glow** aura on hover.
- **Sharp vs. Pill Geometry:**
  - `0px` (sharp rectangular corners): media frames, portfolio thumbnails, form inputs, textareas, selects, and timeline bars.
  - `999px` (full pill / circle): CTA buttons, skill tags, segmented toggle tracks/thumbs, circular carousel arrows, and custom cursor badges.
- **Rules & Borders:**
  - `1px solid #EEEEEE` hairline dividers between list rows and sections.
  - `1px dashed #999999` vertical guides for process/timeline columns.
  - `2px solid #0B0B0C` animated bottom underline bars on editorial CTAs and footer links.
- **Blend Modes:**
  - Fixed viewport HUD uses `mix-blend-mode: difference` with `#FFFFFF` text so navigation and clock/copyright invert automatically across light and dark media.
  - Photo-masked odometer numerals use `mix-blend-mode: lighten` layered over background photography.

---

## 3. Typography System

### Font Families
- **Main Font:** `Mona Sans` — display wordmarks, headings, body copy, quotes, UI labels, buttons.
- **Accent Font:** `Fira Code` — skill/metadata pill tags, uppercase nav links, indices (`01–11`, `A /`), timestamps, technical labels, and code snippets.

### Responsive Type Scale
| Style / Role | Font | XL (`>=1600px`) | Desktop (`1200–1599px`) | Tablet (`810–1199px`) | Mobile (`<=809px`) | Weight | Line Height | Letter Spacing |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **H1 / Display / Marquee** | `Mona Sans` | `200px` | `160px` | `120px` | `80px` | `800–900` | `1.0` | `-0.05em` |
| **H2 / Section Heading** | `Mona Sans` | `120px` | `104px` | `80px` | `64px` | `700–900` | `1.0` | `-0.04em` |
| **H3 / Manifesto & Quotes** | `Mona Sans` | `80px` | `64px` | `54px` | `44px` | `700–900` | `1.1–1.2` | `-0.03em` |
| **H4 / Project & Skill Title** | `Mona Sans` | `56px` | `48px` | `44px` | `36px` | `500–700` | `1.2` | `-0.02em` |
| **H5 / Footer Links & Subheads** | `Mona Sans` | `36px` | `32px` | `30px` | `28px` | `700–900` | `1.3` | `-0.01em` |
| **H6 / Card Titles & FAQ** | `Mona Sans` | `28px` | `26px` | `25px` | `24px` | `500–700` | `1.4` | `-0.01em` |
| **Body Large / CTA Label** | `Mona Sans` | `20px` | `20px` | `20px` | `20px` | `500` | `1.6` | `0` |
| **Body Medium** | `Mona Sans` | `16px` | `16px` | `16px` | `16px` | `500` | `1.6` | `0` |
| **Body Small / Captions** | `Mona Sans` | `14px` | `14px` | `14px` | `14px` | `500` | `1.7` | `0` |
| **Micro-Labels / Nav / Tags** | `Fira Code` | `14px` | `14px` | `14px` | `14px` | `700` | `1.0–1.6` | `0.02em` (`uppercase`) |
| **Odometer Masked Numerals** | `Mona Sans` | Fluid / giant | Fluid / giant | Fluid / giant | Fluid / giant | `900` | `0.8` | `-0.03em` |

---

## 4. Layout Grid, Fixed HUD & Flexible Portfolio Blueprint

### Breakpoints & Spacing Rhythm
- **Breakpoints:**
  - Desktop XL: `>= 1600px`
  - Desktop: `1200px – 1599px`
  - Tablet: `810px – 1199.98px`
  - Mobile: `<= 809.98px`
- **Horizontal Page Padding:** `20px` (Desktop) · `15px` (Tablet) · `10px` (Mobile).
- **Vertical Section Top Padding:** `200px` (Desktop) · `160px` (Tablet) · `120px` (Mobile).

### 12-Column Proportional Flex Grid
- **5 / 7 Editorial Split:** `flex: 5 0 0` sticky left column (`position: sticky; top: 0` or offset below navbar) paired with `flex: 7 0 0` scrolling right content column (used for Portfolio, Skills, FAQ/Contact, Metrics).
- **2 / 8 / 2 Centered Editorial Split:** `flex: 2 / 8 / 2` proportions for centered statements, manifesto blocks, and client testimonial headers.

### Fixed Viewport HUD
- Wrapper: `position: fixed; inset: 0 0 auto 0; height: 100vh; z-index: 5; pointer-events: none; mix-blend-mode: difference;` (interactive children restore `pointer-events: auto`).
- **Top Navbar:** `padding: 32px 20px 0` (Desktop) · `27px 15px 0` (Tablet) · `22px 10px 0` (Mobile). `50/50` flex split: monogram/brand on the left, evenly spaced uppercase `Fira Code` nav links (`justify-content: space-between`) on the right.
- **Bottom-Right Live Indicator:** Copyright notice paired with live local city/time readout (e.g., `© 2026` + live clock).

### Flexible Portfolio Blueprint *(Adaptable — final section order TBD)*
- **Hero (`100vh`):** Top-left concise intro paragraph; centered fanned/stacked portfolio preview cards (`~356×445px` / `4:5` ratio); oversized bottom-left wordmark/monogram; bottom-right live HUD slot.
- **Portfolio / Selected Work:** `5/7` sticky-left intro/filter controls alongside scrolling project cards (`0px` sharp frames, hover zoom + bottom scrim, horizontal mask wipe reveal, contextual `→` cursor). Optional opposing dual marquee reel band above/between showcase items.
- **About Me:** Editorial manifesto (`2/8/2` split with indented opening line and word-by-word scroll reveal), optional staggered portrait cards, and optional `100vh` sticky odometer milestone metrics.
- **Skills & Capabilities:** `5/7` sticky-left heading paired with lettered skill blocks (`A /`, `B /`, `C /`, ...) and `#F5F5F5` `999px` `Fira Code` pill tags. Optional `100vh` sticky grayscale-to-color tool/tech logo grid with layered parallax media pass-over.
- **Client Testimonials *(Optional)*:** `2/8/2` offset heading, `52×52px` circular `<` / `>` carousel buttons, sharp `0px` portrait frame, and indented client quote.
- **Footer (`min-height: 100vh`):** Full-height flex container (`justify-content: space-between; padding-top: 200px`), oversized wordmark revealed by vertical white blinds, contact/social/legal link columns with `2px` underline wipe, and bottom credits aligned with the fixed HUD.

---

## 5. Buttons & UI Components (Hybrid Interactive System)

### 5.1 Primary CTA Pill + Hover Rainbow Glow *(Brand Signature)*
Used for the highest-emphasis actions on the page (hero primary action, main contact trigger).
- **Dark Variant:** `#0B0B0C` background, `#FFFFFF` text, `border-radius: 999px`.
- **Lime Accent Variant:** `#D7F166` background, `#0B0B0C` text, `border-radius: 999px`, optional directional arrow icon.
- **Hover Rainbow Glow State:** Multi-layered iridescent/rainbow ambient glow (`::before` / `::after` radial gradient with `filter: blur(...)` and/or layered `box-shadow`) blooms behind the pill button on hover, elevating contrast on dark, light, or frosted surfaces.

### 5.2 Morphing Pill Button *(Möbius Pattern)*
Used for secondary and section-level CTAs (e.g., *All Projects*, *About Me*, *Get in Touch*).
- **Rest State:** Full `#0B0B0C` pill (`border-radius: 999px`), `padding: 8px 58px 8px 18px`, `#FFFFFF` (or `#D7F166`) text, primary arrow anchored at `right: 14px`, standby arrow tucked off-left at `left: -32px`.
- **Hover State:** FLIP layout spring transition shrinks the pill backdrop into a `28×28px` right-aligned circle (`top: 10px; bottom: 10px; right: 1px; aspect-ratio: 1`); label shifts left (`padding: 8px 76px 8px 0`) and flips to `#0B0B0C`; outgoing arrow exits (`right: -120px`) while incoming arrow centers inside the `28×28px` circle (`right: 7px`). Optional `#D7F166` fill/arrow accent variant for brand cohesion.

### 5.3 Underlined Arrow CTA *(Editorial Link)*
Used for inline section links (e.g., *Get Started*, *Read More*, *Let's Talk*).
- **Rest State:** `padding: 2px 40px 2px 0`; dual-arrow track positioned at `left: -40px; right: 0`; `2px` bottom underline bar starts collapsed at `width: 1px; left: -1px`.
- **Hover State:** `padding: 2px 0 2px 40px` (text glides right); dual-arrow track translates across to `left: 0; right: -40px`; `2px solid #0B0B0C` underline expands to full width (`right: 0`).

### 5.4 Supporting UI Components
- **Circular Carousel Arrow Buttons:** `52×52px`, `border-radius: 999px`, thin stroke/icon centering for `<` / `>` slide navigation.
- **Segmented Pill Toggle:** `#F5F5F5` track (`border-radius: 999px`) with a spring-animated sliding `#0B0B0C` active pill indicator; pairs with vertical rolling numeric counters (`NumberFlow`-style digits).
- **Accordion Item:** Full-bleed clickable hit area across the entire row, `32×32px` `+` icon toggling/rotating on expand, smooth height transition, `1px solid #EEEEEE` divider.
- **Skill / Metadata Pill Tags:** `#F5F5F5` background, `#0B0B0C` text, `border-radius: 999px`, `Fira Code` `14px` uppercase/label text.
- **Sharp Form Controls:** `0px` border-radius on inputs, textareas, and selects; `#F5F5F5` fill; `#999999` placeholder text; optional inline conversational layout.

---

## 6. Hover Micro-Interactions & Custom Cursor

1. **Contextual Custom Cursor** *(desktop fine-pointer devices only; `pointer-events: none`; fixed viewport layer)*:
   - Default/surface/logo hover: small solid `#0B0B0C` dot (`●`).
   - Project, portfolio, editorial, or portrait card hover: expands into a circular `#0B0B0C` badge (`border-radius: 999px`) with a centered `#FFFFFF` or `#D7F166` `→` arrow.
2. **Nav & Footer Credit Character Roll-Up:**
   - Each character sits inside a clipped vertical slot (`height: 14px; clip-path: inset(0px -8px 0px -8px)`) containing a primary `inline-block` span and a duplicate clone at `position: absolute; top: 100%; left: 0`.
   - On hover, characters run a staggered vertical spring roll (`translateY(0)` → `translateY(-100%)`).
3. **Card Image Zoom & Scrim Reveal:**
   - Media frame uses `overflow: clip` and `0px` corners.
   - Image scales smoothly from `100%` to `120%` (`top: -10%; left: -10%`).
   - Bottom scrim fades in (`background-color: rgba(11, 11, 12, 0.5); mask: linear-gradient(0deg, #000 0%, transparent 50%)`) while metadata/role row expands into view.
4. **Logo / Tool Badge Color Reveal:**
   - Grayscale at rest (`filter: grayscale(1)`), smoothly transitioning to full color (`filter: grayscale(0)`) on hover.
5. **Footer Link Underline Wipe:**
   - `2px solid #0B0B0C` bottom bar wipes left-to-right from `width: 1px; left: -1px` to full width (`right: 0`).
6. **Inline Text Links:**
   - Smooth color fade: `transition: color 0.2s cubic-bezier(0.44, 0, 0.56, 1)` shifting to `#999999` on light surfaces (or `#D7F166` on dark surfaces).

---

## 7. Motion, Scroll Choreography & Animation Specifications

1. **Smooth Scrolling Engine:**
   - Powered by **Lenis** (`html.lenis`), paired with GPU compositing hints (`will-change: transform`, `will-change: filter`) strictly on actively animated layers.
2. **Hero Entrance Sequence:**
   - Staged mount animation: fixed top HUD and oversized bottom-left wordmark appear first, followed by the top-left intro text, central fanned portfolio card stack, and bottom-right copyright/live clock.
3. **Per-Letter Staggered Wave Scroll Reveal (H2):**
   - Section headings split every character into `inline-block` spans starting off-mask at `translateY(200px)` and rising sequentially with progressive per-letter stagger until settled at `transform: none`.
4. **Word-by-Word Manifesto / About Reveal:**
   - Key editorial statements wrap each word in an `inline-block` span resolving smoothly into `translate(0px, 0px)` as the user scrolls through the section.
5. **Dual Opposing Infinite Marquee:**
   - Two overlapping `160px` horizontal display tracks scrolling continuously in opposite directions (primary `#0B0B0C` track + subtle `#F5F5F5` counter-track) layered behind a centered sharp `0px` showcase media frame.
6. **Sticky `100vh` Odometer Numerals:**
   - `position: sticky; top: 0; height: 100vh` split panel displaying vertical `0–9` digit strips rendered with `mix-blend-mode: lighten` over photography, rolling smoothly between milestone numbers as each scroll panel passes.
7. **Sticky `100vh` Layered Parallax:**
   - Pinned `100vh` logo/skills grid (`z-index: 1`) layered over a giant `#F5F5F5` background watermark while a `z-index: 2; pointer-events: none` editorial visual scrolls smoothly across it.
8. **Horizontal Gradient Mask Wipe (Cards):**
   - Portfolio and editorial card thumbnails animate from clipped (`mask: linear-gradient(90deg, rgb(0, 0, 0) 0%, rgba(0, 0, 0, 0) 0%)`) to fully revealed upon entering the viewport.
9. **Footer Blinds Reveal:**
   - Multi-strip `#FFFFFF` overlay panels anchored to `bottom: 0` collapse smoothly from `height: 100%` to `height: 0%` to uncover the oversized footer wordmark.
10. **Reduced Motion Accessibility (`@media (prefers-reduced-motion: reduce)`):**
    - Disable Lenis smooth scroll override, custom cursor tracking, infinite marquee movement, sticky parallax/odometer scrub, blinds reveal, and `200px` letter offsets.
    - Fall back to static layouts with immediate visibility or brief opacity transitions (`<= 200ms`).

---

## 8. CSS Custom Properties Starter

```css
:root {
  /* Brand Colors */
  --color-lime: #D7F166;
  --color-ink: #0B0B0C;
  --color-surface-subtle: #F5F5F5;
  --color-surface: #FFFFFF;

  /* Editorial Neutral Scale */
  --color-text-secondary: #444444;
  --color-text-muted: #757575;
  --color-placeholder: #999999;
  --color-divider: #EEEEEE;
  --color-scrim: rgba(11, 11, 12, 0.5);

  /* Typography */
  --font-main: "Mona Sans", system-ui, -apple-system, sans-serif;
  --font-accent: "Fira Code", ui-monospace, SFMono-Regular, monospace;

  /* Responsive Type Scale (Desktop 1200–1599px defaults) */
  --text-h1: 160px;
  --text-h2: 104px;
  --text-h3: 64px;
  --text-h4: 48px;
  --text-h5: 32px;
  --text-h6: 26px;
  --text-body-lg: 20px;
  --text-body-md: 16px;
  --text-body-sm: 14px;
  --text-micro: 14px;

  /* Layout & Spacing */
  --page-pad-x: 20px;
  --section-pad-top: 200px;
  --hud-pad-top: 32px;

  /* Radii */
  --radius-sharp: 0px;
  --radius-pill: 999px;

  /* Borders */
  --border-hairline: 1px solid var(--color-divider);
  --border-dashed: 1px dashed var(--color-placeholder);
  --border-underline: 2px solid var(--color-ink);

  /* Layers */
  --z-base: 1;
  --z-parallax-media: 2;
  --z-hud: 5;
  --z-cursor: 50;

  /* Motion & Easing */
  --ease-link: cubic-bezier(0.44, 0, 0.56, 1);
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --duration-fast: 200ms;
  --duration-base: 380ms;
  --duration-slow: 650ms;
}

/* Breakpoint Adjustments */
@media (min-width: 1600px) {
  :root {
    --text-h1: 200px;
    --text-h2: 120px;
    --text-h3: 80px;
    --text-h4: 56px;
    --text-h5: 36px;
    --text-h6: 28px;
  }
}

@media (max-width: 1199.98px) {
  :root {
    --text-h1: 120px;
    --text-h2: 80px;
    --text-h3: 54px;
    --text-h4: 44px;
    --text-h5: 30px;
    --text-h6: 25px;
    --page-pad-x: 15px;
    --section-pad-top: 160px;
    --hud-pad-top: 27px;
  }
}

@media (max-width: 809.98px) {
  :root {
    --text-h1: 80px;
    --text-h2: 64px;
    --text-h3: 44px;
    --text-h4: 36px;
    --text-h5: 28px;
    --text-h6: 24px;
    --page-pad-x: 10px;
    --section-pad-top: 120px;
    --hud-pad-top: 22px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 200ms !important;
  }
}
```
