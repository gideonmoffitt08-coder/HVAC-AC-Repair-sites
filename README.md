# HVAC-Demos — ArcticEdge Heating &amp; Cooling

Three-tier HVAC business demo website for **ArcticEdge Heating & Cooling**, built as
self-contained, GitHub Pages–ready HTML.

## Demos

| Tier | Price | Folder | Highlights |
|------|-------|--------|-----------|
| **Starter** | $749 | [`/starter/`](./starter/index.html) | Animated AC-unit hero with pulsing cool-air vents, 3 service cards, 24/7 emergency badge, scroll fade-ins. No form/map. |
| **Standard** | $1,249 | [`/standard/`](./standard/index.html) | Temperature-gauge hero (hot→cool on load), cold-air wave dividers, 5 services, map placeholder, contact form, 3 testimonials, hamburger nav. |
| **Premium** | $2,499 | [`/premium/`](./premium/index.html) | Cinematic snowfall + heat-shimmer hero, 7 flip cards, drag thermostat dial, before/after energy-bill slider, financing calculator, testimonials carousel, quote form w/ checklist + urgency toggle, LocalBusiness schema + full SEO, sticky transparent→navy nav. |

The root [`index.html`](./index.html) is a dark-navy demo selector linking to each tier.

## Theme

- **Business:** ArcticEdge Heating & Cooling
- **Colors:** deep navy `#0A1628`, ice blue `#4FC3F7`, steel gray `#78909C`, crisp white `#F0F8FF`, accent orange `#FF6B35`
- **Fonts:** Oswald (headings), Source Sans 3 (body) — via Google Fonts
- Fully mobile responsive; no JS libraries or build step.

## Deploy

Each file is self-contained. Serve the repo root on GitHub Pages (deploy path `/HVAC-Demos/`)
or open any `index.html` directly in a browser. A `.nojekyll` file is included so the
subfolders are served as-is.
