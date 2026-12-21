---
name: css-features
description: Modern CSS features — oklch colors, relative color syntax, container queries, and Baseline 2024. Activate when editing `.scss` or `.css` files involving colors, responsive design, selectors like `:has()`, or any color manipulation.
license: MIT
---

# Modern CSS Features

Use Baseline 2024 features. Verify availability on caniuse/MDN before using newer features.

## Colors

- **Use `oklch()` color space** — NEVER use hex, `rgb()`, or `hsl()` for colors
- **Relative color syntax to change one channel of one color** — `oklch(from var(--color) calc(l - 0.1) c h)`: lighter,
  darker, less chroma, more transparent, while hue stays exactly where it is
- **`color-mix()` is allowed** where it is the better tool: blending two colors or two tokens (a tint of a hue toward
  the surface, a hover state between two tokens), or a mix whose share is a variable. Always name the space:
  `color-mix(in oklch, var(--hue) 20%, var(--surface))`, so the mix stays perceptually even
- Pick by intent: one color adjusted → relative color syntax; two colors combined → `color-mix()`
- Define color tokens as `oklch` values in CSS custom properties

### Relative Color Syntax — Channel Controls

- `l` (lightness): 0–1 — `calc(l + 0.2)` to lighten, `calc(l - 0.2)` to darken
- `c` (chroma): 0–0.4 — `calc(c * 0.5)` to desaturate, `calc(c * 1.5)` to saturate
- `h` (hue): 0–360 — `calc(h + 180)` for complementary
- Alpha: append `/ 0.5` for transparency — `oklch(from var(--color) l c h / 0.5)`
- Combine adjustments: `oklch(from var(--color) calc(l + 0.15) calc(c * 0.4) h)`

## Container Queries

- **Use container queries over media queries** for component-level responsiveness
- Set `container-type: inline-size` on wrapper elements
- Use `container-name` for explicit targeting
- Container query units: `cqi` (inline), `cqb` (block), `cqmin`, `cqmax`

## Selectors & Properties

- **`:has()`** — use for parent/ancestor selection based on child state
- **Native CSS nesting** — use `&` nesting; no preprocessor required for this
- **Cascade layers** (`@layer`) — use for specificity ordering in large codebases: `@layer reset, base, components, utilities`
- **`text-wrap: balance`** for headings and captions, **`text-wrap: pretty`** for paragraphs
