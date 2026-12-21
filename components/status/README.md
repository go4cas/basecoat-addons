# Status

Seven status categories with one set of colour rules. CSS only.

```html
<span class="badge" data-status="active">En route</span>
<span class="badge" data-status="success"><svg>…</svg>Delivered</span>
<span class="badge" data-status="error" data-variant="solid">Failed</span>

<div class="progress" data-status="warning"><span style="width: 70%"></span></div>

<div class="status-bar" role="img" aria-label="4 delivered, 1 failed">
  <span data-status="success" style="flex-grow: 4"></span>
  <span data-status="error" style="flex-grow: 1"></span>
</div>
```

| `data-status` | Meaning |
|---|---|
| `success` | Reached the intended outcome |
| `error` | Something failed |
| `warning` | Needs attention, or at risk |
| `active` | Work is underway |
| `waiting` | Paused, waiting for input or a decision |
| `disabled` | Made unavailable on purpose |
| `not-started` | Exists, but work hasn't begun |

A badge without an icon gets a dot.

## The colour rules

Every category has three colours:

| Variable | Used for |
|---|---|
| `--status` | Progress bars, status bars and solid badges. The same in light and dark mode |
| `--status-on` | Text on `--status`: white, or near-black on Warning and Not Started, which are light colours |
| `--status-fg` | Text on a regular badge: a darker shade in light mode, a lighter one in dark mode |

- **Solid badge:** `--status` behind `--status-on`, the same in both modes.
- **Regular badge, light mode:** a 14% tint of `--status` behind `--status-fg`.
- **Regular badge, dark mode:** no fill, with outline and text in `--status-fg`. A see-through fill on a dark page muddies the colour, and turns amber brown.
- **Dots and icons:** always the text colour.
- **Not Started:** the regular badge has a dashed outline and no fill, in both modes.

You can use the variables in your own CSS, on or inside an element with `data-status`:

```css
.my-row { border-inline-start: 3px solid var(--status); }
```

## Accessibility

- Colour is never the only cue: keep the text label on badges, and give a progress bar or status bar an `aria-label`.
- Badge text is chosen to reach at least 4.5:1 contrast on Basecoat's default colours. Check it again if you change them.
