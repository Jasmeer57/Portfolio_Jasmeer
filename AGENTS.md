# AGENTS.md

Personal portfolio site for Jasmeer Singh Kalra, published with GitHub Pages.

## What this repo is

- Static site with **no build step, package manager, tests, lint, or CI**.
- `index.html` is the entire site: markup, all CSS (inline `<style>`), and all JS (inline `<script>` at the bottom).
- External runtime deps only: Google Fonts (Inter) and Font Awesome via CDN.
- `readme.md` is an older CV in Markdown, not documentation about the app; it has drifted from the site.
- `cv/` holds the CV variants, one folder per target; see `cv/README.md`.

## Preview

Open `index.html` directly, or serve it locally:

```powershell
python -m http.server 8000
# then visit http://localhost:8000
```

The contact form POSTs to Formspree (`https://formspree.io/f/xpwppnrr`); there is no local backend, so submissions only work over the network.

## Content source of truth

`index.html` is the current site content. `readme.md` is an older CV in Markdown and has drifted from it (e.g. ZB MED dates, MSc grade, Fraunhofer roles). Before syncing CV text, confirm which version is correct; don't assume the Markdown is newer. The canonical CV text is `cv/ai-engineer/Jasmeer_Singh_Kalra_AI_Engineer_CV.md`.

## Editing conventions

- Keep everything in `index.html`; there is no separate CSS/JS pipeline.
- Theme colors are CSS variables in `:root` at the top of the `<style>` block.
- Sections use `id`s matching the nav anchors (`about`, `experience`, `skills`, `publications`, `education`, `contact`); keep them in sync when adding/removing sections.
- Scroll-reveal and active-nav behavior is hand-written vanilla JS at the bottom of the file.

## Deployment

- The live site (https://jasmeer57.github.io/Portfolio_Jasmeer/) serves `main`'s static `index.html` — verified by comparing the fetched live page against both branches. Publishing = committing to `main`; nothing else to run.
- `origin/gh-pages` is a **stale, divergent Vite + React build** (with committed `node_modules`) from an earlier attempt. Do not push to it and do not copy files from it; leave it alone.

## Git notes

- CV `.docx` files are intentionally gitignored (personal binaries); the `.pdf` files are tracked.
- `.DS_Store` is tracked; leave it alone unless doing cleanup.
