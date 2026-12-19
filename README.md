# Blade & Grain

A responsive, accessible multi-page website concept for a local barbershop, built with semantic **HTML5**, **CSS3**, and **vanilla JavaScript** — no frameworks, no build tools, and zero external runtime dependencies.

---

## Overview

**Blade & Grain** is a portfolio project showcasing clean front-end engineering for a local business website. The project focuses on:

* Semantic HTML5 structure and W3C-valid markup
* Responsive, mobile-first layout and typography
* WCAG-conscious accessibility and keyboard navigation
* Smooth, lightweight CSS and JavaScript interactions
* Fast loading via native lazy loading and minimal assets

---

## Project Structure

```text
blade-and-grain/
├── index.html          # Home page (hero, services, testimonials carousel, contact form)
├── cuts.html           # Filterable haircut & beard gallery
├── contact.html        # Location, opening hours, and contact details
├── style.css           # Global styles, layout, animations, and responsive breakpoints
├── app.js              # Interactive components (carousel, filters, reveal, form validation)
├── background.jpg      # Hero background image
└── images/             # Six haircut & beard showcase photos
```

---

## Core Concepts & Features

### 1. Semantic Multi-Page Architecture

* Each page (`index.html`, `cuts.html`, `contact.html`) uses landmark elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) to define clear page regions.
* A single, unique `<h1>` is placed inside `<main>` on every page (e.g., *Sharp Cuts, Timeless Confidence*, *My Cuts*, *Contact*) rather than repeating the brand logo as `<h1>` in the header.
* The brand name in `<header>` uses an anchor tag (`<a>`) linking back to `index.html` with a descriptive `aria-label`.

### 2. Responsive Design

* **Flexible Layouts:** Built with modern CSS Flexbox and CSS Grid to adapt cleanly across mobile phones, tablets, and desktop screens.
* **Fluid Spacing & Typography:** Uses responsive padding, readable line lengths, and balanced margins so content stays comfortable at any viewport width.
* **Media Scaling:** All photos scale proportionally inside their containers without distortion or horizontal overflow.
* **Mobile Navigation:** Adapts cleanly on narrower screens to keep links easy to tap and navigate.

### 3. Accessibility (WCAG-Conscious)

* **High-Contrast UI:** Dark charcoal and gold color palette tuned for clear text legibility against backgrounds.
* **Keyboard Navigation:** All interactive elements (navigation links, carousel controls, gallery filter buttons, form fields) are focusable and operable via keyboard.
* **ARIA Attributes & Live Regions:**
  * Descriptive `aria-label` attributes on icon-only controls, logo links, and section landmarks.
  * Proper `role="region"`, `aria-roledescription="carousel"`, and `aria-live="polite"` on the testimonials carousel so screen readers announce slide changes smoothly.
  * Paired `role="tab"` / `role="tabpanel"` relationships using matching `id`, `aria-controls`, and `aria-labelledby` attributes.
* **Meaningful Alternative Text:** Every gallery photo includes descriptive `alt` text explaining the haircut or beard style shown.
* **Accessible Form Validation:** Client-side validation provides clear inline feedback and status updates without relying on browser pop-up alerts.

### 4. Performance & Interactive JavaScript (`app.js`)

* **Native Lazy Loading:** Gallery images in `cuts.html` use `loading="lazy"` so the browser defers off-screen downloads until the user scrolls near them.
* **Scroll-Reveal Animations:** Service cards on `index.html` use the `IntersectionObserver` API (`threshold: 0.12`) to animate into view once as the user scrolls, then unobserve themselves to avoid unnecessary work.
* **Testimonials Carousel:** Supports Previous/Next buttons and dot indicators with synchronized active states (`is-active`, `aria-selected`, and `hidden`).
* **Filterable Cuts Gallery:** Allows visitors to filter photos by category directly in the browser without page reloads.
* **Question Form Validation:** Uses HTML5 `novalidate` with custom JavaScript validation and status messaging (ready to connect to a form backend such as Formspree, Web3Forms, or a custom API).

---

## Getting Started

Because this is a static site with no build step, you can run it locally in seconds:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/YOUR-USERNAME/blade-and-grain.git
   cd blade-and-grain
   ```
2. **Open the site:**
   * Open `index.html` directly in your browser, **or**
   * Use a local server (e.g., the **Live Server** extension in VS Code, or `python -m http.server 8000`).

---

## Connecting the Contact Form (Optional)

The **Ask a Question** form currently runs front-end validation only. To receive and reply to real client messages while keeping the site static:

1. Create a form endpoint with a service like [Formspree](https://formspree.io/) or [Web3Forms](https://web3forms.com/).
2. Add `action="YOUR_ENDPOINT_URL"` and `method="POST"` to `#question-form` in `index.html`.
3. Update `initQuestionForm()` in `app.js` to submit via `fetch()` with `new FormData(form)`.

---

## License

This project is licensed under the **MIT License**. Feel free to view, learn from, or adapt the code for your own projects with proper attribution.

---

## Author

* **Damian Filimoniuk** — [GitHub Profile](https://github.com/damianfilimoniuk)
