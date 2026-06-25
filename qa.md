# N.A.W. Bathrooms Basic Site QA

Status: rebuilt basic version for standalone GitHub Pages deployment.

## Source/Facts

- PASS: Business name and Facebook description sourced from Facebook public page.
- PASS: Leeds location, Penda's Way, LS15 8HX, coordinates, bathroom remodeling category, Neil/20+ years/start-to-finish/free quote wording sourced from Nextdoor public page.
- PASS: Phone, mobile, email and service list sourced from Facebook contact-card image.
- PASS: No invented reviews, prices, guarantees, awards, accreditations, working hours or review counts.

## Required Local Blocks

- PASS: Bottom Google Maps/local SEO block present directly above footer.
- PASS: Map iframe uses business + Penda's Way + Leeds + LS15 8HX query.
- PASS: Exactly one visible Google Maps navigation CTA in map block.
- PASS: Footer includes polished icon links for phone, email, Facebook, Nextdoor and Google Maps.

## SEO/Schema

- PASS: Title, description, index/follow robots, canonical, OG tags, absolute OG image and one H1 present.
- PASS: Plumber schema includes address, geo, phone, email, area served and sameAs links.

## Image/Layout

- PASS: `image-map.md` created and updated before rebuild.
- PASS: Hero uses van for trust; gallery uses finished bathroom and real work-in-progress photos.
- PASS: No arbitrary numbered service cards.

## Verification

- PASS: Local desktop/mobile screenshot QA completed after mobile overflow fixes.
- PASS: Local HTTP returned 200.
- PASS: Live GitHub Pages returned 200 and live HTML contains business name, schema, canonical, map/contact block and OG image.
