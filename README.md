# Spiciie – Food Delivery App (Responsive Website)

**Theme:** Food Delivery App
**Course:** Web Dev I – Lab Assignment 5 (Capstone – Responsive Website Project)
**Author:** Niyam Rajput

## Description
Spiciie is a fully responsive static food delivery website built with only **HTML5 and CSS3**. It features a custom warm cream-and-chili design, a menu with category filters, restaurant cards, offers, reviews, FAQ and a contact form.

## Sections Implemented
- Header with logo, navigation, buttons and "Skip to main content" link
- Hero with tagline, search form, stats and floating info cards
- Featured menu with category filter tabs (pure CSS, radio inputs)
- Offer banner with coupon code
- Restaurants near you
- How Spiciie works (ordered list)
- Customer reviews
- FAQ accordion (`<details>`)
- Contact form
- Footer with contact links, SVG social icons and copyright

## Layout Techniques
- **Flexbox:** header, navigation, search form, offer banner, reviewers
- **CSS Grid:** hero, menu cards, restaurants, steps, reviews, footer
- **CSS Variables** in `:root` for colors, fonts, radius and shadows
- **Relative units** (`rem`, `%`) with a root font-size
- **Transitions** (`all 0.25s ease`), hover effects, and keyframe animations (`fadeUp`, `float`)

## Breakpoints Used
| Screen | Breakpoint | Layout |
|---|---|---|
| Large desktop | `min-width: 1400px` | Larger container and font size |
| Desktop | `≥ 1025px` | 4-column menu, 2-column restaurants |
| Tablet | `max-width: 1024px` | 2-column menu |
| Small tablet | `max-width: 768px` | Single-column grids, stacked header and hero |
| Mobile | `max-width: 480px` | Stacked restaurant cards, full-width buttons |

## Accessibility
- Semantic tags: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- Meaningful `alt` text on every image
- Labels linked to all form fields
- `aria-label` on navigation and icon links
- Visible focus styles and `prefers-reduced-motion` support

## How to Run
1. Download or clone this repository.
2. Keep all images inside the `images/` folder.
3. Double-click `index.html` to open it in any browser.

**GitHub Pages link (optional):** _add your link here_

## Project Structure
```
capstone-niyam-lab5/
├── index.html
├── style.css
├── images/
├── screenshot-desktop.png
├── screenshot-mobile.png
└── README.md
```