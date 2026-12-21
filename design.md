# DESIGN.md — My Portfolio Design System

## 1. Brand Identity & Logo
- **Brand Mark:** Monogram **a** with an angled corner accent.
- **Variants:**
  - Dark square (`#0B0B0C`) with white glyph and lime accent (`#D7F166`).
  - Lime square (`#D7F166`) with dark glyph and white accent (`#FFFFFF`).
  - Light square (`#FFFFFF`) with dark glyph and lime accent (`#D7F166`).

## 2. Color Palette
| Role | Hex | Usage |
| :--- | :--- | :--- |
| Accent / Primary | `#D7F166` | Primary CTAs, highlights, active states |
| Ink / Dark Surface | `#0B0B0C` | Primary text, dark buttons, high-contrast surfaces |
| Subtle Surface | `#F5F5F5` | Secondary backgrounds, cards, soft containers |
| Pure Surface | `#FFFFFF` | Base canvas, light surfaces, inverted text |

## 3. Typography
- **Main Font:** `Mona Sans` — headings, body copy, UI labels, buttons.
- **Accent Font:** `Fira Code` — tags, metadata, code snippets, technical labels.

## 4. Buttons & Interactive States
- **Default Dark Button:** `#0B0B0C` background, `#FFFFFF` text, pill radius.
- **Default Accent Button:** `#D7F166` background, `#0B0B0C` text, pill radius, optional directional arrow icon.
- **Hover Rainbow Glow State:** Multi-layered iridescent/rainbow ambient glow (`box-shadow` / blurred radial aura) behind pill buttons on hover, elevating contrast on dark or frosted surfaces.

## 5. CSS Custom Properties Starter
```css
:root {
  --color-lime: #D7F166;
  --color-ink: #0B0B0C;
  --color-surface-subtle: #F5F5F5;
  --color-surface: #FFFFFF;

  --font-main: "Mona Sans", system-ui, -apple-system, sans-serif;
  --font-accent: "Fira Code", ui-monospace, SFMono-Regular, monospace;
}
```
