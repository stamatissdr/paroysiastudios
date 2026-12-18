# Paroysia Studios

Source of [paroysiastudios.com](https://paroysiastudios.com), the website of my digital presence studio for small businesses in Thessaloniki.

Bilingual (English and Greek), static, and deployed to GitHub Pages on every push to `main`.

## Stack

- [Astro 4](https://astro.build) static site, no client-side framework
- Tailwind CSS 3
- `@astrojs/sitemap` for the sitemap, schema.org `LocalBusiness` data and per-page SEO tags
- Formspree for the audit request and contact forms
- GitHub Actions → GitHub Pages

## Structure

```
src/
  components/   Layout, Seo, Header, Footer, Hero variants, ServiceCard, WhatsApp button
  pages/        English pages
  pages/el/     Greek pages (same routes under /el/)
  pages/work/   Case studies
public/         Logo, favicon, case-study videos, robots.txt
```

## Run locally

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
```
