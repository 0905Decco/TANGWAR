# Tangwar Foods — Color System Guide

This document defines the brand color palette and the rules for applying it across the website. The system follows the **60-30-10 design rule** to maintain visual balance and prevent color vibration.

---

## Color Palette

### Accent — Yellow (10%)

| Token                  | Value       |
|------------------------|-------------|
| `--primary-yellow`     | `#F4D03F`   |
| `--primary-yellow-lt`  | `#F7DC6F`   |
| `--primary-yellow-dk`  | `#E6C435`   |

**Applied to:** CTA buttons, footer background, carousel indicators (active state), navigation link underlines on hover, form focus borders.

---

### Support — Green (30%)

| Token                  | Value                     |
|------------------------|---------------------------|
| `--secondary-green`    | `#5CB85C`                 |
| `--secondary-green-lt` | `#7ED67E`                 |
| `--secondary-green-dk` | `#4A9B4A`                 |
| `--secondary-green-bg` | `rgba(92, 184, 92, 0.10)` |

**Applied to:** Mission/sourcing section accents, card hover borders, form input focus borders, subtle background tints.

---

### Text / Trust — Blue

| Token                  | Value       |
|------------------------|-------------|
| `--tertiary-blue`      | `#1A3C8E`   |
| `--tertiary-blue-lt`   | `#2A4C9E`   |
| `--tertiary-blue-dk`   | `#0F2C6E`   |

**Applied to:** All headings and section titles, primary action buttons, navigation links, product card titles, text on yellow backgrounds.

---

### Base — White / Neutral (60%)

| Token             | Value     |
|-------------------|-----------|
| `--neutral-white` | `#FFFFFF` |
| `--off-white`     | `#FAFAFA` |
| `--light-gray`    | `#F5F5F5` |

**Applied to:** Main page backgrounds, card backgrounds, navbar, contact form section, form inputs. This accounts for the majority of the visible surface area on every page.

---

## 60-30-10 Rule Breakdown

| Proportion | Color         | Primary Use                                                     |
|------------|---------------|-----------------------------------------------------------------|
| 60%        | White/Neutral | Content backgrounds, cards, navbar, form inputs                 |
| 30%        | Green         | Section accents, card hover states, form focus rings            |
| 10%        | Yellow        | Footer, buttons, carousel indicators, hero overlay highlights   |

Blue is used as a type and UI color, not as a surface color, so it sits outside the 60-30-10 proportion.

---

## Spacing and White Space Strategy

White space between colored elements prevents the Yellow and Blue from creating visual vibration when placed near each other.

**Section padding:** `100px 0` (desktop), `60px 0` (mobile)  
**Card gap:** `2.5rem` minimum  
**Grid gap:** `2.5rem` minimum  

Card borders use `#F5F5F5` (light gray) at rest and transition to `var(--secondary-green)` on hover. This creates visual separation without harsh lines.

---

## Safe Color Combinations

The following pairings are approved for use throughout the UI. All others should be reviewed for contrast and vibration.

| Foreground         | Background         | Status   |
|--------------------|--------------------|----------|
| Blue text          | White background   | Approved |
| Blue text          | Yellow background  | Approved (add white text-shadow if needed) |
| White text         | Green background   | Approved |
| White text         | Blue background    | Approved |
| Yellow elements    | White background   | Approved (with adequate spacing)           |
| Yellow background  | Blue text adjacent | Avoid — separate with white space          |
| Blue background    | Yellow adjacent    | Avoid — separate with white space          |

---

## Hero Section Overlay

The hero carousel overlay uses a layered approach to blend the brand yellow with the background images without obscuring them.

- Yellow overlay: `rgba(244, 208, 63, 0.45)` – maintains brand presence
- Green blend: `rgba(92, 184, 92, 0.06)` – subtle harmonic tint
- Backdrop blur: `0.5px` – softens the edge between overlay and image
- Image filter: `brightness(0.9) contrast(1.1)` – improves text legibility over photos

---

## CSS Quick Reference

```css
/* Accent Yellow (10%) */
background: var(--primary-yellow);
color: var(--text-on-yellow);   /* typically var(--tertiary-blue) */

/* Support Green (30%) */
background: var(--secondary-green);
color: var(--white);

/* Text / Trust Blue */
color: var(--tertiary-blue);

/* Base White (60%) */
background: var(--neutral-white);
color: var(--text-primary);
```

---

## Responsive Notes

- The color hierarchy does not change on mobile.
- Section padding reduces to `60px 0` on viewports below 768 px.
- Touch targets (buttons) maintain sufficient color contrast at all sizes.
- All text-on-background combinations meet a minimum 4.5:1 contrast ratio for WCAG AA compliance.

---

Last updated: March 2026
