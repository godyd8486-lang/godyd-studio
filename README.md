# GODYD STUDIO — product hub

A static one-page hub for everything the studio has shipped: a free cognitive style test,
a free seven-day execution pack, and a $19 printable kit for a one-person office.

Live: https://godyd8486-lang.github.io/godyd-studio/

## What is in here

- `index.html` — the whole page (semantic HTML, one h1, six numbered sections)
- `styles.css` — white / light-grey editorial layout, system fonts only, 390px responsive
- `og.png` — 1200x630 share card

No JavaScript, no external fonts, no analytics, no cookies: the page makes zero requests
to other origins.

## Editing

GitHub Pages serves the `main` branch root. To change copy, edit `index.html` here and the
site rebuilds in about a minute.

## Checks

The end-to-end suite that validates this page (link targets, contrast, 390px layout, zero
external requests) lives in the studio workspace at `work/product-hub/tests/test_e2e.py`.
