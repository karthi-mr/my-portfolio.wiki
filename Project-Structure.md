# Project Structure

```
src/
  App.tsx            routes; every page is loaded only when first opened
  main.tsx           entry point
  index.css          Tailwind setup, color tokens for light and dark, shared styles (glass cards, gradients)
  data/              all the content (see Updating Content)
  pages/             one file per page, plus Layout, Navbar and Footer
  components/        cards, modal, filters, stat counters and other building blocks
  hooks/             small React hooks (copy to clipboard)
  utils/             theme, page titles, brand colors, image helpers, dates
public/
  projects/          project screenshots served by the site (WebP)
  og-image.jpg       link-preview image
  sitemap.xml, robots.txt
screenshots/         README images (PNG)
scripts/
  screenshots.mjs    retakes README screenshots and the portfolio project images
e2e/
  site.spec.ts       Playwright browser tests
.github/
  workflows/         deploy on merge to main, preview deploy on pull requests
  dependabot.yml     weekly dependency updates
firebase.json        hosting config: rewrites, cache rules, security headers
index.html           meta tags, structured data, inline theme script (avoids a flash of the wrong theme)
```

## Useful files in `src/utils/`

| File | Purpose |
| --- | --- |
| `RouteMeta.tsx` | Browser-tab title, canonical URL and `noindex` for the 404 page |
| `useTheme.ts` | Light / dark / system theme ([[Theming]]) |
| `SkillGlow.ts` | Brand color for each skill or technology chip |
| `CertificatesGlow.ts` | Brand color for each certificate platform |
| `ImageUtils.ts` | Thumbnails via wsrv.nl for external images, fallback to the original |
| `ProjectUtils.ts` | URL-friendly project ids for share links (`/projects?project=…`) |
| `DateUtils.ts` | "Issued Mar 2025" formatting |
| `lazyWithReload.ts` | Reloads once if a page's code fails to download right after a deploy |
