# Christmas Card Preview

A standalone, single-file HTML page for picking a card model, filling in the recipient/sender/message, and getting a quick summary to hand off to Claude for generating the final card (via the `euk-christmas-card` skill).

`index.html` is fully self-contained — fonts and reference images are embedded as base64 data URIs, so it has no external dependencies and can be opened directly in a browser or hosted as a static page (e.g. GitHub Pages).

`source/` holds the original reference PNGs used to build the two model thumbnails (`preview-santa.png`, `preview-snow-corner.png`), kept here for future edits — they aren't needed to run `index.html` itself.

This page only shows a static reference image per model; it does not render the actual card. The real PNG is generated from the templates in `euk-christmas-card/assets/<style>/template.html`.
