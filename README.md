# Jaseem Abbasi | Portfolio & Case Studies

Personal portfolio and case study website for **Jaseem Abbasi**, Technical Project Manager, Delivery Manager, and Certified ScrumMaster® (CSM). Built with Astro as static HTML with plain CSS and minimal vanilla JavaScript.

![The theme's homepage: a large Space Grotesk name, a portrait card with an availability badge, and a client logo strip, on a lime, ink and off-white palette](public/preview.png)

![The theme's homep**Live Site:** [https://thejaseemabbasi.com/](https://thejaseemabbasi.com/)
**Repository:** [https://github.com/thejaseemabbasi/jaseem-portfolio-main](https://github.com/thejaseemabbasi/jaseem-portfolio-main)

---

## Features

- **Astro 7, static output.** Every route is prerendered at build time. No adapter, no server runtime.
- **No UI framework.** Built with Astro components, plain CSS custom properties, and ~5 KB of vanilla JavaScript on the heaviest page (~2 KB gzipped).
- **Twelve page routes.** Home (`/`), About (`/about/`), Services (`/services/` + detail), Work (`/work/` + case study), Journal (`/journal/` + article), Contact (`/contact/`), Privacy (`/privacy/`), Terms (`/terms/`), and a custom 404, plus `rss.xml`, `robots.txt`, and `sitemap-index.xml`.
- **Typed content collections.** Case studies (`src/content/projects/`), service offerings (`src/content/services/`), and journal posts (`src/content/blog/`) are validated with typed frontmatter schemas in `src/content.config.ts`.
- **Multi-category work filtering.** `/work/` dynamically builds filter chips from the active project categories (`Website`, `Enterprise CMS`, `Game`, `Mobile App`, `Blockchain`, `SaaS`) with an `aria-live` result count.
- **Case studies with measurable outcomes.** Each project includes results metrics, client metadata, services, tooling, external project links, and a next-project link.
- **Journal & AI operations writing.** Includes categories, tags, reading time, an RSS feed, and `BlogPosting` structured data.
- **Interactive contact form.** Connected to Formspree via `fetch` with a native `<dialog>` Thank You confirmation popup and automatic form reset.
- **Custom brand kit & photography.** Upright `JA` monogram favicon, light/dark header and footer logos, studio portraits, and custom WebP project covers stored locally.
- **Accessible by construction.** Skip link, visible `:focus-visible` rings, native `<details>` FAQ accordion, keyboard-operable mobile drawer, single `h1` per page, and WCAG AA verified contrast.
- **Works without JavaScript & respects motion preferences.** Core content, FAQ accordions, and navigation degrade cleanly; animations opt in under `prefers-reduced-motion: no-preference`.
- **Self-hosted variable fonts.** Local WOFF2 font files (Space Grotesk & Inter Tight) with zero external font CDN requests.
- **Built-in SEO.** Canonical URLs, Open Graph, Twitter cards, JSON-LD (`Person`, `WebSite`, `BlogPosting`, `BreadcrumbList`), generated sitemap, and `robots.txt`.

---

## Tech Stack

| Layer | Choice |
| :--- | :--- |
| Framework | Astro 7.3 |
| Language | TypeScript (strict) |
| Styling | Plain CSS with custom properties (no preprocessor or utility framework) |
| Content | Astro Content Collections (Markdown) |
| Integrations | `@astrojs/sitemap`, `@astrojs/rss` |
| Tooling | `@astrojs/check` for type checking |
| Hosting & CI/CD | GitHub + Hostinger automated deployments |

---

## Requirements

- **Node.js 22.12+** (Node 22.19+ or 24+ recommended)
- **npm 9.6.5+** (or pnpm / yarn / bun)

---

## Installation & Scripts

```bash
git clone [https://github.com/thejaseemabbasi/jaseem-portfolio-main.git](https://github.com/thejaseemabbasi/jaseem-portfolio-main.git)
cd jaseem-portfolio-main
npm install

Command,Purpose
npm run dev,Start local dev server at http://localhost:4321
npm run build,Build static production output to dist/
npm run preview,Preview the built dist/ output locally
npm run check,Run astro check for TypeScript and template diagnostics
npm run sync,Regenerate content collection types

`├── astro.config.mjs        # Site URL ([https://thejaseemabbasi.com](https://thejaseemabbasi.com)), trailing slashes, sitemap
├── public/
│   ├── fonts/              # Self-hosted WOFF2 fonts
│   ├── images/             # Optimised WebP portraits, project covers, logos, badges, OG card
│   ├── favicon.svg         # JA monogram favicon
│   └── site.webmanifest
└── src/
    ├── config/site.ts      # Central site metadata, contact info, social links, SEO defaults
    ├── content.config.ts   # Collection schemas (projects, services, blog)
    ├── types.ts            # Shared TypeScript interfaces
    ├── content/
    │   ├── projects/       # Case studies (Markdown)
    │   ├── services/       # Service pages (Markdown)
    │   └── blog/           # Journal articles (Markdown)
    ├── data/               # Typed lists (navigation, highlights, stats, toolkit, testimonials, FAQ, etc.)
    ├── layouts/
    │   ├── BaseLayout.astro    # <head>, header, footer, global scripts
    │   └── PageLayout.astro    # BaseLayout + inner page header & breadcrumbs
    ├── components/
    │   ├── home/           # Homepage and About section components
    │   ├── cards/          # Work, post, service, and testimonial cards
    │   ├── art/            # Inline SVG artwork
    │   ├── icons/          # Custom 29-icon SVG sprite
    │   └── *.astro         # Header, Footer, Button, Seo, ContactForm, etc.
    ├── lib/                # Date helpers, JSON-LD schema builders
    ├── pages/              # File-based routes
    └── styles/
        ├── global.css      # Imports all stylesheet layers
        ├── fonts.css       # @font-face declarations
        ├── tokens.css      # Colours, typography, spacing, radii
        ├── base.css        # Reset, base elements, type scale
        ├── components.css  # Buttons, chips, section headings, reveal rules
        ├── sections.css    # Homepage and landing section styles
        └── pages.css       # Inner-page styles (case studies, prose, contact form)
```

Content & Architecture
Long-form entries with their own URLs (case studies, services, journal posts) live as Markdown files in src/content/ and are validated by src/content.config.ts.

Short, repeating data lists (navigation, client logos, stats, toolkit, process stages, education/certifications, client testimonials, and FAQs) live as typed TypeScript arrays in src/data/.

Key Configuration Files
src/config/site.ts: Stores site title, author, role, bio, email (thejaseemabbasi@gmail.com), phone, location, availability line, social links, logo paths (header-logo.webp & footer-logo.webp), and Formspree endpoint.

src/styles/tokens.css: Holds the colour palette (#c8f14d lime accent, #101110 ink/charcoal, #f4f4f0 off-white shell), font tokens, spacing, and border radii.

src/data/navigation.ts: Controls primaryNav, mobileExtraNav, and footerNav. All internal links use trailing slashes (trailingSlash: 'always').

src/pages/index.astro & src/pages/about.astro:

The homepage renders: Hero, TrustedStrip, Collaborate, StatsBand, About, Services, Toolkit, Work, Testimonials, Journal, Faq, and Cta.

Process and Awards (Education & Certifications) are displayed on /about/.

Other src/data/ modules:

highlights.ts: Hero, Collaborate, About, and CTA copy

clients.ts: Trusted strip client links and favicons

stats.ts: Metric counters and band headline

toolkit.ts: Delivery, Agile, CMS, and AI operations toolset

process.ts: 4-stage delivery cadence (shown on /about/)

awards.ts: Education and certifications list (shown on /about/)

testimonials.ts: Verified LinkedIn client & leadership recommendations

faq.ts: FAQ accordion items


Adding Content
Adding a Project Case Study
Create src/content/projects/my-project.md (accessible at /work/my-project/):

YAML
---
title: Project Name
client: Client Name
year: '2026'
category: ['Enterprise CMS', 'SaaS']   # Website | Enterprise CMS | Game | Mobile App | Blockchain | SaaS
excerpt: One-line summary shown on cards.
description: Meta description for search and social previews.
image:
  src: /images/my-project.webp
  alt: Descriptive alt text
  width: 900
  height: 675
services: ['Program delivery', 'Scrum execution']
technologies: ['Sitecore', 'Azure DevOps']
results:
  - value: '30%'
    label: Faster delivery cycle
externalUrl: [https://example.com](https://example.com)
featured: true
order: 1
draft: false
---
Adding a Journal Post
Create src/content/blog/my-post.md (accessible at /journal/my-post/):

YAML
---
title: Post Title
description: Short summary for cards and meta tags.
pubDate: 2026-07-22
category: AI Operations
readingTime: 5 min read
author: Jaseem Abbasi
tags: ['ai-ops', 'automation']
image:
  src: /images/my-post.webp
  alt: Descriptive alt text
  width: 800
  height: 550
featured: false
draft: false
---
Adding a Service
Create src/content/services/my-service.md (accessible at /services/my-service/):

YAML
---
title: Service Name
icon: layers
number: S/06
excerpt: Short summary shown on the service card.
description: Meta description.
tags: ['Delivery', 'Governance']
features:
  - Deliverable or capability item
process:
  - title: Stage Name
    body: Stage description
ctaLabel: Ask for a scope
order: 6
draft: false
---
Contact Form & Deployment
Contact Form: Configured via contact.formEndpoint in src/config/site.ts (Formspree). Submissions run via fetch in src/components/ContactForm.astro, open a native <dialog> confirmation modal on success, and reset the form. Includes a _gotcha honeypot field for spam protection.

Deployment: Connected to Hostinger from the main branch (npm run build outputs static files to dist/).

Accessibility & Performance
Accessibility: Skip link to <main id="main">, visible :focus-visible outlines, native <details> FAQ panels, keyboard-accessible nav drawer with Escape handling, aria-live filter counts, and WCAG AA contrast ratios.

Performance: Zero third-party tracking scripts or font CDNs, pre-sized local WebP images with explicit width/height, lazy-loaded below-the-fold media, and fetchpriority="high" on the hero portrait.

Contact
Portfolio: https://thejaseemabbasi.com/

LinkedIn: https://www.linkedin.com/in/jaseemabbasi/

Email: thejaseemabbasi@gmail.com
