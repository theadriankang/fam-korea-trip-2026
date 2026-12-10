# Fam Korea Trip 2026

A single-page itinerary site for the family's Jeju + Seoul trip, 10–22 Dec 2026.

- `index.html` — the whole site (self-contained: fonts via Google Fonts CDN, maps via Leaflet + Esri satellite imagery / CARTO streets, both from CDN). No build step, no dependencies to install.
- Deploy: point Vercel (or any static host) at this repo with the framework preset set to **Other** — it will serve `index.html` as-is.
- To update content, edit the `openItems`, `flights`, `accommodations`, `carRental` and `DAYS` data near the top of the `<script>` block in `index.html`.

Private by request: exact Airbnb addresses, booking confirmation numbers and full legal names are intentionally left out of this file since it may end up publicly reachable once deployed.
