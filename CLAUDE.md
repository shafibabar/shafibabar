# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Two things share this repo:

1. **GitHub profile README.** `shafibabar/shafibabar` is the special profile repo, so `README.md` renders on the GitHub profile. It is profile copy, not project documentation.
2. **Portfolio site** served by GitHub Pages at https://shafibabar.github.io/shafibabar/ (a *project* site, so it lives under the `/shafibabar/` path, not the domain root).

## Commands

There is no build step, package manager, linter, or test suite. The site is hand-written static HTML, one CSS file, and vanilla JS (ES5-style IIFEs, no modules, no dependencies). `.nojekyll` makes Pages serve the files as-is.

Preview locally with any static server from the repo root, e.g. `python3 -m http.server 8000`. Use a server rather than `file://` so the draw.io viewer and the GitHub feed can fetch.

Pushing to `main` publishes the site.

## Architecture

### No templating: shared chrome is duplicated in every page

The header (dock nav, brand SVG, theme switch), footer, inline favicon data-URI, and the inline theme script in `<head>` are copy-pasted into `index.html` and every file under `pages/`. A change to nav items, the footer, or the favicon must be made in **every** HTML file, with relative paths adjusted for depth:

- `index.html` → `css/…`, `pages/…`
- `pages/*.html` → `../css/…`, `../index.html`
- `pages/entries/*.html` → `../../css/…`

All links are relative on purpose, because the site is served from a subpath. Do not introduce root-absolute (`/css/...`) URLs.

`404.html` is the exception: it is fully self-contained (inline styles, no shared CSS/JS) because Pages serves it at any missing path depth, where relative links would not resolve. It computes the home link from the hostname at runtime.

### Theming

- Every color token in `css/styles.css` is written once with `light-dark()`. The value is chosen by the root's `color-scheme`, which follows the OS and is overridden by `data-theme="light|dark"` on `<html>`.
- The inline script in each page's `<head>` sets `data-theme` (from `localStorage.theme`, else the OS preference) before first paint and adds the `js` class; `js/main.js` then wires the toggle.
- New components use the semantic tokens (section 2b of the stylesheet), never raw hex, so they theme automatically.
- `css/styles.css` is one file with a numbered table of contents at the top; keep new rules in the matching section and update the contents list when adding one.

### JavaScript: progressive enhancement, opt-in by markup

Static HTML must be complete without JS; scripts only enhance. Each feature is an independent init that no-ops when its markup is absent.

- `js/main.js` (every page): theme switch, mobile nav, current-page highlight, scroll reveal (`.reveal`). Pages that are not in the main nav (Design System, case study entries) set `<body data-nav-parent="<file>.html">` so their parent nav item is highlighted.
- `js/visuals.js` (pages that use visual components): isometric illustrations, tilt cards, counters, charts, before/after, annotated images, and the draw.io diagram upgrade, each triggered by a `data-*` attribute (`data-iso-illustration`, `data-tilt`, `data-counter`, `data-chart`, `data-before-after`, `data-annotated`, `figure.diagram[data-drawio]`). Markup contracts are documented in comments in `css/styles.css` and demonstrated live on `pages/design-system.html`, which is the reference for every component.
- `js/github.js` (Portfolio only): "Latest on GitHub" feed from the public GitHub API. Builds DOM nodes only (API data never goes through `innerHTML`), caches in `sessionStorage`, and falls back to the static profile link. `CONFIG.exclude` lists repos deliberately kept off the public site (client-engagement repos); do not remove entries without being asked.
- `js/design-system.js` (Design System page only): renders the palette swatches and computes WCAG contrast ratios live from the CSS tokens.

All motion respects `prefers-reduced-motion`.

### Diagrams

`assets/diagrams/README.md` is the authoritative spec; read it before adding or changing a diagram. The essentials:

- Every diagram is a committed pair: `<slug>.drawio` (uncompressed source) and `<slug>.svg` (static export with the diagram embedded, light appearance, white background).
- The static SVG is the default and the fallback. `js/visuals.js` lazily loads the viewer from `viewer.diagrams.net` only when a `figure[data-drawio]` nears the viewport, and leaves the SVG in place on failure, timeout, or Data Saver.
- Each figure needs a caption plus a full prose **Text description** (`<details class="diagram-text">`), and `width`/`height` on the `img` matching the SVG.
- Diagrams appear on depth pages only (case study entries, Case Studies, Design, Design System), never on Home, Resume, or Portfolio.

### Case studies

There are two kinds of case study, each with its own template in `pages/entries/` and its own fixed section structure (shown as two steppers on `pages/case-studies.html`):

- **From practice** (`template-practice.html`): work the owner led, written without naming the employer, clients, or vendors.
- **Independent analysis** (`template.html`): a teardown of someone else's product from public sources only.

The comment at the top of each template's `<main>` lists the steps (copy to `pages/entries/<slug>.html`, replace each `.content-slot`, update `<title>`/meta/`og:*`, remove the `noindex` meta when ready, add a card on `pages/case-studies.html` labeled with its kind). Keep the two kinds labeled and their callouts distinct; the "no employer or client information" promise applies only to independent analyses.

`.content-slot` blocks across the site mark copy the owner still has to write. Leave them as slots rather than inventing content.

## Content rules

- **Confidentiality.** Never name or depict a specific client or employer system (company, product, client, or vendor names, thresholds, configuration, architecture) unless it has been cleared for publication. Diagrams are conceptual or based on public information. Independent analyses use public sources only, and every claim traces to a listed source. From-practice case studies describe the owner's own work as general patterns, use only figures already public on the Resume page, and may name public standards (HL7 v2, FHIR, C-CDA, HIPAA) and what EHR vendors publicly document.
- **Accessibility.** Keep the existing patterns: skip link, `aria-current` on nav, `alt`/`title`/`desc` on images and SVGs, never encoding meaning by color alone, and visible focus styles.
