# Ruohan Ren — personal homepage

A plain static site (no Jekyll build): `index.html` + `assets/css/style.css` + `assets/js/main.js`.
The `.nojekyll` file tells GitHub Pages to serve the files as-is.

## Editing

- **Content**: everything lives in `index.html`, one `<section>` per block (About, News, Publications, …).
- **Colours / fonts**: CSS variables at the top of `assets/css/style.css`.
- **Layout**: left sidebar (photo, contact, section links) + main column; News, Publications, Experience
  and Talks share the same "date on the left" row format (`<ul class="rows">`).
- **Preview locally**: `python -m http.server 8000`, then open http://localhost:8000.
