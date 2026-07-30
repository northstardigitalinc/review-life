# Review Life — Accounting Firm Landing Page

A professional, conversion-focused landing page for **Review Life**, a full-service accounting firm serving small and medium businesses and individuals.

## Highlights
- **Services covered:** Tax Preparation & Planning, Bookkeeping, Financial Planning, Business Advisory
- **Trust-first design:** deep-navy + emerald financial palette, IBM Plex Sans/Serif typography (recommended for finance by the ui-ux-pro-max design system)
- **Sections:** sticky nav, hero with inline free-consultation form, trust bar, services grid, why-us + stats, 3-step process, testimonials, closing CTA, footer
- **Mobile-first responsive:** verified breakpoints at 375 / 768 / 1024 / 1440px
- **Motion:** IntersectionObserver scroll reveals with spring easing (Framer-Motion-style feel), `prefers-reduced-motion` respected
- **Strong CTA:** free-consultation capture repeated in hero, nav, and closing section; leads stored locally and exposed via WebMCP tools
- **WebMCP:** page registers `book_free_consultation`, `submit_consultation_request`, and `list_services` tools
- **Performance:** single self-contained file, no render-blocking JS, font preconnect — built for Lighthouse 90+
- **SEO:** meta description, Open Graph tags, and `AccountingService` JSON-LD structured data

## Files
- `index.html` — the complete, self-contained landing page (inline CSS + JS)

## Deploy to 10x Marketing platform
Deployment requires a valid 10x Personal Access Token (PAT). Once configured:

```
POST /v2/handles/{handle}/site-deployments
{ "inlineHtml": "<contents of index.html>" }
```

Or via the 10x skill: `node ~/claude/10x-MM-Skill/src/build.js review-life --all` then `/deploy`.

## Design references
Built using the `ui-ux-pro-max`, `refero`, and `frontend-design` skills for research-grounded visual direction.

---
Built by Northstar Digital.
