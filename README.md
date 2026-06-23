# Home Quality Solutions — Premium AI Demo Site

A premium, AI-media-rich demo rebuild of a family-owned Dallas roofing brand: warm, bilingual (English / Spanish), and built around real insurance-claim advocacy.

**Live demo:** https://home-quality-solutions.vercel.app _(goes live after deploy)_

---

## What this is

This is a **demo concept rebuild** of Home Quality Solutions, a family-owned Dallas-Fort Worth roofing company known for working directly with homeowners' insurance companies on storm and hail claims. It is **not** the company's live website. It reimagines the brand as a fast, conversion-focused, AI-media-rich static site that keeps everything real about the company (rating, reviews, certifications, the one real working video) and clearly labels everything that is AI-generated for the demo.

The build leans into the brand's single biggest differentiator: it is **genuinely bilingual**. English and Spanish are woven throughout — a "Hablamos Español" trust chip, "Inspección gratis" CTAs, Spanish reviews in the wall, and a Spanish FAQ line.

## Features

| Feature | Detail |
|---|---|
| Multi-page site | Home, About, Services, Projects, Reviews, Videos, Team, Service Areas, Contact |
| Live-look Google Reviews | 4.9 ★ · 116 reviews, real review text, carousel — linked to the company's real Google profile |
| Certifications marquee | BBB Accredited A+ (since 2024), Google 5★, Yelp 5★, Facebook 5★, "Se habla español", 255+ projects — honest, no fabricated manufacturer badges |
| AI inspection assistant | Bilingual modal flow: issue → address → urgency → insurance → photo → contact |
| Instant estimate | Roof size × material → ballpark range → book |
| 3D roof + damage map | Tappable hotspots and a shingle-color selector |
| Storm / hail / insurance funnel | 4-step claim-advocacy flow, the brand's core strength |
| Before / after slider | Drag-to-compare real job results |
| YouTube | One real company working video (`OqS5Rb1TbAY`), embedded privacy-friendly via youtube-nocookie |
| Fully responsive | Mobile-first, iOS safe-area aware, 44px+ tap targets, lazy-loaded media |
| SEO + AEO | Per-page titles/descriptions, canonical, Open Graph + Twitter cards, and JSON-LD: RoofingContractor, WebSite, FAQPage, VideoObject, BreadcrumbList |

## Tech

- Static **HTML / CSS / JS** — no framework, no build step.
- **Google Fonts** only (Baloo 2 + Nunito Sans).
- Deploys on **Vercel** as a zero-config static site (`index.html` at repo root).
- Opens by double-clicking `index.html`.

## Project structure

```
.
├── index.html          # Home
├── about.html          # Story + FAQ (FAQPage schema)
├── services.html       # Roofing + home services
├── projects.html       # Before/after + tagged gallery
├── reviews.html        # Full review wall (4.9★ / 116)
├── videos.html         # Real working video + AI clips (VideoObject schema)
├── team.html           # Owners + AI-labeled crew
├── areas.html          # DFW service areas
├── contact.html        # Form, phone, hours, map
├── robots.txt
├── sitemap.xml
├── assets/
│   ├── site.css
│   └── site.js
└── media/              # Logo, favicons, images, video clips
```

## Run locally

```bash
# simplest: just open the file
open index.html

# or serve it
npx serve .
```

## Deploy

Zero-config static deploy on Vercel — point Vercel at this repo, no build command, output is the repo root. Any static host works the same way.

## Brand

- **Palette:** welcoming blue `#1E5FA8` / deeper blue `#154A82`, warm amber CTA `#F0A227` / deep amber `#D6861B`, ink `#18222E`, warm cream surface `#FBF6EE`.
- **Type:** Baloo 2 (friendly rounded display) + Nunito Sans (humanist body).
- **Voice:** warm, family-owned, genuinely bilingual.

## Integrity & demo disclaimer

- This is a **demo concept**, not Home Quality Solutions' live website.
- **AI-generated imagery** (team portraits, some crew/ambient clips) is labeled in-page and should be replaced with real photography for a live site.
- **Reviews are real** and link to the company's actual Google profile; the rating (4.9 ★ / 116) matches what the company displays.
- **No fabricated certifications** — only badges the real company actually shows (BBB, Google, Yelp, Facebook). No GAF / Owens Corning / CertainTeed.
- **Financing and specific warranty terms** are marked _verify_ where the real company has not published terms.
