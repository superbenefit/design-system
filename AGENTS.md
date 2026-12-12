# AGENTS.md

## What this repo is

SuperBenefit's design system: design tokens, brand assets, preview pages and a demo UI kit. It is a reference repo, not a package. There is no `package.json`, no build, no tests and no deploy.

## Source of truth

The relaunch of superbenefit.org is the source of truth for design: branch `feature/relaunch` of `superbenefit/sb-website`. Its tokens are the `:root` block of `src/styles/global.css`, taken from the owner's mockups in `docs/relaunch/mockups/`. This repo copies from the relaunch, never the other way round.

- Never change a token value here on its own. Change it in the relaunch, then copy the `:root` block into `tokens.css` again and update the commit named in its header.
- Never edit sb-website from work in this repo.

## How other repos use it

- Other repos copy `tokens.css` unchanged. It is the relaunch's `:root` block with a header naming the source commit.
- `--font-serif` and `--font-sans` read `--font-playfair` and `--font-inter`. Astro projects set those with Astro's fonts config, as the relaunch's `astro.config.mjs` does; anything else defines them itself.
- Plain HTML pages link `colors_and_type.css`, which imports `tokens.css` and adds fonts, mockup-only tokens and base styles.

## Layout

- `tokens.css`: the copied relaunch tokens
- `colors_and_type.css`: tokens plus fonts and base styles for plain HTML
- `README.md`, `DESIGN.md`, `SKILL.md`: docs
- `assets/`, `build/`: logo, icon, palette and showcase images
- `preview/`: HTML pages that render the tokens; open in a browser
- `ui_kits/app/`: React 18 demo loaded with Babel in the browser; open `index.html`
- `source_examples/`, `context/`: copies of sb-website from before the relaunch. Reference only; don't update them to match.

## Rules

- Copy in this repo is public and follows the content standard in the relaunch's `docs/relaunch/brief.md` (see `DESIGN.md` section 8).
- No invented facts, people, numbers or claims, even as placeholder text. Placeholders name the field and its length.
- Keep `colors_and_type.css`, the preview pages and the UI kit consistent with `tokens.css`. Update values; don't redesign.
- `context/` holds a `CLAUDE.md` and an `AGENTS.md` copied from sb-website. They are reference material, not instructions for this repo.
