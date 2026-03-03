# Tangwar Foods — Commercial Website

A professional, single-page marketing website for **Tangwar Foods**, a B2B fresh-cut potato supplier serving restaurants, hotels, and caterers across Kenya. The site is built with vanilla HTML, CSS, and JavaScript — no frameworks, no build tools, no dependencies.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Live Preview](#live-preview)
3. [File Structure](#file-structure)
4. [Pages and Sections](#pages-and-sections)
5. [Technology Stack](#technology-stack)
6. [JavaScript Features](#javascript-features)
7. [Color System](#color-system)
8. [Image Assets](#image-assets)
9. [Deployment](#deployment)
10. [Local Development](#local-development)
11. [Troubleshooting](#troubleshooting)

---

## Project Overview

Tangwar Foods processes fresh potatoes from contracted farms and delivers vacuum-sealed, chilled products directly to commercial kitchens on a daily cold-chain schedule. This website serves as the primary commercial landing page to convert hospitality buyers into quote leads.

**Business model:** B2B bulk supply (100 kg – 1+ tonne per week)  
**Target audience:** Restaurant owners, hotel procurement managers, catering companies  
**Primary call to action:** Request a commercial quote via form (routes to WhatsApp)  
**Geography:** Nairobi, Kenya

---

## Live Preview

Open `index.html` directly in any modern browser. No server is required for local development.

---

## File Structure

```
tangwar/
├── index.html              Main single-page application
├── styles.css              All styling (layout, components, responsive)
├── script.js               All JavaScript (carousel, form, animations)
├── COLOR_SYSTEM_GUIDE.md   Color palette documentation
├── README.md               This file
└── images/
    ├── TANGWAR LOGO.svg        Brand logo (standalone mark)
    ├── TANGWAR LOGO TEXT.svg   Brand logo with text (used in navbar)
    ├── TAN 1.webp              Hero carousel — slide 1
    ├── TAN 2.webp              Hero carousel — slide 2 / operations section
    ├── TAN 3.webp              Hero carousel — slide 3
    ├── TAN 4.webp              Hero carousel — slide 4
    ├── french fries.jpg        Product card — French Fries
    ├── potato-wedges.webp      Product card — Potato Wedges
    └── whole-potatoes.webp     Product card — Whole Peeled Potatoes
```

> **Note:** Image filenames containing spaces are referenced in HTML using URL-encoding (e.g., `TAN%201.webp`). Both `.webp` and `.jpg/.png` versions exist for some assets; the site uses `.webp` where available for performance.

---

## Pages and Sections

The site is a single scrollable page. All navigation links use smooth-scroll anchors.

### Navigation (`nav.navbar`)
- Fixed top bar with the logo, navigation links, and a "Request Quote" CTA button.
- On mobile, collapses into a hamburger menu.
- Gains an elevated shadow on scroll via JavaScript.

### Hero (`#home`)
- Full-screen background carousel cycling through four product images every 5 seconds.
- Animated statistics: Farm-to-Process time (12 h), Cold Chain temperature (4°C), and Partner Kitchens count (100+).
- Two CTA buttons: "Get Commercial Pricing" and "View Product Catalog".
- Carousel pauses on hover. Indicators allow manual slide selection.

### About / Value Proposition (`#about`)
- Three value cards: Consistent Quality, Kitchen Efficiency, Reliable Supply.

### Products (`#products`)
- Four product cards with image, cut specification, and description:
  - French Fries (Standard) — 10 mm / 12 mm, chilled
  - Potato Wedges — skin-on or skin-off
  - Whole Peeled Potatoes — ready for boiling or roasting
  - Lyonnaise / Cubes — precision-diced, stew-ready

### Operations & Food Safety (`#operations`)
- HACCP-aligned protocol highlights: sanitized processing, vacuum packaging, cold-chain delivery.

### How We Partner (process steps)
- Sequential four-step partnership flow:
  1. Account Setup
  2. Order Placement (before 4 PM for next-day production)
  3. Fresh Processing (overnight in hygiene-controlled facility)
  4. Cold Delivery (dispatched at 6 AM in refrigerated trucks)

### Sourcing (`#sourcing`)
- Full-width farm image background with overlay.
- Key statistics: 500+ partner farmers, 100% traceable supply.

### Contact & Quote (`#contact`)
- Left panel: phone/WhatsApp number, email address, headquarters location, and a direct WhatsApp chat button.
- Right panel: quote request form with fields for business name, contact person, phone, email, weekly volume estimate, and free-text message.
- On submit, form data is compiled into a formatted WhatsApp message and opened via `api.whatsapp.com`.

### Footer
- Brand description, product links, company links, and legal links.
- Copyright: Tangwar Ventures Ltd.

---

## Technology Stack

| Layer      | Technology          | Notes                                              |
|------------|---------------------|----------------------------------------------------|
| Markup     | HTML5               | Semantic elements, ARIA labels, viewport meta      |
| Styling    | Vanilla CSS         | CSS custom properties (variables), Flexbox, Grid   |
| Scripting  | Vanilla JavaScript  | ES6+, Intersection Observer API                    |
| Fonts      | Google Fonts        | Inter (body), Outfit (headings) — loaded via CDN   |
| Images     | WebP / JPEG / SVG   | WebP preferred; SVG for logos                      |

No npm, no build step, no external JavaScript libraries.

---

## JavaScript Features

All logic is contained in `script.js`. The key modules are:

**Smooth scroll navigation**  
Intercepts all `<a href="#...">` clicks and uses `window.scrollTo` with `behavior: 'smooth'`, accounting for the fixed 80 px navbar offset.

**Mobile hamburger menu**  
Toggles the `.active` class on `.nav-menu` and animates the three hamburger spans into an X shape using CSS transforms.

**Hero carousel**  
Initialized inside `DOMContentLoaded`. Cycles `.hero-slide` elements by toggling the `.active` class on a 5-second `setInterval`. Pauses on `mouseenter` and resumes on `mouseleave`. Clicking an indicator calls `showSlide(index)` and resets the timer.

**Scroll-activated navbar shadow**  
A `scroll` event listener adds a heavier `box-shadow` to `.navbar` when `pageYOffset > 100`.

**Active nav link tracking**  
A second `scroll` listener iterates over all sections and applies the `.active` class to the matching nav link based on scroll position.

**Card reveal animations**  
An `IntersectionObserver` targets `.feature-card`, `.product-card`, and `.team-card`. Each card starts at `opacity: 0; transform: translateY(20px)` and transitions in with a 100 ms stagger delay per card.

**Count-up statistics**  
An `IntersectionObserver` fires when a `.count-up` element enters the viewport. It reads `data-target` and `data-suffix` attributes, then increments the displayed value over 2 seconds using `setInterval` at 20 ms steps.

**Quote form → WhatsApp**  
On form submit, field values are assembled into a formatted WhatsApp message string using a template literal. `encodeURIComponent` handles special characters. The URL is opened in a new tab via `window.open`.

---

## Color System

The full color reference is documented in [`COLOR_SYSTEM_GUIDE.md`](COLOR_SYSTEM_GUIDE.md). The palette follows the **60-30-10 rule**:

| Role       | Color      | Hex       | Usage                                          |
|------------|------------|-----------|------------------------------------------------|
| 60% Base   | White      | `#FFFFFF` | Page backgrounds, cards, form inputs           |
| 30% Support| Green      | `#5CB85C` | Section accents, card hover borders            |
| 10% Accent | Yellow     | `#F4D03F` | CTAs, footer, carousel indicators, highlights  |
| Text/Trust | Blue       | `#1A3C8E` | Headings, primary buttons, nav links           |

CSS custom properties are declared in the `:root` block in `styles.css` and referenced throughout as `var(--variable-name)`.

---

## Image Assets

All images are stored in the `images/` directory. The site uses `.webp` format wherever available to minimize load time.

| File                       | Used In                                    |
|----------------------------|--------------------------------------------|
| `TANGWAR LOGO.svg`         | Favicon, footer brand area                 |
| `TANGWAR LOGO TEXT.svg`    | Navbar logo                                |
| `TAN 1.webp`               | Hero carousel slide 1                      |
| `TAN 2.webp`               | Hero carousel slide 2, operations section  |
| `TAN 3.webp`               | Hero carousel slide 3                      |
| `TAN 4.webp`               | Hero carousel slide 4                      |
| `french fries.jpg`         | French Fries product card                  |
| `potato-wedges.webp`       | Potato Wedges product card                 |
| `whole-potatoes.webp`      | Whole Peeled Potatoes product card         |

When uploading to a hosting platform, ensure the `images/` folder is uploaded with **identical filenames and casing**, as file lookups are case-sensitive on Linux servers.

---

## Deployment

The project is a static site and can be deployed to any hosting platform that serves HTML files.

### Shared Hosting / cPanel

1. Compress the project folder into a `.zip` archive.
2. Upload via the File Manager or FTP to `public_html/` (or a subdirectory).
3. Extract the archive.
4. Verify the directory structure matches the [File Structure](#file-structure) above.
5. Open the domain or subdirectory URL in a browser.

### GitHub Pages

1. Push the repository to GitHub.
2. In the repository settings, navigate to **Pages**.
3. Set the source branch to `main` and the folder to `/ (root)`.
4. GitHub will publish the site at `https://<username>.github.io/<repo-name>/`.

### Netlify / Vercel (Drag-and-Drop)

1. Open [netlify.com](https://netlify.com) or [vercel.com](https://vercel.com).
2. Drag the entire project folder onto the deploy area.
3. The platform will detect `index.html` and publish automatically.

---

## Local Development

No installation is required.

1. Clone or download the repository.
2. Open `index.html` in a browser.

For live-reload during editing, use the **Live Server** extension in VS Code:

1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension.
2. Right-click `index.html` in the Explorer panel.
3. Select **Open with Live Server**.

The page will auto-reload on any file save.

---

## Troubleshooting

### Carousel is not cycling

- Open the browser console (F12) and check for JavaScript errors.
- Verify that `script.js` is loading correctly in the **Network** tab.
- Confirm that `.hero-slide` elements exist in the DOM and the first has the `.active` class.

### Images are not loading

- Check the browser console for `404` errors on image paths.
- Verify filenames match exactly, including case (`TAN 1.webp` not `tan 1.webp`).
- Ensure spaces in filenames are URL-encoded in HTML (`TAN%201.webp`).
- Confirm the `images/` folder was uploaded and is in the same directory as `index.html`.

### Quote form is not opening WhatsApp

- The browser may be blocking the new tab pop-up. Allow pop-ups for the domain.
- If testing locally, the WhatsApp redirect still works — the phone number is `+254 721 278 281`.
- The form uses `api.whatsapp.com` (versus `wa.me`) for better cross-device compatibility.

### Changes are not visible after editing

- Hard-refresh the browser: **Ctrl + Shift + R** (Windows/Linux) or **Cmd + Shift + R** (Mac).
- Clear the browser cache via DevTools → Application → Storage → Clear Site Data.

### Mobile menu is not responding

- Confirm that `script.js` is loaded at the bottom of `<body>` (after the HTML elements).
- Check the console for any `null` reference errors related to `.hamburger` or `.nav-menu`.

---

## Contact

**Tangwar Ventures Ltd.**  
Nairobi, Kenya  
Sales: +254 721 278 281  
Email: sales@tangwarfoods.com  
WhatsApp: [wa.me/254721278281](https://wa.me/254721278281)
