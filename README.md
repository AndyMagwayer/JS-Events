# JS-Events

Browser prototype. Source: [index.html](index.html), [script.js](script.js).

## Submitting does not send the form

The `submit` handler in [script.js](script.js) calls `preventDefault()` even when the name is filled. For this exercise test the visual outcome, not a page transition or network request. Adding a submit button alone will not turn the example into a data-collection form.
