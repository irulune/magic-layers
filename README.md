# Magic Layers

A Canva-style "Magic Layers" clone: drop in a flat image and it is split into separate, movable layers
(k-means colour clustering + connected-component cutouts, all in the browser). Reorder, hide, move,
export a PNG or a layered ZIP, and save projects to Supabase (table `magic_projects`, public bucket `magic-layers`).

Static site: no build step. Deploy `index.html` anywhere (Vercel, GitHub Pages).
