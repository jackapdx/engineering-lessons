# Engineering Lessons

Interactive learning platform for system design & infrastructure: 83 lessons across System Design, Chat, PostgreSQL, Cloud, and more. Built as a fully static site deployable to any static host.

> Uses the **Learning Loop** pedagogy: Orient → Attempt → Feedback → Explain → Extend → Checkpoint → Reflect

## Architecture

```
lessons/*.md ──[prebuild]──► lessons-data.ts ──[vite build]──► dist/   (static HTML/CSS/JS)
      │                                                              │
      └── [md watch plugin on dev] ─── auto-rebuilds on .md changes  │
                                                         GitHub Pages
```

| Layer | Technology |
|---|---|
| Frontend | Svelte 5 (runes) + Vite 8 |
| Styling | Plain CSS, one stylesheet (`apps/web/src/styles/app.css`) |
| Types | TypeScript |
| Pre-render | Bun script + marked |
| Tooling | Bun (incl. `bun fmt`), Oxlint |
| Hosting | GitHub Pages |

> **No server required.** All lesson content is pre-rendered at build time into static JSON. The output is pure HTML, CSS, and JS: zero runtime dependencies.

## Getting Started

### Prerequisites

- **Bun** ≥ 1.1.34

### Setup

```bash
git clone <repo-url> && cd engineering-lessons
bun install
cd apps/web && bun run prebuild   # generate lesson data (required first time)
```

### Development

```bash
bun run dev     # starts Vite dev server
```

The dev server runs at `http://localhost:5173`.

> [!TIP]
> During development, the Vite plugin watches `lessons/*.md` and auto-regenerates lesson data on every change, so no manual `prebuild` needed while the dev server is running.

### Build

```bash
bun run build   # prebuild → vite build (output: apps/web/dist/)
```

### Quality

```bash
bun run typecheck   # svelte-check
bun run lint        # Oxlint
bun run lint:md     # markdownlint for lessons
bun run format      # bun fmt
```

## Project Structure

```
engineering-lessons/
├── apps/
│   ├── web/                         # Svelte 5 frontend (static)
│   │   ├── scripts/
│   │   │   └── prebuild-lessons.ts  # Build-time .md → JSON compiler
│   │   ├── src/lib/
│   │   │   ├── types.ts             # Lesson types
│   │   │   ├── lessons-api.ts       # Client-side data layer
│   │   │   ├── lessons-data.ts      # Auto-generated (gitignored)
│   │   │   ├── LessonView.svelte    # Learning Loop renderer
│   │   │   ├── Overview.svelte      # Course overview + progress
│   │   │   ├── Layout.svelte        # App shell with navbar
│   │   │   └── progress-store.ts    # localStorage persistence
│   │   └── vite.config.ts           # Includes .md watch plugin
├── lessons/                         # All lesson .md files (self-contained)
│   ├── Backup/                      # Database backup and recovery
│   ├── Core/                        # Core trade-offs, caching, sharding
│   ├── Chat/                        # Chat system design series
│   ├── Cloud/                       # Cloud infrastructure series
│   ├── Distributed/                 # Distributed systems series
│   ├── General/                     # Indexes and other single topics
│   ├── Interview/                   # Interview skills
│   ├── Messaging/                   # Messaging & event streaming
│   ├── Networking/                  # Networking fundamentals
│   ├── NoSQL/                       # NoSQL deep dive
│   ├── Observability/              # SRE & monitoring
│   ├── Postgres/                    # PostgreSQL deep dive (13 lessons)
│   ├── Testing/                     # Testing strategies
│   └── Workers/                     # Background job processing
└── package.json
```

## How It Works

### 1. Lesson Authoring

Write lessons in Markdown under `lessons/`. Each lesson follows a structured section format:

```markdown
---
contentType: learning-loop
level: senior
status: polished
tags: [system-design, topic]
prerequisites: [01-intro]
---

# Lesson Title (ชื่อภาษาไทย)

## Orient
Sets the context: why this topic matters for senior engineers.

## Attempt
A hands-on challenge with realistic scenarios and multiple-choice options.

## Feedback
Answer analysis table explaining why each option is correct/incorrect.

## Explain
Core concepts, mental models, and practical strategies.

## Extend
Deeper exploration, edge cases, and advanced trade-offs.

## Checkpoint
Quick knowledge check with `<details>` reveal.

## Reflect
Summary, key takeaways, and related topics.
```

### 2. Build Pipeline

```bash
# Generate lesson data from .md files
cd apps/web && bun run prebuild
#    ├─ Reads all lesson .md files
#    ├─ Parses markdown → HTML (with syntax highlighting, wikilinks, tables)
#    └─ Outputs src/lib/lessons-data.ts (~970 KB for 83 lessons)

# Static build
bun run build
#    └─ prebuild → vite build → apps/web/dist/
```

During development, the Vite plugin in `vite.config.ts` watches `lessons/` and auto-runs prebuild on any `.md` change, followed by HMR in the browser.

### 3. Runtime

- **Routing:** Hash-based client-side navigation (`#overview`, `#lesson/slug`)
- **Data:** All 83 lessons bundled as static data, instant load, zero API calls
- **Answers:** Embedded in the bundle, revealed only on user click
- **Progress:** Persisted via `localStorage`
- **Dark mode:** Automatic via `prefers-color-scheme`, toggle persisted in `localStorage`

## Deployment

The site is hosted on GitHub Pages. `.github/workflows/pages.yml` builds it on every push to `main` and publishes `apps/web/dist`.

One-time setup: in the repo, open Settings, Pages, and set Source to **GitHub Actions**.

The site lives at `https://<user>.github.io/<repo>/`, so the workflow builds with `BASE_PATH=/<repo>/`. To test that locally:

```bash
BASE_PATH=/engineering-lessons/ bun run build
```

The `dist/` folder is plain static files, so any other static host works too.

## License

Free to read and reuse, not for commercial use.

- Lessons and written content: [CC BY-NC 4.0](LICENSE-CONTENT). Copy, share and translate them for non-commercial purposes, credit "Aphidech Mahakoat (Jack), Engineering Lessons" and link back.
- Source code I wrote: [PolyForm Noncommercial 1.0.0](LICENSE).
- `apps/web/public/assets/` is the [Taste Skill](https://github.com/Leonxlnx/taste-skill) UI kit under the MIT license, and other third-party items keep their own licenses: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

The non-commercial licenses are not "open source" by the OSI definition.

---

Static · Svelte 5 · Learning Loop · 83 lessons
