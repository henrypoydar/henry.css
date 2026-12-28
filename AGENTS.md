# Agent instructions

This repo is henry.css, a classless design system. It has no build step, no package manager, and no dependencies. `CLAUDE.md` is a symlink to this file.

## What's here

- `henry.css` is the product. One file, in cascade layers: `tokens`, `reset`, `base`, `components`, `utilities`.
- `DESIGN.md` is the usage guide that other projects copy in. It must match `henry.css` exactly.
- The site is served by Cloudflare Pages at https://css.henrypoydar.com/. Cloudflare deploys the repo root as is, with no build command.
- `index.html` at the root is the intro page. Keep it in step with the intro in `README.md`.
- `reference/` holds the reference pages: variables, elements, components, and layouts.
- `fonts/` holds three sets of font files, each with its OFL license.
  - `cal-sans.woff2` and `cal-sans-italic.woff2` are part of the product. `henry.css` loads them by relative URL as the base font on every platform, so they must stay next to it. They're `CalSansVF.ttf` and `CalSansVF-Italic.ttf` version 2.020 from `fonts/calsans-cossui` in the `calcom/font` repo. To rebuild them, pin two axes with `fonttools varLib.instancer <font> YTAS=720 SHRP=0`, then subset with `pyftsubset --unicodes=<the unicode-range in henry.css> --layout-features='*' --flavor=woff2`. Keep the weight, `GEOM`, and optical-size axes. The tracking tokens are `normal` because the optical-size axis sets the spacing.
  - `inter.woff2` and `inter-italic.woff2` were the base font through 1.7. `henry.css` no longer loads them. They stay so that projects that preload `inter.woff2` from `@latest` don't get a 404. Remove them in the next major version.
  - `henrys-hand-wordmark.woff2` is the site's wordmark font, Henry's Hand SemiBold subset to the letters in "henry.css". It's site chrome only, never part of `henry.css`. If the wordmark text changes, re-subset from the `henrypoydar/henrys-hand` repo.
- `bin/snap` renders a page with headless Chrome at phone, tablet, laptop, desktop, and dark.
- `README.md` explains the project and records design decisions.

## Rules for changing the system

- **Classless first.** Style an element before adding anything. An unregistered custom element, like `ui-card`, is for a thing HTML has no element for. A class is for a modifier or a layout helper that goes on an element that already means something.
- **Three custom elements and eight component classes, no more.** The components layer is capped. Adding one means removing one or getting explicit approval.
- **Everything uses tokens.** No raw colors or spacing values outside the tokens layer.
- **Dark mode lives in two blocks.** The `prefers-color-scheme` block and the `[data-theme="dark"]` block hold the same overrides. Change both, every time.
- **Stay in the layers.** Every rule goes in one of the five layers. Unlayered CSS belongs to consuming projects, not here.
- **Four tiers, three breakpoints.** 48rem, 64rem, and 90rem, written as literals. Don't add others. Touch adjustments go in `@media (pointer: coarse)`, never a width query.
- **No build tooling.** Don't add Tailwind, PostCSS, npm, or a bundler. Plain CSS and HTML only.
- **Icons are Phosphor, regular weight,** pasted as inline SVG with `aria-hidden="true"`.

## Every change

1. Edit `henry.css`.
2. Update the reference page that shows the change, or add an example if none exists. Specimen-only styles go in that page's `<style>` block, never in `henry.css`.
3. Update `DESIGN.md` when anything a consumer uses changes: an element's behavior, a class, a token, or a breakpoint.
4. Update the decisions section of `README.md` when a design decision changes.
5. Verify visually. Run `bin/snap reference/<page>.html` and read the PNGs it writes. Check every tier and dark mode. Headless Chrome won't shrink a window below 500px, so the script loads the page in a 390px iframe for the phone shot. Don't trust a narrow `--window-size` screenshot.
6. If the change affects consumers, ask Henry whether to cut a release. See Releases.

## Releases

Projects link the stylesheet through jsDelivr, which serves any tag in this repo with no setup:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/henrypoydar/henry.css@latest/henry.css">
```

`@latest` serves the newest tag, so a change reaches projects only when you tag a release. jsDelivr caches `@latest` for up to 12 hours, and browsers can keep it for a week. An exact tag, like `@v1.0.0`, never changes. `css.henrypoydar.com/henry.css` serves `main` on every push and is for the site itself.

When a change to `henry.css` or `DESIGN.md` affects consumers, ask Henry whether to cut a release. Don't tag without asking. To release:

1. Pick the version. Bump the patch for fixes, the minor for new elements, classes, or tokens, and the major for anything that breaks existing markup.
2. Commit and push. The docs link `@latest`, so they need no version edits.
3. Tag the commit and push the tag: `git tag -a vX.Y.Z -m "henry.css X.Y.Z" && git push origin vX.Y.Z`.

## Writing style

Follow the Google developer documentation style guide for prose in docs, comments, and commits. Use plain, direct, second person, present tense, active voice, sentence-case headings, and serial commas.

## Git

- The default branch is `main`, and pulls rebase.
- Pushing to `main` deploys the site, and Cloudflare clears its cache on each deploy. Pushing any other branch creates a preview deploy with its own URL.
- Write short imperative commit subjects, like the existing history.
