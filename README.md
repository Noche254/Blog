# Noche IQ Blog

A static blog site for **Ebooks, Tech Reviews, and PC & Mobile Wallpapers** — built to match the portfolio's design system.

## Stack
- Bootstrap 5.3.3 (CDN)
- Boxicons (CDN)
- Google Fonts — Instrument Serif + Manrope
- Plain HTML / CSS / JS

## Structure
```
Noche-Blog/
├── index.html        # Home: hero, categories, filterable posts, newsletter, about, footer
├── style.css         # Brand styling (white + purple/indigo gradient)
├── script.js         # Category filtering, smooth scroll, back-to-top
└── assets/
    ├── images/        # Blog images, ebook covers, wallpapers
    └── videos/        # Video content
```

## Adding content
- Post thumbnails live in the `.post-thumb` blocks in `index.html`. Replace the gradient background with an `<img>` referencing `assets/images/...` when you upload real images.
- Each `post-item` has a `data-category` of `ebooks`, `reviews`, or `wallpapers` — used by the filter tabs.
- Drop ebook PDFs, wallpapers, and videos into `assets/` and link to them with relative paths (e.g. `assets/images/wallpaper-4k.jpg`).

## Deploy
This is a plain static site. On Vercel, import the repo and set the **Root Directory** to this folder (or deploy this folder directly with the CLI).
