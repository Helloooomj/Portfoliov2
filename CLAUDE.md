# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repo contains two independent subprojects, each with its own `.git` history:

- **`my-portfolio/`** — Static personal portfolio website (HTML/CSS/JS, no build step)
- **`port-scanner/`** — Python CLI port scanner (`port-scanner/project`, no `.py` extension)

## Running the Projects

**Portfolio:** Open `my-portfolio/index.html` directly in a browser. No server or build step required. To test with a local server:
```bash
python3 -m http.server 8000 --directory my-portfolio/
```

**Port scanner:**
```bash
python3 port-scanner/project
```
Prompts for a hostname interactively. Scans ports 1–5000, falling back to common ports (80, 443, 22, 8080) if the scan exceeds 50 seconds.

## Portfolio Architecture

Single-page layout with four anchor-linked sections (`#home`, `#about`, `#projects`, `#contact`) plus a `<footer>`. All styling lives in `style.css`; `script.js` is currently empty.

**Theming:** Two CSS custom properties in `:root` drive the background colors (`--background`, `--second-background`). The gradient accent color (`#891f54` → `#4c076f`) is applied via `background-clip: text` on `<span>` elements globally — wrapping text in `<span>` is the pattern for gradient-colored headings.

**Icons:** Boxicons loaded from CDN (`unpkg.com/boxicons@2.1.4`). No local icon assets.

**Responsive:** Media queries at `max-width: 968px` (tablet) and `max-width: 768px` (mobile) in `style.css`.

## Known Bugs and Quirks

- `index.html` line 4: `charset=""UTF-8"` — malformed attribute (extra leading quote); browsers recover but it should be `charset="UTF-8"`.
- `style.css` line 360: `@media(max-wdith:768px)` — typo (`wdith`), so the 768px breakpoint never applies.
- `style.css` line 37: `transition: 0.2s ease-it-out` — typo (`ease-it-out` is invalid), transition is silently ignored.
- Poppins font is set in `font-family` but never imported (no `@import` or `<link>`); browsers fall back to system sans-serif.
- `script.js` is empty — the hamburger `#menu` icon visible on mobile has no click handler wired up.
- There is a nested duplicate repo at `my-portfolio/my-portfolio/` — this appears to be an accidental nested clone and is not the canonical source.
