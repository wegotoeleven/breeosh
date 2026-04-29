# Bree'øsh

A concept redesign of the Bree'øsh website, built to demonstrate the gap between their current web presence and what a brand with 50+ national food awards and clients including Liverpool FC and Avanti West Coast deserves.

The site is client-side only with no build step. Four pages share a single stylesheet and a small JavaScript file that handles scroll-triggered animations, nav behaviour, and active link highlighting.

## Prerequisites

Any static file server or web browser capable of opening local HTML files. No runtime dependencies or package manager required.

## Usage

Open `index.html` directly in a browser:

```bash
open index.html
```

Or serve the directory over HTTP (avoids any browser restrictions on local font loading):

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home — brand story, timeline, product showcase, awards |
| `compani.html` | Compani range — filled artisan brioche buns |
| `nord-pickles.html` | Nord:Pickles range — fermented salads and slaws |
| `contact.html` | Contact and sample request |

## Structure

```
breeosh/
├── index.html
├── compani.html
├── nord-pickles.html
├── contact.html
├── style.css      # global design tokens, layout, components
└── main.js        # scroll reveal, nav scroll state, hero animation
```

`style.css` defines CSS custom properties for the full colour palette and typography stack (Playfair Display, Lato, Cormorant Garamond via Google Fonts). Page-specific styles are written inline in each HTML file's `<style>` block.

`main.js` uses `IntersectionObserver` for scroll reveals and applies staggered `fadeUp` animations to hero elements on `DOMContentLoaded`.
