# Sillage — Maison de Parfum

A single-page site for a fictional perfume house in Grasse. Hand-built HTML, CSS and a little vanilla JS — no frameworks, no build step, no external requests.

## What's in here

| File | Purpose |
|---|---|
| `index.html` | The page |
| `styles.css` | All styling, including the four @font-face blocks |
| `script.js` | Reveal-on-scroll, the rotating words, the counter |
| `fonts/` | Playfair Display, Inter, JetBrains Mono (woff2, latin subset) |
| `atelier-web.jpg` | The atelier photograph, colour grade baked in |

## Running it

Open `index.html` in a browser. That's it — everything it needs is in this folder.

To serve it locally: `python3 -m http.server 8000` then visit http://localhost:8000

## Palette

| | |
|---|---|
| Paper | `#F6F1E6` |
| Cream | `#FBF7EE` |
| Ink | `#171310` |
| Clay | `#A8503A` |
| Gold | `#B08A3E` |
| Forest | `#22302A` |

## Notes

Fonts are self-hosted so the page makes no requests to Google. The photograph is pre-graded rather than CSS-filtered, because filters broke compositing in some browsers and painted the image black.
