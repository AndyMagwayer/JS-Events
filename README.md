# JS-Events

Source files: [index.html](index.html).

## Event delegation depends on when the script runs

The external [script.js](script.js) immediately looks up `myElement`, `myInput` and `myForm`; it has no DOM-ready guard. [index.html](index.html) loads it after the three controls. If moving the script reference into the head, retain delayed execution (for example with `defer`) and reload with the console open to verify listeners initialize after their targets exist.
