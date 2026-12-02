# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Personal portfolio site for Jasmeer Singh Kalra, published with GitHub Pages.

- **Static site. No build step, no package manager, no tests, no lint, no CI.**
- `index.html` is the entire site: markup, all CSS (inline `<style>`), and all JS (inline `<script>`).
- External runtime deps only: Google Fonts (Inter + Instrument Serif) and Font Awesome 6.5.1 via CDN.
- `readme.md` is an older CV in Markdown, not documentation about the app; it has drifted from the site.
- `cv/` holds CV variants, one folder per target; see `cv/README.md`.

## Commands

Preview (no build needed — open `index.html` directly, or serve):

```powershell
python -m http.server 8000
# then visit http://localhost:8000
```

Build the AI Engineer CV (needs **pdfLaTeX**, not XeLaTeX/LuaLaTeX — `glyphtounicode` and `\pdfgentounicode=1` keep the text layer ATS-parsable):

```powershell
cd cv/ai-engineer
pdflatex -interaction=nonstopmode Jasmeer_Singh_Kalra_AI_Engineer_CV.tex
pdflatex -interaction=nonstopmode Jasmeer_Singh_Kalra_AI_Engineer_CV.tex   # twice, so hyperlink outlines settle
```

On Overleaf: upload the `.tex`, set compiler to pdfLaTeX, Recompile.

Publishing = committing to `main`. Nothing else to run.

## Architecture of `index.html`

Single file, ~1600 lines, three script blocks and one style block. Order matters.

1. **Head theme bootstrap** (`<script>` at the very top of `<head>`, before CSS) — reads `localStorage.theme`, falls back to `prefers-color-scheme`, sets `data-theme` on `<html>`, and adds a `js` class to `<html>` when IntersectionObserver is available and reduced-motion is not requested. This runs before paint to avoid a flash of the wrong theme. Keep it above the `<style>` block.
2. **`<style>` block** — all CSS. Theme colors are CSS variables in `:root`; the dark theme is a separate `html[data-theme="dark"]` block that redefines the same variable names. Light and dark blocks must stay in sync variable-for-variable.
3. **JSON-LD** (`application/ld+json`) — Person schema; keep in sync with the visible header (name, title, affiliation, email, social links).
4. **Main IIFE** at the bottom of `<body>` — hand-written vanilla JS handling: theme toggle (persists to `localStorage.theme`), header `.scrolled` shadow on scroll, mobile nav open/close (including Escape and outside-click), scroll-reveal via `IntersectionObserver`, active-nav highlighting via `IntersectionObserver` on `main section[id]`, contact-form `fetch` to Formspree, and the footer year.

### Reveal-animation contract

Elements opt in with the `data-reveal` attribute. CSS hides them with `.js [data-reveal] { opacity: 0; ... }` — the `js` class on `<html>` is what makes hiding happen, so **without JS nothing is ever hidden**. The bottom IIFE adds `is-visible`. Under `prefers-reduced-motion: reduce`, both the CSS and the JS fall back to showing everything immediately. If you add a `data-reveal` element, keep it a descendant of an element that the observer can see.

### Sections and nav anchors

Nav links in `#primaryNav` must exactly match section `id`s in `<main>`:

`about`, `experience`, `work`, `skills`, `publications`, `education`, `contact` (plus `top` for the hero/brand link).

The active-nav observer queries `main section[id]`, so a section with an `id` that has no matching nav link will still highlight nothing; adding/removing a section means updating the nav and the section numbering in the `eyebrow` labels (`01 —`, `02 —`, …) that are hand-numbered per section.

### Contact form

The form posts to Formspree (`https://formspree.io/f/xpwppnrr`) via `fetch` with `Accept: application/json`; there is no local backend, so submissions only work over the network. The JS falls back to letting the native form POST proceed when `fetch` is unavailable.

### CV download links

The site links `cv/ai-engineer/Jasmeer_Singh_Kalra_AI_Engineer_CV.pdf` from the hero and the contact section. That PDF path is a live dependency of `index.html` — renaming the file breaks the site.

## Content source of truth

`index.html` is the current site content. `readme.md` is an older CV in Markdown and has **drifted** from it (ZB MED dates, MSc grade, Fraunhofer roles; it omits the MSc grade). Before syncing CV text, confirm which version is correct — do not assume the Markdown is newer. The canonical CV text is `cv/ai-engineer/Jasmeer_Singh_Kalra_AI_Engineer_CV.md`, which matches the PDF.

`cv/README.md` lists per-variant rules that apply to any new CV: never invent metrics (use `[METRIC?]` until confirmed), one column / no tables / no icons / no skill bars, reverse chronological, max two pages, and **never describe the role as PhD or doctoral**.

## Editing conventions

- Keep everything in `index.html`; there is no separate CSS/JS pipeline.
- Theme colors are CSS variables in `:root` at the top of the `<style>` block.
- Sections use `id`s matching the nav anchors; keep them in sync when adding/removing sections.
- Scroll-reveal and active-nav behavior is hand-written vanilla JS at the bottom of the file.

## Deployment

- The live site (https://jasmeer57.github.io/Portfolio_Jasmeer/) serves `main`'s static `index.html` — verified by comparing the fetched live page against both branches. Publishing = committing to `main`.
- `origin/gh-pages` is a **stale, divergent Vite + React build** (with committed `node_modules`) from an earlier attempt. Do not push to it and do not copy files from it; leave it alone.

## Git notes

- CV `.docx` files are intentionally gitignored (personal binaries); the `.pdf` files are tracked.
- LaTeX build artefacts (`*.aux`, `*.log`, `*.out`) are gitignored.
- `.DS_Store` is tracked; leave it alone unless doing cleanup.
