# Amazon Homepage Clone

A static front-end recreation of the Amazon.com homepage, built as an HTML/CSS practice project. No frameworks, no build step — just a single HTML file and a single stylesheet.

## Tech Stack

- **HTML5** — semantic-ish markup for header, hero, shop grid, and footer
- **CSS3** — flexbox-based layout, no preprocessor
- **Font Awesome 6** (via CDN) — search, location, and cart icons

## Project Structure

```
.
├── index.html        # full page markup (nav bar, category panel, hero banner, product grid, footer)
├── style.css         # all styling for the page
└── (images)          # referenced but not included — see "Required Assets" below
```

## Page Sections

| Section | Description |
|---|---|
| Navbar | Logo, "Deliver to" location, search bar with category dropdown, sign-in, returns/orders, cart |
| Category panel | "All" hamburger menu, quick links (Today's Deal, Customer Service, Registry, Gift Card, Sell), deals banner |
| Hero | Full-width banner image with a redirect message to Amazon.in |
| Shop grid | 8 promotional cards (gaming, home, fashion, kitchen, toys, etc.), each with a heading, image, and caption link |
| Footer | "Back to top" bar, four link columns (Get to Know Us, Make Money with Us, Payment Products, Help), logo bar, legal/copyright bar |

## Required Assets

`style.css` references the following image files via `background-image`, which aren't included in this snapshot — add them alongside `index.html`/`style.css` (or update the paths) before the page will render correctly:

- `Amazon-Emblem.png` (used twice — nav logo and footer logo)
- `hero.png` (hero banner)
- `gamepic.png`, `tool.png`, `dress.png`, `kit.png`, `fashion.png`, `bedding.png`, `beauty.png`, `toy.png` (the 8 shop-grid cards)

## Running Locally

No build tools required — just open `index.html` in a browser, or serve the folder with any static server for proper relative-path/CORS behavior:

```bash
# Python
python3 -m http.server

# Node (npx)
npx serve .
```

## Known Limitations / Notes

- This is a visual clone for learning purposes — links (`<a href="">`) are mostly placeholders and don't navigate anywhere real.
- Layout is built with fixed pixel widths/heights in places (e.g. `.navsearch`, `.box`), so it isn't fully responsive on smaller screens yet.
- `.border { border: border-box; }` in `style.css` is a typo (should likely be `box-sizing: border-box;` on the universal selector, and `border` removed) — worth fixing if you continue building this out.
