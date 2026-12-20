<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## Project: Gandhampalli Bricks Website (bricksmart)

### Business context (real business)
- Temporary website brand: **BricksMart**. Final brand name is not finalized.
- Business type: brick manufacturing and building materials supply.
- Manufacturing location: **Gandhampalli, Telangana, India**.
- Products: **Clay bricks, Cement bricks, Interlocking bricks, Clay tiles**.
- Delivery enquiry locations: **Kothagudem, Mahabubabad, Khammam, Warangal** (Telangana).
- Primary enquiry channel: **WhatsApp**.

### Non-negotiable business rules
- **Never invent/fabricate** business facts: prices, dimensions, strength ratings, lab/test results, certifications, business history, production capacity, testimonials, Google reviews, awards, phone numbers, delivery guarantees, delivery timelines.
- If information is unavailable, use a clearly marked placeholder or omit it.
- State clearly when delivery availability, transport costs, and minimum quantities must be confirmed with the business.
- Keep **brand name** configurable (single source of truth).
- Keep **WhatsApp number** configurable (env/config; placeholder until provided).
- Keep temporary images easy to replace; never present stock/unrelated images as real factory/product photos.

### Product/content truthfulness
- Use only verified/genuine product information. Do not invent technical specifications.
- Product/LocalBusiness structured data must include only genuine required information. **No fabricated review/rating schema**.
- Testimonials/reviews: do not create fake ones.

### Design direction (premium, non-generic)
- Premium architectural materials brand aesthetic (modern editorial + construction material photography + natural earthy identity).
- No generic starter template / no basic navbar-hero-3-cards layout.
- No traditional header or traditional footer. Use a distinctive composition with elegant on-page navigation/access to key sections.
- Color starting point: Warm Ivory `#F6F2EA`, Deep Charcoal `#202522`, Burnt Terracotta `#B85C3B`, Soft Sand `#DED2C1`, Muted Sage `#77816B`, Copper Accent `#D18A65` (refine only if cohesive).
- Strong typography hierarchy, spacious layout, refined shadows/borders, premium product presentation.
- Must look excellent on mobile/tablet/desktop.

### Motion (Framer Motion)
- Use Framer Motion for polished, purposeful animations (hero reveals, staggered text, scroll reveals, subtle parallax, hover/tap, transitions).
- Smooth, natural, not distracting. Respect `prefers-reduced-motion`. Optimize for mobile/performance.
- No unnecessary animation libraries; no decorative-only motion that hurts UX.

### SEO + content requirements
- Follow the provided SEO formula: intent-mapped keywords (primary/secondary/tertiary/local/semantic/PAA/autosuggest-informed), no stuffing.
- Major SEO landing pages: aim for 2000+ words **only when genuinely useful**. No filler.
- Original, factual, customer-focused, conversion-oriented content. Grade 5-7 English. Short paragraphs, clear headings.
- E-E-A-T: real photos when available, accurate product explanations, transparent contact/location/delivery info.
- On-page SEO per indexable page: unique title/meta description, clean slug, canonical, correct H1-H6 (single clear H1), internal links, optimized images/alt, intent-focused copy.
- Technical SEO: Next.js Metadata API, canonical URLs, OG/social metadata, XML sitemap, robots.txt, structured data (accurate LocalBusiness; Product only when genuine info exists), breadcrumbs where appropriate, 404, semantic HTML, accessibility, Core Web Vitals.
- Do not claim live keyword volume/difficulty or completed competitor research without actual data.

### Technical conventions
- Stack: Next.js 16.5.1 App Router, React 19, TypeScript, Tailwind CSS v4, ESLint. Use Framer Motion + Lucide React.
- Use existing `src/app` structure and `@/*` alias (`@/* -> ./src/*`). Do not create unrelated projects.
- Read relevant docs in `node_modules/next/dist/docs/` before implementation (App Router APIs differ from training data).
- Prefer Server Components by default; use Client Components only when needed (interactivity/motion/hooks/browser APIs).
- Keep architecture maintainable: separate components, page content, business config, SEO metadata, utilities, types, product data.
- Avoid large monolithic components.
- Optimize images (next/image, appropriate formats/sizes, lazy loading, descriptive filenames/alt). Real business photos priority; temporary placeholders clearly marked.
- Accessibility: keyboard navigation, contrast, semantic HTML, reduced-motion support.

### Planned site structure (build in phases)
- `/` home
- `/clay-bricks/`, `/cement-bricks/`, `/interlocking-bricks/`, `/clay-tiles/`
- `/about-us/`, `/contact-us/`, `/delivery-areas/`
- Location pages (`/bricks-supplier-...`) only when they contain unique, useful, non-thin content.

### Workflow
- Work in phases (foundation -> design system -> homepage -> product pages -> business/location pages -> SEO -> QA -> deployment prep).
- Do not build everything in one giant component. Make real code changes.
- Run checks after implementation (lint/build/type checks as appropriate) and fix issues.
- Do not claim something works without testing.
