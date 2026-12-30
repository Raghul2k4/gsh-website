# Sri Saraswathi Hotel — Nazareth

A fast, accessible, SEO-focused static website for **Sri Saraswathi Hotel**, a South Indian restaurant in Nazareth, Thoothukudi district, Tamil Nadu, India. Famous for flaky parotta fresh off the tawa by an experienced parotta master, plus seeraga samba chicken biriyani, Chicken 65, beef chukka and egg specials.

- **Live site:** https://srisraswathihotel.netlify.app/
- **Alternate URL:** https://saraswathi-hotel-nazareth.netlify.app
- **Repository:** https://github.com/Raghul2k4/gsh-website

## Highlights

- Single-file, dependency-free static site (`index.html`) — no build step.
- Editorial restaurant landing page: full-bleed hero, marquee strip, about collage, signature dishes, dark menu section with category filters + live search, FAQ accordion, visit card with embedded OpenStreetMap, footer.
- All 14 dishes come straight from the client's live menu, each with its own photo (WebP, ~1.3 MB total).
- Lighthouse scores of 100 for Accessibility, Best Practices, SEO and Agentic Browsing (desktop + mobile).
- Mobile-first responsive layout (tested at 390 / 768 / 1024 / 1440 px), mobile menu sheet and mobile action bar.
- Reduced motion respected, visible focus rings, skip link, semantic HTML.
- Local SEO: Restaurant + FAQPage JSON-LD, sitemap, robots.txt, llms.txt, Open Graph / Twitter cards.

## Menu

| Dish | Price (₹) |
| --- | --- |
| Parotta | 15 |
| Poricha Parotta | 15 |
| Kothu Parotta | 100 |
| Chicken Kothu Parotta | 170 |
| Beef Kothu Parotta | 200 |
| Chicken Biriyani (seeraga samba) | 100 |
| Empty Biriyani | 80 |
| Chicken 65 | 60 |
| Chicken Chukka | 70 |
| Beef Chukka | 100 |
| Kalaki | 20 |
| Omelette | 15 |
| Half Boil | 15 |
| One Side Egg | 15 |

## Project structure

```
.
├── index.html                 # the whole site (HTML + CSS + JS)
├── llms.txt                   # machine-readable summary for AI agents
├── robots.txt                 # crawl rules
├── sitemap.xml                # XML sitemap
├── favicon.svg                # site icon
├── google77b2425650761775.html # Google Search Console verification
├── assets/
│   └── photos/                # 14 dish photos (WebP) + img/
├── _legacy/                   # earlier taste-skill draft (kept for reference)
├── PLAN.md                    # original design + SEO plan
└── .gitignore
```

## Tech stack

- Plain HTML, CSS and vanilla JavaScript — no framework, no bundler.
- Google Fonts (Fraunces + Hanken Grotesk) with local fallbacks.
- OpenStreetMap embed for the location map.
- Netlify for hosting (auto-deploy from `main`).

## Running locally

No build step required. Just open `index.html` in a browser, or serve the folder with any static server:

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000`.

## Deployment

The site is deployed on Netlify. Pushing to `main` triggers a redeploy. To deploy manually:

```bash
netlify deploy --prod
```

## SEO & search phrases

Target phrases woven into the title, H1, leads, FAQ, alt text and schema:

- "parotta in Nazareth"
- "best parotta in Nazareth"
- "experienced parotta master in Nazareth"
- "paratta menu in Nazareth"
- "parotta hotel nazareth"

## Assumed facts (to be confirmed by the client)

- Opening hours: Monday to Sunday, 7:00 AM to 10:00 PM.
- Address: town and district only (Nazareth, Thoothukudi) — no street, phone, email or company details were provided, so none are invented.

## License

All photographs are the client's own menu photographs. Code © Raghul2k4. All rights reserved.