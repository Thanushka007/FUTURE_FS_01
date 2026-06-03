# AGENTS.md — Portfolio Architecture

## Overview

Single-file static portfolio (`index.html`). All CSS and JS are embedded inline — no build pipeline, no external scripts (except Google Fonts CDN).

## Structure

```
/
├── index.html          # Entire application
├── assets/
│   ├── profile.jpeg    # Profile photo
│   ├── resume.pdf      # CV download
│   ├── cert-aiml.pdf   # Certificate 1
│   ├── cert-android.pdf # Certificate 2
│   └── cert-html.pdf   # Certificate 3
```

## CSS Architecture

- CSS custom properties (`--olive`, `--warm-white`, `--dark`, etc.) in `:root`
- BEM-like class naming: `.section-label`, `.skill-cat-card`, `.edu-item`
- Three reveal classes: `.reveal` (fade up), `.reveal-left`, `.reveal-right` — activated by IntersectionObserver adding `.visible`
- Transition delay helpers `.d1`–`.d6` for staggered animations
- Mobile-first breakpoints at 1100px, 900px, 600px

## JavaScript

Single IIFE in the `<script>` tag at bottom of `<body>`. Key behaviors:
- Navbar scroll → glassmorphism (`.scrolled` class)
- Hamburger mobile menu toggle
- Active nav link tracking via `scrollY` vs section `offsetTop`
- Parallax on hero background text (`transform: translateY`)
- IntersectionObserver for `.reveal` elements and skill bar animation
- Contact form client-side validation with inline error display
- On successful form submission: hides form, shows `.form-success`

## Design Tokens

| Token | Value | Usage |
|---|---|---|
| `--olive` | `#7B8762` | Primary brand accent |
| `--warm-white` | `#F7F5F0` | Page background |
| `--dark` | `#111111` | Text, dark sections |
| `--gray` | `#D8D8D8` | Borders, dividers |

## Conventions

- Sections alternate dark (`#111`/`#0f0f0f`/`#080808`) and light (`#F7F5F0`) backgrounds
- Every section uses `var(--section-gap)` (140px desktop, 100px tablet, 80px mobile) top/bottom padding
- SVG icons are inline (no icon library dependency)
- All external links use `target="_blank" rel="noopener"`
