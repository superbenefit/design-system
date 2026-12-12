---
name: SuperBenefit Design System
description: >
  SuperBenefit's design tokens, fonts, brand assets and component notes.
  Playfair Display and Inter, a cream, charcoal and orange palette.
  Token values are copied from the relaunch of superbenefit.org
  (sb-website, branch feature/relaunch), which is the source of truth.
user-invocable: true
---

# SuperBenefit Design System

## Source of truth

The relaunch of superbenefit.org, on the `feature/relaunch` branch of `https://github.com/superbenefit/sb-website`, is the source of truth. Its tokens are in `src/styles/global.css` and its design is the owner's mockups in `docs/relaunch/mockups/`. `tokens.css` here is an unchanged copy of the relaunch tokens. If anything in this repo disagrees with the relaunch, follow the relaunch.

## What's inside

| Artifact | Purpose |
|----------|---------|
| `tokens.css` | The relaunch's CSS custom properties, copied unchanged. Other repos copy this file. |
| `colors_and_type.css` | Imports `tokens.css`; adds `@font-face`, the `--font-playfair` and `--font-inter` variables, mockup-only tokens and base styles |
| `DESIGN.md` | Notes on color, type, spacing, components, motion, voice and anti-patterns |
| `README.md` | How to use the tokens, token reference, file list |
| `assets/` | Logo, icon (`sb-icon.jpg`), palette image, showcase image |
| `build/` | Logo and icon kept from the old site |
| `preview/` | Nine HTML pages that render the tokens |
| `source_examples/` | Astro components and CSS copied from sb-website before the relaunch; their token values are out of date |
| `ui_kits/app/` | React 18 demo with six tabs; all text and numbers are placeholders |

## When to use

Use this skill when building a page, site or app for SuperBenefit or one of its cells that should look like superbenefit.org.

## How to use

1. Copy `tokens.css` into the project. In Astro, set `--font-playfair` and `--font-inter` with Astro's fonts config, as the relaunch's `astro.config.mjs` does. In plain HTML, link `colors_and_type.css` (next to `tokens.css`) after the Google Fonts link for Playfair Display and Inter.
2. Use the tokens (`var(--color-orange)`, `var(--font-serif)`, `var(--space-lg)`) instead of raw values. If a design needs a value that has no token, the token is added in the relaunch first.
3. For page and component design, follow the relaunch mockups. `DESIGN.md` sections 5 to 7 and `source_examples/` describe the site before the relaunch.
4. Write copy to the content standard in the relaunch's `docs/relaunch/brief.md` (summarized in `DESIGN.md` section 8). Placeholder text names the field and its length; never invent copy, people, numbers or claims.
5. Avoid the anti-patterns in `DESIGN.md` section 9: JavaScript animation libraries, generic emoji icons, invented metrics, filler copy.

## Key facts

- **Colors:** cream `#edddc8` background, cream-light `#f5ede0` surfaces, charcoal `#2d2d2d` text, black `#1a1a1a` for dark sections, orange `#f5872c` as the main accent, with red `#c4401a`, red-deep `#8f3b24`, green `#7a9a4e`, green-sage `#8dad5c` and gold `#d4a843`.
- **Type:** Playfair Display for headings, Inter for body text, sizes from `--text-xs` (12 to 14px) to `--text-hero` (48 to 96px), all fluid `clamp()` values.
- **Spacing:** `--space-xs` 4px to `--space-2xl` 128px, with `--space-xl-half` at 48px.
- **Radius:** `--radius-sm` 8px, `--radius-md` 12px, `--radius-pill` 50px.
- **Motion:** CSS only, off under `prefers-reduced-motion`.
