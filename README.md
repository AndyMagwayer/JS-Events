# JS-Events

Browser prototype. Source: [index.html](index.html), [script.js](script.js).

## Hover behavior is one-way

The mouseover handler in [script.js](script.js) sets the element’s text color to blue, with no mouseout handler to restore it. If you intend to demonstrate a temporary hover effect, compare the state after the pointer leaves; a CSS `:hover` rule can express both states without extra listeners.
