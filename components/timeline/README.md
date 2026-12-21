# Timeline

A list of events in order. CSS only.

```html
<ol class="timeline">
  <li>
    <div><h3>Payment received</h3><time datetime="2026-12-21T09:15">09:15</time><p>Optional detail.</p></div>
  </li>
  <li data-status="active"><svg>…</svg>
    <div><h3>Out for delivery</h3><time>09:12</time></div>
  </li>
</ol>
```

An item gets a dot, or its icon if it starts with an `<svg>`.

| On the `<ol>` | Layout |
|---|---|
| nothing | Vertical, with the line at the start |
| `data-variant="card"` | Each entry in a bordered card |
| `data-variant="alternate"` | Either side of a centre line on wide screens, stacked on narrow ones |
| `data-orientation="horizontal"` | Left to right, scrolling sideways when it runs out of room |

## Status colours

`data-status` on an item colours its marker when [status.css](../status/README.md) is loaded. Without it, markers use `--primary`. A `not-started` item gets a hollow marker.

## Accessibility

- Use an `<ol>`, because the order matters.
- Give a horizontal timeline `tabindex="0"` and an `aria-label`, so keyboard users can scroll it.
