# Magic Layers

A Canva-style "Magic Layers" clone that splits an image into editable, movable layers in the browser.

- **Colour split**: k-means clustering + connected components. Best for flat graphics.
- **Smart detect**: Tesseract.js finds text lines, and a DETR panoptic model (transformers.js) finds objects. Each becomes its own layer and the background is filled in behind them. Models download on first use.
- Reorder, hide, move, export a PNG or layered ZIP, and save projects to Supabase (`magic_projects` table, public `magic-layers` bucket).

Static site, no build step.
