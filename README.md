# Lighter Ops developer docs

Public API reference and guides, published with GitHub Pages.

- `openapi.json` is generated from the platform code (`backend/scripts/export_openapi.py`) and updated by a
  pull request from the platform's CI. Don't edit it by hand.
- `reference.html` renders it with Redoc. `guides/` are Markdown, rendered by Jekyll.

Preview locally: any static server, e.g. `python3 -m http.server`, then open `/reference.html`
(Markdown pages render only on GitHub Pages).

License: Apache-2.0.
