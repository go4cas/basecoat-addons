# Stepper

Numbered steps, with Back and Next buttons.

```html
<form class="stepper" aria-label="Create a shipment">
  <ol>
    <li aria-current="step"><div><h3>Sender</h3><p>Who is shipping</p></div></li>
    <li><div><h3>Recipient</h3><p>Where it goes</p></div></li>
  </ol>
  <section aria-label="Step 1: Sender">…</section>
  <section aria-label="Step 2: Recipient" hidden>…</section>
  <footer>
    <button type="button" class="btn" data-variant="outline" data-step="prev">Back</button>
    <button type="button" class="btn" data-step="next" data-finish-label="Create shipment">Next</button>
  </footer>
</form>
```

- `aria-current="step"` marks the current step, and `data-state="complete"` a finished one.
- `data-orientation="vertical"` on the `.stepper` stacks the steps.
- `data-finish-label` is the Next button's text on the last step (default "Finish").

To show progress only, leave out the `<section>`s and `<footer>` and set the states yourself. That needs no JavaScript.

## JavaScript

Load `stepper.js` after Basecoat's JavaScript. It shows one `<section>` at a time, starting at the current step.

| | |
|---|---|
| `element.goTo(index)` | Go to a step, counting from 0 |
| `stepper:change` event | The step changed; `event.detail.index` is the new one |
| `stepper:finish` event | Next was pressed on the last step |

Both events bubble. The stepper doesn't validate fields or submit the form: do that in your own code.

## Accessibility

Back and Next move focus to the new step's `<section>`, so give each one an `aria-label`.
