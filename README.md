# Nova Living — furnished apartments demo (US market)

A single-page demo website for a furnished-apartment rental service aimed at the US market. Built for outreach to US property owners and guests.

## What's inside

- hero with an offer and a search bar
- 9-apartment catalog with photos, monthly price and specs
- filters: size, city, price sort
- "How it works" (3 steps), "Why Nova" (included amenities)
- "For property owners" section — the owner-facing pitch
- reviews, FAQ, footer

Fully responsive (desktop + mobile), English, prices in USD. Works without JavaScript — filters degrade gracefully.

## How to view

`index.html` is fully self-contained (images inlined as base64). Open it in a browser, or visit the GitHub Pages URL.

## Structure

- `src/index.html` — source with `{{IMG:apt-XX}}` placeholders
- `assets/` — stock interior photos
- `build.js` — builds `index.html`, inlining images as base64
- `og.jpg` — social preview

## Disclaimer

All properties, prices, contacts and names are fictional. Photos are stock images. This is a demo, not a real business.
