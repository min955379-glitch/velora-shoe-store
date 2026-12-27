# VELORA — Premium Shoe Store

A premium, fully responsive shoe-brand e-commerce website demo. Built as a single static page (`index.html`) with real product photography.

> **Frontend-only demo — hardcoded data.**
> This project has **no backend, no database, and no payment API**. All 28 products, prices, and categories are hardcoded in `index.html`. Cart and wishlist are saved in the browser's local storage only. Checkout, login, and signup are demo interfaces — no real orders are placed and no data is sent anywhere.

## Screenshots (desktop)

### Home
![VELORA home page on desktop](docs/screenshots/01-home-desktop.png)

### Shop
![VELORA shop page on desktop](docs/screenshots/02-shop-desktop.png)

### Product details
![VELORA product details page on desktop](docs/screenshots/03-product-desktop.png)

### Categories
![VELORA categories page on desktop](docs/screenshots/04-categories-desktop.png)

## Features

- **28 products** with real product photos (`assets/products/p01.jpg` – `p28.jpg`)
- **Pages (hash routing, single file):** Home, Shop, Product Details, Categories, Wishlist, Cart, Checkout (demo), About, Contact, Account (demo login/signup)
- **Categories:** Running, Basketball, Lifestyle, Training, Limited
- **Search, filters, and sorting** (category, gender, price, rating, newest, price low/high)
- **Product quick view** and full product detail pages with size selection
- **Working cart** with quantity controls, subtotal/shipping/discount calculations
- **Wishlist** with add/remove
- **Coupon codes** (see below)
- **Local storage** persistence for cart and wishlist
- **Dark / light mode** toggle
- **Fully responsive:** phones (320–430px), tablets, and PCs up to 2560px
- Newsletter and contact forms with validation (demo only)
- Toast notifications, skeleton loaders, and empty states
- Accessible markup, keyboard-friendly controls, 44px+ tap targets on mobile

## Coupon codes (demo)

| Code | Effect |
| --- | --- |
| `VELORA10` | 10% off |
| `WELCOME15` | 15% off on orders over $200 |
| `FREESHIP` | Free express shipping |

Free express shipping also applies automatically on orders over $150.

## How to run / open it

No build step, no dependencies. It is plain HTML, CSS, and JavaScript.

**Option 1 — GitHub Pages (recommended for sharing):**
Enable Pages for this repo (Settings → Pages → Deploy from branch → `main` / root). The site will be served from `index.html` at the repo root, and all images load via relative paths.

**Option 2 — Local static server:**

```bash
# from inside this folder
python3 -m http.server 8000
# then open http://localhost:8000
```

**Option 3 — Open the file directly:**
Double-click `index.html`. Most features work from `file://`, but a local server (Option 2) is recommended so every image and route behaves exactly like the hosted version.

## Project structure

```
velora-shoe-store/
├── index.html                  # entire site: markup, styles, data, logic
├── README.md
├── assets/
│   ├── hero.webp               # home hero image
│   ├── runner.webp
│   ├── craft.webp
│   ├── boutique.webp
│   └── products/
│       ├── p01.jpg … p28.jpg   # one real photo per product
└── docs/
    └── screenshots/
        ├── 01-home-desktop.png
        ├── 02-shop-desktop.png
        ├── 03-product-desktop.png
        └── 04-categories-desktop.png
```

## Tech

- HTML5, CSS3 (custom properties, grid/flexbox, media queries), vanilla JavaScript
- Google Fonts: Archivo
- No frameworks, no build tools, no backend

## Notes

- Demo project for portfolio/showcase purposes. VELORA is a fictional brand; product names and prices are invented demo data.
- To make it a real store, it would need a backend (products/orders database, real checkout/payment provider, and real user accounts) — none of that is included here.
