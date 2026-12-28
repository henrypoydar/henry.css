# henry.css

Read this guide before writing HTML or CSS. See the [reference](https://css.henrypoydar.com/reference/) for examples and [GitHub](https://github.com/henrypoydar/henry.css) for the source.

## The rules

1. Start with semantic HTML. Use only the classes and custom elements listed here.
2. Use tokens for color, spacing, type, radii, and shadows. Skip one-off utility classes.
3. Separate content with whitespace or a change in tone. Avoid nested boxes and borders on contrasting surfaces.
4. Reserve the accent for links, focus, selection, checked controls, and the header brand.
5. Write overrides in your own unlayered CSS. Leave `henry.css` intact.

## Install

Add these tags to `<head>`.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/henrypoydar/henry.css@latest/henry.css">
```

Replace `@latest` with an exact tag to pin a release. To self-host, put `cal-sans.woff2` and `cal-sans-italic.woff2` in a `fonts/` directory next to `henry.css`.

Italic loads only when used. To start the upright download (72 KB) sooner, preload it before the stylesheet. Match the font URL and version exactly. Keep `crossorigin` even for local fonts.

```html
<link rel="preload" href="https://cdn.jsdelivr.net/gh/henrypoydar/henry.css@latest/fonts/cal-sans.woff2" as="font" type="font/woff2" crossorigin>
```

The theme follows the OS. Override it with `data-theme="light"` or `data-theme="dark"` on `<html>`.

## Page structure

Use landmarks as direct children of `<body>`.

```html
<body>
  <header>…</header>   <!-- brand on the left, nav on the right -->
  <aside>…</aside>     <!-- optional sidebar -->
  <main>…</main>
  <footer>…</footer>
</body>
```

Add `<aside>` for a sidebar. Its navigation stays pinned from tablet width up.

## Optional mobile menu

Below 48rem, this disclosure replaces the header nav and sidebar. Include all destinations, including account and help links. Keep `aria-current` in sync across menus. Use the Phosphor list icon and a hidden label.

```html
<header>
  <h1>Acme</h1>
  <nav aria-label="Account">…</nav>
  <details>
    <summary><svg aria-hidden="true" viewBox="0 0 256 256">…</svg><span class="visually-hidden">Menu</span></summary>
    <nav aria-label="Mobile">
      <ul>
        <li><a href="/" aria-current="page">Dashboard</a></li>
        <li><a href="/settings">Settings</a></li>
      </ul>
    </nav>
  </details>
</header>
<aside><nav aria-label="Main">…</nav></aside>
```

The menu opens above the content in normal flow. Native `<details>` handles keyboard input and announces its state. At 48rem, the regular navigation returns and the disclosure hides, retaining its state.

## Elements as components

| You want | Write |
| --- | --- |
| Page title with tagline | `<hgroup><h1>…</h1><p>…</p></hgroup>` |
| Top nav or sidebar nav | `<nav><ul><li><a>` inside `<header>` or `<aside>` |
| Current nav item | `aria-current="page"` on the link |
| Sidebar section label | `<h3>` inside the sidebar `<nav>` |
| Primary button | `<button>` |
| Link styled as a button | `<a role="button">` |
| Toggle switch | `<input type="checkbox" role="switch">` |
| Field with label | `<label for>` then the control, or the control inside the `<label>` |
| Help text under a field | `<small>` right after the control |
| Invalid field | `aria-invalid="true"` on the control, message in the following `<small>` |
| Group of checkboxes or radios | `<fieldset>` with a `<legend>` |
| Accordion | `<details><summary>` |
| Modal | `<dialog>` with optional `<header>` and `<footer>`, opened with `showModal()` |
| Table that scrolls on phones | `<table>` inside `<figure>` |
| Photo feed | `role="feed"` around `<article>` posts, each with a `<figure>`. See [Photo feed](#photo-feed). |
| Highlight | `<mark>` |
| Keyboard shortcut | `<kbd>` |
| Muted fine print | `<small>` |

## Photo feed

Put `role="feed"` on the wrapper. Each post is an `<article>` with a header, a `<figure>`, and a footer of actions. Feeds need no classes beyond `.ghost` on the buttons. Put the feed in `<main class="container narrow">` for a comfortable photo width.

```html
<div role="feed" aria-label="Recent photos">
  <article tabindex="0" aria-labelledby="post-1">
    <header>
      <img src="ada.jpg" width="96" height="96" alt="">
      <hgroup><h2 id="post-1"><a href="/ada">Ada Lovelace</a></h2><p>Merzouga · <time datetime="2026-12-28T09:10">2 hours ago</time></p></hgroup>
      <button type="button" class="ghost" aria-label="More options">…</button>
    </header>
    <figure>
      <img src="dunes.jpg" width="1080" height="1350" alt="Red sand dunes under a low sun">
      <figcaption>Worth the 5 a.m. alarm.</figcaption>
    </figure>
    <footer>
      <button type="button" class="ghost" aria-pressed="true" aria-label="Like, 128 likes">… 128</button>
      <button type="button" class="ghost" aria-pressed="false" aria-label="Save">…</button>
    </footer>
  </article>
</div>
```

Photos keep their own proportions. Set `width` and `height` on each one so the page doesn't shift as it loads, and add `loading="lazy"` below the first post. The last action in the footer sits at the far edge. When you load more posts, set `aria-busy="true"` on the feed until they're in place.

## Custom elements

These elements need no registration or JavaScript.

| You want | Write |
| --- | --- |
| Card | `<ui-card>` with optional `<header>` and `<footer>`. Raised, without a border or shadow. |
| Toast | `<ui-toast role="status">` fixed to the bottom-right corner |
| Empty state | `<ui-empty>` with a heading, a sentence, and an optional button |

```html
<ui-card>
  <header><h3>Invoice #1042</h3><p>Due Oct 14</p></header>
  <p>…</p>
  <footer>Updated 2 hours ago</footer>
</ui-card>
```

Reserve `<article>` for standalone content such as posts. Use cards sparingly. Avoid nested cards and borders inside cards. For feature lists, try a `.grid` of headings and paragraphs.

## Classes

### Buttons

Use `<button>` or `<a role="button">`. Primary buttons use ink. Use `.secondary` for most app actions.

| Class | Use |
| --- | --- |
| `.secondary` | Outlined action |
| `.ghost` | Low-emphasis or icon-only action. Add `aria-pressed` for a toggle, and `true` takes the accent. |
| `.danger` | Destructive action |
| `.small` | Compact size, combinable with any variant |

### Badges and tabs

- Use `.badge` for status. Add `.success`, `.warning`, or `.danger` as needed.
- Put `.tabs` on `<nav>` and `aria-current="page"` on the active link.

### Layout

| Class | Behavior |
| --- | --- |
| `.container` | Centers content. Add `.narrow` for forms or reading. |
| `.grid` | Fits as many columns as space allows. Set `--min` for column width (default 16rem). |
| `.stack` | Spaces children vertically. |
| `.cluster` | Wraps children inline. Add `.between` to push the ends apart. |
| `.visually-hidden` | Keeps hidden text available to screen readers. |

Set `--gap` on grids, stacks, and clusters to adjust spacing.

### Background patterns

Use one pattern per borderless surface, such as a `<section>` with `.pattern-dots`, `.pattern-grid`, or `.pattern-diagonal`. Patterns replace the background image and preserve content opacity. Use `background-color` to change the surface color without clearing the pattern.

```html
<ui-empty class="pattern-grid" style="--pattern-size: var(--space-6)">…</ui-empty>
```

## Icons

Paste regular [Phosphor](https://phosphoricons.com/) SVGs inline with `aria-hidden="true"`. They inherit text size and color. Give icon-only controls an `aria-label`.

```html
<button type="button"><svg aria-hidden="true" viewBox="0 0 256 256">…</svg> New invoice</button>
<button type="button" class="ghost" aria-label="Delete"><svg aria-hidden="true" viewBox="0 0 256 256">…</svg></button>
```

## Tokens

### Color

Use semantic colors instead of raw ramps. They adapt to dark mode. Every color in the system is OKLCH, so write your own colors in OKLCH too. Keep tables free of outer borders and vertical rules.

| Token | Use |
| --- | --- |
| `--color-bg` | Page background (96.5% neutral gray in light mode) |
| `--color-bg-raised` | Cards, form controls, secondary buttons, dialogs |
| `--color-bg-subtle` | Sidebars, code blocks, empty states |
| `--color-bg-muted` | Hover and selected backgrounds, inline code |
| `--color-bg-emphasis` | Primary buttons, toasts |
| `--color-fg` | Body text |
| `--color-fg-muted` | Secondary text, nav links, table headers |
| `--color-fg-subtle` | Placeholders, captions, icons in nav |
| `--color-fg-on-emphasis` | Text on emphasis backgrounds |
| `--color-pattern` | Faint neutral marks in background patterns |
| `--color-border` | Header, footer, table rows, and dividers |
| `--color-border-strong` | Form controls |
| `--color-accent` | Links, focus, checked controls, the header brand name |
| `--color-accent-subtle` | Accent tint behind selection |
| `--color-success`, `--color-warning`, `--color-danger` | Status fills |
| `--color-*-subtle` and `--color-*-fg` | Status tint and its text, as used by badges |

### Type

Set `--font-sans` to replace Cal Sans and `--font-mono` for code. Cal Sans supports weights 400–700. Leave optical sizing automatic, because it also sets the letter spacing. The body sets `font-kerning: normal`.

| Size | Default |
| --- | --- |
| `--text-xs` | 0.75rem |
| `--text-sm` | 0.875rem |
| `--text-md` | 1rem (body) |
| `--text-lg` | 1.125rem |
| `--text-xl` | 1.25rem |
| `--text-2xl` | 1.5–1.875rem |
| `--text-3xl` | 1.875–2.75rem |

The largest two sizes scale fluidly. Don't set `letter-spacing` on text or headings. Use `--tracking-caps` (0.04em) for uppercase labels. Tables use `font-variant-numeric: tabular-nums` to align numbers.

- **Weight** — `--weight-normal` (400), `--weight-medium` (500), `--weight-semibold` (600), `--weight-heading` (650), and `--weight-brand` (700, header title).
- **Line height** — `--leading-tight` (1.15), `--leading-snug` (1.3), and `--leading-normal` (1.5).

### Spacing and surfaces

- **Spacing** — Use `--space-1`, `--space-2`, `--space-3`, `--space-4`, `--space-5`, `--space-6`, `--space-8`, `--space-10`, `--space-12`, or `--space-16` on a 4px grid. Start with `--space-4` or `--space-6`. Use `--gutter` at page edges.
- **Patterns** — `--pattern-size` sets repeat spacing (default `--space-2`). `--pattern-stroke` sets dot radius or line thickness (1px). `--color-pattern` uses black at 5.75% opacity in light mode and white at 7.5% in dark mode.
- **Corners** — Use `--radius-sm` (4px, badges), `--radius-md` (6px, controls), `--radius-lg` (8px, cards), `--radius-xl` (12px, dialogs), or `--radius-full`.
- **Shadows** — Reserve `--shadow-sm`, `--shadow-md`, and `--shadow-lg` for floating menus, dialogs, and toasts.

## Responsiveness

`--container-max` starts at 72rem. `--container-narrow` stays at 40rem.

| Tier | Width | Behavior |
| --- | --- | --- |
| Phone | Below 48rem | Sidebar links scroll horizontally unless you add the mobile menu. |
| Tablet | 48rem | `--sidebar-width-compact` (13rem) |
| Laptop | 64rem | `--sidebar-width` (16rem) |
| Desktop | 90rem | `--container-max` grows to 80rem. Gutters widen. |

Prefer `.grid` and `.cluster`. Use container queries for components. For viewport queries, use only the three literal breakpoints, as in `@media (min-width: 48rem)`.

Use `@media (pointer: coarse)` for touch adjustments at any width. Standard buttons and nav links get a 2.75rem minimum height. Checkboxes and radios grow too.

Check every page at phone width for horizontal overflow.
