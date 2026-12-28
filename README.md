# henry.css

A small, classless design system for responsive web apps. Write semantic HTML and link one stylesheet. No build step or dependencies.

I built it for [my projects](https://henrypoydar.com) and coding agents, inspired by Geist, Primer, and Pico. The whole guide fits in an agent’s context window.

[Site](https://css.henrypoydar.com/) · [Reference](https://css.henrypoydar.com/reference/) · [Layouts](https://css.henrypoydar.com/reference/layouts/)

## How it works

1. Link the latest release in `<head>`. To pin a version, replace `@latest` with an exact tag.
2. Copy [`DESIGN.md`](DESIGN.md) into your repo and tell your agent to read it before writing markup.
3. Start with semantic HTML. Use the guide for components, layout helpers, and tokens.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/henrypoydar/henry.css@latest/henry.css">
```

To self-host, copy [`henry.css`](henry.css) and the [`fonts/`](fonts/) directory together.

## How the CSS works

```css
@layer tokens, reset, base, components, utilities;
```

The first two layers define the theme and reset browser defaults. Most styles live in `base`, which targets HTML elements. The last two layers cover components, layout, accessibility, and optional textures. Write overrides outside the layers so they take precedence.

## Decisions

### Markup

Use HTML wherever it has the right meaning. Three unregistered elements cover the gaps. `<ui-card>`, `<ui-toast>`, and `<ui-empty>` need no JavaScript.

Classes modify existing elements or control layout. For example, `<ul class="grid">` keeps the list and its children intact. The component layer stays limited to three elements and eight classes.

A photo feed hooks onto `role="feed"`, the ARIA role for a scrolling list of posts, instead of a new class. The photo and caption are a `<figure>`. Hooking onto the role leaves an ordinary `<article>` that contains a figure, such as a blog post, unstyled.

Use regular [Phosphor](https://phosphoricons.com/) icons as inline SVG. They inherit text size and color without an icon font or package. Hide decorative SVGs from screen readers and label the control.

### Typography

[Cal Sans 2](https://github.com/calcom/font) gives every platform the same type, with more character than a neutral UI face. The files come from its `cossui` cut, version 2.020. The Latin WOFF2 subsets cover weights 400–700 and optical sizes 8–32. The site preloads the upright face (72 KB). Italic (80 KB) loads on demand. System fonts cover missing characters and the initial render.

Cal Sans sets its own spacing for each optical size, so text and headings use native tracking. Only uppercase labels add letter spacing, so there are no tracking tokens for each size.

Kerning stays on at every size. Form controls inherit letter spacing, tables align digits with tabular figures, and uppercase labels use case-sensitive punctuation. Headings use weight 650. The header brand stands out at 700 in the accent color.

### Color and spacing

Every color is defined in OKLCH, so lightness steps are even and the ramps are easy to tune. Eleven neutral grays separate surfaces. In light mode, the page sits at 96.5% OKLCH lightness and raised surfaces at 98.2%. Sidebars, code blocks, and empty states sit a shade darker than the page.

Use tone or whitespace before adding a hairline. Tables use horizontal rules only. Keep patterns faint and borderless. Reserve shadows for floating menus, dialogs, and toasts.

Primary buttons use ink. Ultramarine marks links, focus, selection, checked controls, and the brand. Status colors signal success, warning, or danger.

Spacing follows a 4px grid. Controls have 6px corners, cards 8px, and dialogs 12px.

## Layout and responsiveness

A header, main, and footer make a page. Add an aside for a sidebar. On phones, its links scroll horizontally unless you add a native `<details>` menu.

Layout helpers adapt to available space. Three breakpoints adjust the sidebar, container, and gutters. Coarse pointers get larger controls at any width.

Check for horizontal overflow with `bin/snap reference/index.html`. It captures phone, tablet, laptop, desktop, and dark mode in headless Chrome.

## License

[MIT](LICENSE). The [fonts](fonts/) include their own licenses.
