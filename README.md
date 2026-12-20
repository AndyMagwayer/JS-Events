# JS-Events

Browser prototype. Source: [index.html](index.html), [script.js](script.js).

## The Enter shortcut is document-wide

The keydown listener is attached to `document`, so Enter changes the text input’s border even when focus is not inside that input. If adapting the exercise into a form with multiple controls, bind the shortcut to the intended input or check `event.target` so other controls keep their own keyboard behavior.
