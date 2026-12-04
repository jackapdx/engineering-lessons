# engineering-lessons — Developer Guide

## Commands

- **Dev:** `bun run dev` (starts Vite dev server)
- **Build:** `bun run build` (prebuild lessons → vite build)
- **Prebuild only:** `cd apps/web && bun run prebuild` (re-generates `lessons-data.ts` from .md files)
- **Typecheck:** `bun run typecheck`
- **Lint:** `bun run lint` (code) and `bun run lint:md` (lessons, see `.markdownlint-cli2.yaml`)

## Project Structure

- `apps/web/index.html` — static landing page at `/` (hand-written HTML on the design kit in `apps/web/public/assets/`: never edit those kit files)
- `apps/web/app/index.html` — the lesson app (Svelte 5, hash routes) served at `/app/`
- `apps/web/` — Svelte 5 frontend (fully static, no server)
  - `scripts/prebuild-lessons.ts` — Build-time .md → JSON compiler (run before build or dev)
  - `src/lib/types.ts` — Lesson types (`Lesson`, `LessonMeta`, `LessonSection`, `AttemptOption`)
  - `src/lib/lessons-api.ts` — Client-side data layer
  - `src/lib/lessons-data.ts` — Auto-generated static lesson data (gitignored)
  - `src/lib/LessonView.svelte` — Learning Loop lesson renderer
  - `src/lib/Overview.svelte` — Course overview + progress
  - `src/lib/progress-store.ts` — localStorage progress persistence
- `lessons/` — All lesson .md files (self-contained, no external symlinks)

## Architecture

- **Static-first:** All 83 lessons are parsed from Markdown → HTML at build time
- **No runtime server:** Lesson data is bundled into the JS payload
- **Hash-based routing:** `#overview` and `#lesson/slug` — no SPA redirects needed
- **Client-only:** Checkpoint answers are embedded, revealed on click; progress in localStorage

## Tech Stack

- Frontend: Svelte 5 (runes) + Vite 8
- Styling: plain CSS in `apps/web/src/styles/app.css`, same tokens as the landing page (see `DESIGN.md`)
- Pre-render: Bun script + marked
- Tooling: Bun workspaces (`bun fmt`), oxlint
- Hosting: GitHub Pages, deployed by `.github/workflows/pages.yml` (builds with `BASE_PATH=/<repo>/`; keep landing links relative, never `/app/`)

## Key Patterns

- **Adding a lesson:** Create a `.md` file under `lessons/` with emoji-section headers, then run `bun run prebuild`
- **Build output:** `apps/web/dist/` — pure static HTML/CSS/JS
- **Deploy:** push to `main`; the workflow publishes `apps/web/dist`
