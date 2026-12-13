# DOM event walkthrough

Open [index.html](index.html) to run the event exercise. Each row maps one visible action to its handler in [script.js](script.js).

| Action | What changes |
| --- | --- |
| Move the pointer over the demo element | Its text turns blue and stays blue. |
| Press Enter while focused on the standalone input | The input receives a green border; the handler listens on the document. |
| Submit the separate form with an empty name | The form receives a red border. The handler cancels native submission, so the page does not reload. |

Reload between cases if you want to see the original styles again. No server receives the form.
