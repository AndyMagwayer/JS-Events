# JS-Events

## Why the demo can show two borders at once

With [the demo](index.html) open, focus the form’s empty name field and press Enter. The document-level key handler colors the separate input green; the form handler can also color the form red. After submitting a non-empty name, the previous red border is not cleared by [the script](script.js). This makes the example useful for separating keyboard event scope from form state.
