PORTFOLIO — Saif Eddine Hambli
Open index.html (or upload the whole folder to any static host).

Files
  index.html   page, styles and scripts (plain HTML/CSS/JS, no framework)
  data.js      clients, projects, client feedback and skillWork. Edit this to add or change content.
  assets/      logos, artwork (full + thumbnail), feedback images/videos
  tools/       Python scripts for converting source archives (not needed to run the site)

Add a client by hand: copy a client object in data.js (id, name, logo, projects[] -> images[] {src,thumb,w,h}).
Add feedback: copy an object in the `feedback` array (type "text" or "video").
Add a poster or thumbnail: copy a project in data.js under skillWork (unique id, images[]).
  skillWork appears only in the skills preview (Movie Poster Design / YouTube Thumbnails), not in client galleries.

Rebuild the posters and thumbnails from the ZIP files (needs Python + Pillow; run from this folder):
  python tools/build_assets.py skill Posters_Film.zip Thumbnails_Youtube.zip
  python tools/make_data.py
This replaces the whole skillWork list, including hand edits to it.
make_data.py keeps the clients and feedback already in data.js.
Running build_assets.py without "skill" is the original v1 client conversion and uses its old hard-coded paths.

v2: Independent Works removed; new portrait; Inter + Apple Garamond (EB Garamond fallback).
v3: portrait simplified, contact icons uniform, footer copyright, balanced project grid, hero load sequence + scroll reveals.
Added Avision feedback, then the Avision avo client (12 projects); feedback unified into one grid.
v4: 8 movie posters + 22 YouTube thumbnails in the skills preview (shown uncropped); Amdjed video feedback
    replaces the Amir / Avision text entry in data.js; footer year 2027.
