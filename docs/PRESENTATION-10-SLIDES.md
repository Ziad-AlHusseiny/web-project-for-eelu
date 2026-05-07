# Veloura Coffee — Project Presentation (10 Slides)

**Suggested duration:** ~10 minutes (about one minute per slide).

---

## Slide 1 — Title

**Veloura Coffee — Static Multi-Page Marketing Website**

- Academic Web Technology project — fully client-side
- Stack: HTML5, CSS3, vanilla JavaScript (no frameworks)
- Seven themed pages, one shared design system
- Responsive layout + light UI interactions

**Speaker notes:** Introduce yourself and the team briefly. State the goal: a polished brand site, not a production e‑commerce backend.

---

## Slide 2 — Concept & Goals

**What the site delivers (user-facing)**

- Brand story, products, gallery, offers, contact, and team/project page
- Clear navigation and consistent visual identity (“luxury minimal”)
- Works on desktop and mobile

**What we demonstrate (technical)**

- Classic multi-page static architecture
- Reusable CSS components and shared behavior in one JS file

**Speaker notes:** Separate “what visitors see” from “what we built to learn,” in one slide.

---

## Slide 3 — Architecture

**Inside the project**

- **Static site:** each page is a separate `.html` file
- **One stylesheet:** `css/style.css` (design tokens + components)
- **One script:** `js/main.js` (all shared interactions)
- **Assets:** `assets/images/`, optional hero video `assets/videos/hero-veloura.mp4`
- **No** backend, database, React, or Vue

**Speaker notes:** Emphasize intentional scope: fast to host, easy to grade, clear file structure.

---

## Slide 4 — Pages & Content Map

**Seven pages**

| Page | Role |
|------|------|
| `index.html` | Hero (video), highlights, best sellers, testimonials, CTAs |
| `products.html` | Product grid + category filters |
| `about.html` | Story, mission, quality, stats |
| `gallery.html` | Image grid + feature copy |
| `offers.html` | Offer cards, combos, seasonal block |
| `contact.html` | Form, contact info, hours, map placeholder |
| `team.html` | Team + academic project summary |

**Speaker notes:** Mention optional division of labor: one page per teammate if that matches your submission.

---

## Slide 5 — Navigation (“Routing”)

**How users move between pages**

- Not an SPA — **no client-side router**
- Standard links: `<a href="page.html">`; full page load per navigation
- Same **navbar** and **footer** on every page for consistency
- **`main.js`** marks the active nav item from `window.location.pathname`

**Speaker notes:** This is normal and correct for introductory web coursework; contrast with SPA routing only if asked.

---

## Slide 6 — Design System (CSS)

**Why the UI looks unified**

- **CSS variables** on `:root` — colors, spacing, typography, shadows
- **Dark theme** via `html[data-theme="dark"]` (same variable names, new values)
- **Components:** buttons, cards, grids, forms, hero (video + overlays), footer
- **Responsive:** breakpoints collapse grids and enable mobile nav
- **BEM-like classes** e.g. `navbar__logo`, `card__footer`

**Speaker notes:** Mention Google Fonts (e.g. Playfair + Lato + Inter) loaded in CSS.

---

## Slide 7 — JavaScript Features

**What `main.js` does after `DOMContentLoaded`**

- Hero video: call `play()` with empty `catch` for browser autoplay policies
- **Theme toggle:** set/remove `data-theme`, persist with `localStorage` key `veloura-theme`
- **Mobile menu:** toggle `open` on burger + link list; close on link click
- **Active nav link:** match filename to `href`
- **Product filters:** `data-filter` on buttons vs `data-category` on cards
- **Scroll reveal:** `IntersectionObserver` on `.reveal` → `.revealed`; respects `prefers-reduced-motion`
- **Contact form:** client-side validation only; `preventDefault`; mock success state (**no server submit**)

**Speaker notes:** One breath per bullet if live; this slide is dense — pause after “no server.”

---

## Slide 8 — Accessibility & Motion

**Inclusive defaults**

- Theme button uses `aria-pressed` and updates `aria-label` / `title`
- Reduced motion: disable heavy animations when user prefers less motion
- Images use `alt` text where defined

**Speaker notes:** Honest scope: we did basics, not a full WCAG audit.

---

## Slide 9 — Scope Limits & Demo

**What is intentionally mock / UI-only**

- Many CTAs use `href="#"` (e.g. “Add to Cart,” “Claim Offer”)
- Contact form does not send email or post to an API
- Map is a placeholder block

**Demo checklist**

- Toggle light/dark, reload — theme should persist
- Resize to mobile — open/close menu
- Open `products.html` — filter by category
- Open `contact.html` — show validation then mock “sent”

**Speaker notes:** Showing awareness of limits scores well in review.

---

## Slide 10 — Lessons, Next Steps, Q&A

**Takeaways**

- Shared CSS/JS scales a multi-page site without a framework
- Static HTML remains a valid, teachable architecture

**Possible extensions**

- Backend or form service for real email/API
- Cart/checkout state, product CMS, or a component/templating step
- Stronger SEO (Open Graph) and media performance (LCP)

**Closing:** “Thank you — we’re happy to open the site in the browser and take questions.”

**Speaker notes:** End on confidence; invite technical and design questions.
