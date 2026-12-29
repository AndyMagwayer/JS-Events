# JS-Events

Source: [index.html](index.html).

## Distinguish bubbling mouseover from element entry

[script.js](script.js) listens for `mouseover` on `myElement`, which also fires when the pointer enters descendants. In the current text-only [index.html](index.html) that distinction is not visible. If adding nested icons or text spans, compare a counter on the listener while moving between descendants; use `mouseenter` if only the boundary of the whole element should trigger the change.
