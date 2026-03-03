# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal developer portfolio for **Shay** — a dark futuristic single-page site with interactive particle animations, scroll effects, and project showcases. Pure static files, no build tools or dependencies.

## Running the Project

Open `index.html` directly in a browser, or use any static server:
```bash
# Python
python -m http.server 8000

# Node (if npx available)
npx serve .
```

There are no build steps, no package manager, and no tests.

## Architecture

**Tech stack:** HTML5, CSS3, vanilla JavaScript (ES6+), Canvas API

**File roles:**
- `index.html` — Single-page portfolio (nav, hero, about, projects, contact, footer)
- `css/style.css` — Full stylesheet with CSS custom properties design system
- `js/particles.js` — IIFE that runs a canvas particle system on `#particle-canvas` (80 particles, mouse attraction, connection lines)
- `js/main.js` — DOMContentLoaded handler: typing effect, navbar scroll class, smooth scroll, mobile hamburger menu, IntersectionObserver reveal animations, cursor glow
- `projects/tictactoe.html` — Standalone self-contained Tic Tac Toe game (all HTML/CSS/JS in one file)
- `assets/` — Reserved for future project screenshots

**Load order:** `particles.js` loads first (initializes canvas), then `main.js` (sets up UI interactions).

## Design System

All colors and effects are defined as CSS custom properties in `:root`:
- Backgrounds: `--bg-primary: #0a0a0f`, `--bg-surface: #111128`
- Accents: `--accent-cyan: #0fbcf9` (primary), `--accent-red: #e94560` (secondary)
- Text: `--text-primary: #e0e0e0`, `--text-secondary: #888`
- Glow shadows: `--glow-cyan`, `--glow-cyan-intense`, `--glow-red`
- Transition: `--transition: 0.3s ease`

Responsive breakpoints: `768px` (tablet), `480px` (mobile).

## Conventions

- **CSS classes:** kebab-case (`.project-card`, `.hero-content`)
- **JS variables:** camelCase; constants in UPPER_SNAKE_CASE
- **Scroll animations:** Add class `reveal` to any element — IntersectionObserver adds `visible` to trigger fade-in
- **Section IDs:** `#hero`, `#about`, `#projects`, `#contact` — used for nav smooth scrolling
- **HTML comments** mark section boundaries: `<!-- ======== SECTION ======== -->`

## Git Workflow

Repository is pushed to GitHub at `shayzakaria/ShayCodeCursorClaude`. Always commit changes with clean messages and push to origin after committing.
