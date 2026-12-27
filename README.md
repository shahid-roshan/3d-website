# Hazara Café & Bakery — Interactive 3D Dollhouse

An isometric cutaway 3D dollhouse of a Hazara café & bakery, built with
procedural Three.js geometry — no model files. Inspired by the dollhouse
business-shop format: roof off, every room visible, dark snowy exterior,
warm interior.

**Live:** https://shahid-roshan.github.io/3d-website/

## Features
- Two-storey cutaway: Café + Bakery below, Fireside Lounge + Terrace above
- Left scene toggles that visibly change the scene: Lights, Neon sign,
  Open door, Fireplace, Coffee steam, Snowfall
- Bottom room tabs (Overview / Café / Bakery / Lounge / Terrace) that
  fly the camera room to room
- Top modes: All rooms / Walk (slow orbit) / Plan (top-down)
- "Plan your visit" reservation modal
- Drag to orbit, scroll to zoom, fully responsive

## Tech
Three.js (orthographic isometric camera) · HTML · CSS · JavaScript

## Run locally
Open `index.html` with any static server, e.g. `npx serve .`

## Professional site layer (Dec 2026)
- Scrollable site below the 3D hero: full menu with PKR prices (category
  tabs), CSS/SVG gallery cards (no external images), testimonials,
  contact/visit panels and footer
- SEO: meta description/keywords, Open Graph, Twitter card, canonical,
  CafeOrCoffeeShop JSON-LD with menu prices and opening hours
- Loading screen, skip link, ARIA switches/tabs/dialog, focus trap in the
  reservation modal, prefers-reduced-motion support, rendering pauses
  when the hero is off-screen
- Café concierge chat: free, client-side, no API key. Answers menu,
  prices, timing, location and reservation from the same data that renders
  the menu; detects Roman Urdu vs English; recommends by mood/budget;
  says "confirm nahi" for anything not on the site. Reservation form is
  a demo and says so.
- Deep links: `?room=cafe`, `?mode=plan`, `?chat=1`, `?section=menu`,
  toggles e.g. `?door=1&lights=0`
- Screenshots: `screenshots/pro-desktop-1366.png`,
  `pro-mobile-390.png`, `pro-menu-1366.png`, `pro-chat-mobile-390.png`
