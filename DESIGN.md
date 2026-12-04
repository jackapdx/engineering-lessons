# Design

One look across the landing page (`apps/web/index.html`) and the lesson app (`apps/web/app/`). Dark by default, light on request. No CSS framework.

## Where the styles live

| Surface | Styles |
|---|---|
| Landing page `/` | `apps/web/public/assets/` (Taste Skill kit, MIT) plus the inline block in `index.html` |
| Lesson app `/app/` | `apps/web/src/styles/app.css` |

The app does not load the kit. It copies the same palette and type so the two feel like one product.

## Colour

| Token | Dark | Light |
|---|---|---|
| `--bg` | `#0a0d14` | `#f4f6f9` |
| `--surface` | `#131824` | `#ffffff` |
| `--ink` | `#e9edf3` | `#0a0d14` |
| `--muted` | `#8891a1` | `#5a6272` |
| `--accent` | `#5ab9fc` | `#0a62c9` |

Status colours (`--ok`, `--warn`, `--bad`) mark correct, partial and incorrect answers. Use them for that and nothing else.

The theme is `html[data-theme="light"]`. Dark has no attribute. The choice is stored in `localStorage` under `theme` and applied before first paint by the inline script in `app/index.html`.

## Type

- Geist for text and headings, Noto Sans Thai as the Thai fallback, Geist Mono for numbers, chips and code.
- Headings are weight 500. Body is 16px with a 1.7 to 1.85 line height, which Thai needs.
- Never add letter-spacing or uppercase to Thai text. Only short Latin labels may use it.

## Layout

- Container 1120px, 24px side padding, 16px under 640px.
- Overview: 3 cards per row, 2 under 1080px, 1 under 640px.
- Lesson: a 220px step rail beside a 760px reading column. Under 820px the rail becomes a segmented bar.
- Radius 8px for controls, 12px for cards, 20px for the lesson panel.

## Components

- Buttons: `.btn` with `--solid`, `--line` or `--ghost`. 44px high, 36px with `--sm`.
- Answer options: `.opt` with `is-correct`, `is-partial`, `is-incorrect` or `is-dim`.
- Lesson text: wrap rendered HTML in `.prose`. It styles headings, tables, code blocks and the icon classes the compiler emits.
- Icons inside lesson text are Material Symbols, emitted by `apps/web/scripts/prebuild-lessons.ts`. Do not put emoji in lessons or UI strings.

## Rules

- Keep focus rings visible.
- Respect `prefers-reduced-motion`.
- Landing links stay relative so the site works under `/<repo>/`.
