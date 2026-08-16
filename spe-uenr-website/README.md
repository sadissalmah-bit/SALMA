# SPE UENR Student Chapter Website

A modern, responsive website for the **Society of Petroleum Engineers (SPE) Student Chapter** at the **University of Energy and Natural Resources (UENR)**, Sunyani, Ghana — built with plain HTML, CSS and JavaScript (no build step required).

Design inspiration was drawn from [SPE International](https://www.spe.org/en/) and the SPE KNUST Student Chapter, adapted into an original petroleum/energy-themed visual identity (navy, amber and teal) for UENR.

## Pages

| Page | File |
|---|---|
| Home | `index.html` |
| About the Chapter | `about.html` |
| Executive Board | `executives.html` |
| Events | `events.html` |
| Gallery | `gallery.html` |
| Membership | `join.html` |
| Contact | `contact.html` |

## Structure

```
spe-uenr-website/
├── index.html
├── about.html
├── executives.html
├── events.html
├── gallery.html
├── join.html
├── contact.html
├── css/style.css      # design system: colors, typography, components, responsive rules
├── js/main.js          # nav toggle, scroll reveal, counters, accordion, forms, lightbox
├── assets/img/logo.svg # brand mark (used as favicon too)
└── README.md
```

## Design notes

- **Fluid, 4K-ready layout**: typography and spacing use `clamp()`/relative units so the layout scales cleanly from small phones up to large 4K/high-DPI monitors; graphics are inline SVG (crisp at any resolution) rather than raster images.
- **Theme**: deep petroleum navy (`#0a1128`) with an amber (`#f2a93b`) and teal (`#17c2a4`) energy accent gradient, Poppins for headings and Inter for body text (Google Fonts).
- **No build tooling**: pure static HTML/CSS/JS — open `index.html` directly or serve the folder with any static file server (e.g. `python3 -m http.server`) or deploy straight to GitHub Pages / Netlify.

## Content to customize before launch

Search for the `EDITOR NOTE` comments in the HTML — they mark placeholder content that should be replaced with real chapter data:

- **`executives.html`** — replace placeholder officer names, initials and photos with the current executive board.
- **`gallery.html`** — swap the SVG placeholder tiles for real event photography.
- **Contact details** (topbar/footer on every page) — update the email, phone number and embedded map query in `contact.html` if needed.
- **Join/Contact forms** — currently client-side only (no backend). Wire them up to a form service (e.g. Formspree, Google Forms) or a `mailto:` action.

## Sources used for chapter facts

Chapter history and achievements referenced on this site (founding year, SPE Ghana Section affiliation, 2022 Petrobowl result, 2023 Best Student Chapter award) are drawn from public UENR reporting — verify and update figures with the current executive board before publishing.
