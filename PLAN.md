# Sri Saraswathi Hotel — plan

Kind: place (a restaurant people come to). What is sold: South Indian food — parotta, biriyani, chicken, beef and egg specials — from the client's live menu at https://srisraswathihotel.netlify.app (Netlify site srisraswathihotel). Main action: See the menu. Buyer: a hungry visitor in Nazareth, Thoothukudi, Tamil Nadu choosing where to eat.

## Design direction (redesigned after the first draft)
The first draft followed the taste-skill's strict 1-screen-per-section rules, which produced a basic page with large empty gaps. The redesign is an editorial restaurant landing page: a full-bleed hero, a marquee strip, an about section with a photo collage, a signature-dishes grid, a dark menu section with category filters and live search, an FAQ, a visit card with an embedded map, and a footer. No empty screens: every section has content and photographs.

## SEO and search phrases (woven into the title, H1, leads, FAQ, alt text and Restaurant/FAQPage schema)
- "parotta in Nazareth" — H1 and hero lead
- "best parotta in Nazareth" — about section heading and FAQ
- "experienced parotta master in Nazareth" — master section heading, FAQ, meta description, schema
- "paratta menu in Nazareth" — menu section heading, photo alt text, meta keywords, schema keywords (visible text uses the standard spelling "Parotta menu in Nazareth")
- "parotta hotel nazareth" — meta keywords, schema keywords
- Address printed as Nazareth, Thoothukudi, Tamil Nadu (no street was given, so no street is invented)

## Menu (14 dishes, all from the client's live menu)
Parotta ₹15, Poricha Parotta ₹15, Kothu Parotta ₹100, Chicken Kothu Parotta ₹170, Beef Kothu Parotta ₹200; Chicken Biriyani ₹100 (seeraga samba), Empty Biriyani ₹80; Chicken 65 ₹60, Chicken Chukka ₹70, Beef Chukka ₹100; Kalaki ₹20, Omelette ₹15, Half Boil ₹15, One Side Egg ₹15.

## Sections
- Hero: full-bleed kothu parotta photograph, H1 "Parotta in Nazareth, fresh off the tawa", chips with prices, two CTAs.
- Marquee strip (decorative, aria-hidden) with dish names and prices.
- About: photo collage (parotta + biriyani) with ₹15 badge, copy about the best parotta in Nazareth, stats, CTA.
- Signature: 3 linked cards (Chicken Kothu Parotta, Seeraga Samba Chicken Biriyani, Beef Chukka) with prices.
- Menu: dark section, category filter buttons, search box, 14 dish cards with photos, prices, veg/non-veg/egg dots, order links.
- Master: photo + copy about the experienced parotta master, three check items.
- FAQ: 4 questions with the search phrases, accordion.
- Visit: address card (Nazareth, Thoothukudi) with assumed hours (data not given by the client, marked assumed in the visit card text), embedded OpenStreetMap, "See the area" link.
- Footer: name, columns, legal row, photo credits.

## Photographs
All 14 are the client's own menu photographs, downloaded from its Netlify menu site, optimised (resized, no upscaling, converted to WebP, 1.3 MB total). Each used once. No stock photos, no invented reviews or quotes.

## Assumed facts (marked for the client to confirm)
- Opening hours: Monday to Sunday 7:00 AM to 10:00 PM (the client did not provide hours).
- Address: only town and district (Nazareth, Thoothukudi) — no street, phone, email or company details were given, so none are invented or printed.

## Quality
- Lighthouse: Accessibility 100, Best Practices 100, SEO 100, Agentic Browsing 100 (desktop and mobile).
- copy-lint: 0 FAIL, 0 WARN.
- All 14 dish photographs load (200) and have intrinsic dimensions to prevent layout shift.
- No console errors, no 404s, no broken images.
- Responsive: 390, 768, 1024, 1440 tested; mobile menu sheet and mobile action bar work.
- Reduced motion respected; focus rings visible; skip link present.