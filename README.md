# Basecoat add-ons

Extra components for [Basecoat](https://basecoatui.com), and a way to use it without installing Tailwind. Plain CSS and JavaScript, no build step.

Open `index.html` in a browser to see everything on one page. It includes an AI assistant section, built only from Basecoat's own components and adapted from its [AI guides](https://basecoatui.com/ai-elements/chat/). It needs an internet connection, because Basecoat loads from a CDN.

## Components

| Component | Files | What it is |
|---|---|---|
| [status](components/status/README.md) | CSS | Seven status categories for badges, progress bars and timelines |
| [timeline](components/timeline/README.md) | CSS | Vertical, card, alternating and horizontal timelines |
| [stepper](components/stepper/README.md) | CSS, JS | Numbered steps with Back and Next |

Each folder works on its own: copy the ones you need.

## Use it without Tailwind

Load Basecoat's prebuilt stylesheet, then `utilities.css`, then the components:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/basecoat-css@1.5.1/dist/basecoat-mira.cdn.min.css">
<link rel="stylesheet" href="utilities.css">
<link rel="stylesheet" href="components/stepper/stepper.css">

<script src="https://cdn.jsdelivr.net/npm/basecoat-css@1.5.1/dist/js/all.min.js" defer></script>
<script src="components/stepper/stepper.js" defer></script>
```

- `utilities.css` holds the layout classes used in Basecoat's own docs examples (`flex`, `grid`, `gap-4` and so on), so you can paste those examples as they are. Skip it if you write your own layout CSS. If your app already has Tailwind, you don't need it.
- `mira` is one of Basecoat's styles. Change the file name to use another.
- Dark mode follows Basecoat: a `dark` class on `<html>`.

## Add a component

1. Make `components/<name>/` with `<name>.css`, a `README.md`, and `<name>.js` only if it needs one.
2. Put the CSS in `@layer components`, and take colours from Basecoat's variables (`--primary`, `--border`, `--muted-foreground`), so it follows any theme and dark mode.
3. In the JavaScript, register with `window.basecoat.register()`, so elements added later are set up too. `stepper.js` is the pattern to copy.
4. Show it in `index.html` and check it in light and dark mode.

## Related

[Quiver's Basecoat example](https://github.com/go4cas/quiver/tree/main/examples/basecoat) keeps its own copies of these components, so copy a fix there too.

## Licence

MIT. Basecoat is a separate project, also MIT. The AI section adapts Basecoat's AI examples, which are based on [shadcn/ui](https://ui.shadcn.com) (MIT, © 2023 shadcn). The demo's icons are from [Phosphor](https://phosphoricons.com) (MIT).
