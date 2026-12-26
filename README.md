# VELTRIQ.AGENCY — Immersive website

A responsive, multilingual agency landing page with an interactive Three.js hero.

## Included
- English, Russian and Tajik language switcher.
- Three service pillars: Web Development, AI & Automation, Apps & Digital Products.
- Responsive navigation and mobile layout.
- Interactive Three.js sculpture with pointer-reactive motion.
- Concept explorations clearly labelled as concepts, not client case studies.
- Contact details and a project brief form.

## Run locally
Because the hero imports Three.js as an ES module, run a local HTTP server from the repository root:

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Important before production
- The current project brief form uses `mailto:`; it does not submit to a server or store enquiries.
- Add a server-side contact endpoint, input validation, rate limiting and spam protection before production.
- Three.js and Google Fonts are loaded from public CDNs.
- Verify browser compatibility, keyboard navigation, contrast, reduced-motion behavior and mobile performance.
- Portfolio tiles are explicitly concept explorations, not completed client projects.
