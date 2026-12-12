# SuperBenefit Design System

Design tokens, brand assets, preview pages and a demo UI kit for SuperBenefit's web properties.

## Source of truth

The relaunch of superbenefit.org is the source of truth for SuperBenefit's design: the `feature/relaunch` branch of [`superbenefit/sb-website`](https://github.com/superbenefit/sb-website). Its tokens are in `src/styles/global.css`, taken from the owner's mockups in `docs/relaunch/mockups/mockups.css`. This repo copies from the relaunch, never the other way round. If anything here disagrees with the relaunch, the relaunch is right and this repo needs fixing.

## Use the tokens in another repo

Copy `tokens.css` into your project as it is. It is the `:root` block of the relaunch's `global.css`, unchanged; its header names the commit it came from. Don't edit values in your copy. To update, copy the file again from this repo.

`--font-serif` and `--font-sans` read `--font-playfair` and `--font-inter`:

- In an Astro project, set them with Astro's fonts config, as the relaunch's `astro.config.mjs` does (Playfair Display with `cssVariable: '--font-playfair'`, Inter with `cssVariable: '--font-inter'`, both from Google Fonts).
- Anywhere else, define the two variables yourself, as `colors_and_type.css` does.

## Use the tokens in a plain HTML page

```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
<link rel="stylesheet" href="colors_and_type.css" />
```

`colors_and_type.css` imports `tokens.css`, so keep the two files side by side. It adds:

- `@font-face` fallbacks for Playfair Display and Inter, and the `--font-playfair` and `--font-inter` variables.
- Tokens that only the relaunch mockups define (`--bg`, `--fg`, `--surface`, `--muted`, `--accent` and the rest of the semantic colors, `--font-display`, `--font-body`, `--font-mono`, `--radius-lg`, `--shadow-card-dark`). The preview pages and the UI kit use them.
- A reset, heading sizes, `.container`, `.sr-only` and reduced-motion rules.

## Token reference

All values are in `tokens.css`. Each color also has an `-rgb` variant (for example `--color-orange-rgb: 245 135 44`) for use as `rgb(var(--color-orange-rgb) / 0.5)`.

| Token | Value |
| --- | --- |
| `--color-cream` | `#edddc8` |
| `--color-cream-light` | `#f5ede0` |
| `--color-charcoal` | `#2d2d2d` |
| `--color-black` | `#1a1a1a` |
| `--color-orange` | `#f5872c` |
| `--color-orange-dark` | `#e06b10` |
| `--color-red` | `#c4401a` |
| `--color-red-deep` | `#8f3b24` (the mockups' `#a83215`, toned down by the owner on 2026-11-23) |
| `--color-green` | `#7a9a4e` |
| `--color-green-sage` | `#8dad5c` |
| `--color-gold` | `#d4a843` |

| Group | Tokens |
| --- | --- |
| Type sizes | `--text-xs`, `--text-sm`, `--text-base`, `--text-lg`, `--text-xl`, `--text-2xl`, `--text-3xl`, `--text-hero` (fluid `clamp()` values from 12px to 96px) |
| Fonts | `--font-serif` (Playfair Display), `--font-sans` (Inter) |
| Spacing | `--space-xs` 0.25rem, `--space-sm` 0.5rem, `--space-md` 1rem, `--space-lg` 2rem, `--space-xl-half` 3rem, `--space-xl` 4rem, `--space-2xl` 8rem |
| Radius | `--radius-sm` 8px, `--radius-md` 12px, `--radius-pill` 50px |
| Rules and stripe | `--rule` (2px charcoal), `--rule-dark` (2px cream), `--stripe` (red, orange, gold and green bands) |
| Gradients | `--gradient-rainbow`, `--gradient-warm` |
| Layout | `--max-width` 1200px, `--header-height` 4rem |
| Transitions | `--transition-fast` 150ms, `--transition-medium` 300ms, `--transition-slow` 600ms |
| Shadows | `--shadow-sm`, `--shadow-md`, `--shadow-lg`, `--shadow-glow` |

## Files

| Path | What it is |
| --- | --- |
| `tokens.css` | The relaunch's tokens, copied unchanged. The one file other repos copy. |
| `colors_and_type.css` | `tokens.css` plus fonts, mockup-only tokens and base styles, for plain HTML pages. |
| `DESIGN.md` | Notes on color, type, spacing, components, motion and voice. Sections 5 to 7 describe the site before the relaunch. |
| `SKILL.md` | The same material as a skill file for agents. |
| `assets/` | Logo, icon, palette image and brand showcase image. |
| `build/` | Logo and icon kept from the old site. |
| `preview/` | Nine HTML pages that render the tokens: colors, light and dark themes, type, spacing, radius and shadow, buttons, cards, assets. Open them in a browser. |
| `source_examples/` | Files copied from sb-website before the relaunch (Astro components, `global.css`, `animations.css`). Their token values are out of date; use `tokens.css` for values. |
| `ui_kits/app/` | A demo in React 18 with Babel in the browser. Open `index.html`; it has six tabs (Dashboard, Chat, Data Table, Form, Editor, Cards). All text and numbers in it are placeholders. |
| `context/` | Files read from sb-website when this repo was first made. Reference only. |

## Design rules for new work

- Build to the relaunch mockups in sb-website's `docs/relaunch/mockups/`, using the tokens in `tokens.css`. If a design needs a value that has no token, add the token in the relaunch first.
- Playfair Display for headings, Inter for body text. No other font families.
- Motion is CSS only, and off under `prefers-reduced-motion`.

## Voice

All public copy, including this repo's docs, follows the content standard in sb-website's `docs/relaunch/brief.md`: say who a section is for, what they get, what it costs and what happens next; back every claim with a name, number, date, place or link; no values grids, unattributed pull quotes or em dashes; and none of the phrases it lists, such as "emerging technologies" and "systems transformation". Placeholder copy names the field and its length (for example "Update title, about 40 characters") instead of inventing content.

## License

This repo has no license file, and neither does the `feature/relaunch` branch of sb-website.
