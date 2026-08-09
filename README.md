# Mundariyt

A complete, professional static landing page for **Mundariyt** — a fictional
SaaS product website — built with plain HTML5, CSS3, and vanilla
JavaScript. No frameworks, no build step, no dependencies.

## Live Preview

Open `index.html` directly in a browser, or serve the folder with any
static file server (see below).

## Project Structure

```text
.
├── index.html   # Page markup, SEO metadata, semantic sections
├── style.css    # Responsive, mobile-first styling
├── script.js    # Navigation, scroll effects, counters, form validation
└── README.md    # This file
```

## Features

- Dark, futuristic AI-workspace aesthetic: node-based workflow graph, glowing
  blue/orange connections, glass panels, and a subtle grid background
- Responsive navbar with a mobile hamburger menu
- Hero section with primary/secondary CTAs and an animated node-graph visual
- 6 feature cards with icons and hover glow animations
- About section with a supporting visual and CTA
- Animated statistics counters with gradient text
- Full-width call-to-action panel
- Contact form with client-side validation and success/error feedback
- Footer with navigation, social link placeholders, and dynamic copyright year
- Smooth scrolling, scroll-based reveal animations, and active nav-link
  highlighting
- Semantic HTML5, Open Graph metadata, and WCAG-friendly accessibility
  (skip link, focus states, ARIA attributes, labeled form fields)

## Running Locally

No build tools or installation are required. Any static server works:

```bash
# Python
python3 -m http.server 8000

# Node (npx, no install needed)
npx serve .
```

Then open `http://localhost:8000` in your browser.

You can also open `index.html` directly by double-clicking it.

## Deployment

This site is 100% static and can be deployed as-is to:

- **GitHub Pages** — push to the repository and enable Pages on the
  desired branch/folder.
- **Netlify / Vercel** — point the deployment at the repository root; no
  build command is needed.
- Any static file host (S3, Cloudflare Pages, Surge, etc.)

All asset links use relative paths, so the site works correctly regardless
of the subdirectory or domain it's deployed under.

## Browser Support

Modern evergreen browsers (Chrome, Firefox, Safari, Edge). The JavaScript
uses feature detection (`IntersectionObserver`) with graceful fallbacks for
older browsers.
