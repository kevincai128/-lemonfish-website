# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A single-file static website for **Lemon & Fish Creative Consulting** — a brand strategy and creative agency. The entire site lives in one file: `lemonfish_website_v2.html`.

There is no build system, no package manager, no framework, and no test suite. To preview the site, open `lemonfish_website_v2.html` directly in a browser.

## File structure

Everything — HTML, CSS, and JavaScript — is colocated in `lemonfish_website_v2.html`:

- **Lines 1–362**: `<head>` with all inline CSS
- **Lines 363–603**: `<body>` with the page sections in order: `#hero`, `#showreel`, `#about`, `#services`, `#clients`, `#founder`, `#contact`, `<footer>`
- **Lines 604–617**: Inline `<script>` at the bottom of `<body>`

The logo is embedded as a base64 `data:image/png` directly in the `<img src>` attribute — there are no external image files.

## Design system

Colors are defined as CSS custom properties on `:root`:

```
--yellow:    #FFD600
--navy:      #1B2A6B
--navy-dark: #111D50
--white:     #FFFFFF
--off-white: #FAFAF7
--gray:      #F2F0E8
```

Typography uses two Google Fonts weights:
- **Barlow Condensed** (700, 900) — headings, labels, nav, buttons
- **Barlow** (300, 400, 500, 600) — body copy

All buttons/cards use `border-radius: 2px` (nearly square). Gaps between grid cells are typically `2px` (tight grid aesthetic).

## JavaScript behaviour

The inline script does two things only:
1. Adds/removes `.scrolled` class on `#navbar` when `window.scrollY > 40` (triggers a box-shadow)
2. Uses `IntersectionObserver` to add `.visible` to `.fade-up` elements as they enter the viewport; hero `.fade-up` elements get `.visible` immediately on load

## Contact form

The contact form posts to **Formspree** (`action="https://formspree.io/f/mkoabozj"`, `method="POST"`). No client-side fetch or JS is involved — it's a plain HTML form submission. To change the form endpoint, update only that `action` URL.

## Responsive breakpoints

| Breakpoint | Key changes |
|---|---|
| `≤ 960px` | Hero collapses to single column; services grid → 2 col; clients grid → 3 col; contact → single col |
| `≤ 700px` | Founder avatar section reflows horizontally |
| `≤ 600px` | Nav links hidden; services → 1 col; clients → 2 col; form rows stack |

## Conventions to follow

- Keep everything in the single HTML file — do not extract CSS or JS into separate files unless explicitly asked.
- Match the existing `2px` gap aesthetic for any new grid layouts.
- Use the CSS custom properties (`var(--yellow)`, `var(--navy)`, etc.) for all colors — never hardcode hex values that duplicate these.
- New sections should follow the existing pattern: `<section id="...">`, apply `.fade-up` to animatable children, use `.section-eyebrow` + `.section-title` for headings.
- The `#hero .fade-up` immediate-visibility pattern must be preserved for any new hero content.
