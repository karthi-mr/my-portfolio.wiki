# Project Structure

```
src/
  App.tsx            routes; every page is loaded only when first opened
  main.tsx           entry point in the browser
  entry-server.tsx   entry point for the build, which turns each page into HTML
  index.css          Tailwind setup, color tokens for light and dark, shared styles, animations
  data/              all the content (see Updating Content)
  content/notes/     notes, one Markdown file each
  pages/             one file per page, plus Layout, Navbar and Footer
  components/        cards, modal, filters, the dots section on Home (`CareerStage.tsx`) and other building blocks
  hooks/             small React hooks (copy to clipboard, `useHydrated`)
  utils/             theme, page titles, colors, animations, image helpers, dates
public/
  projects/          project screenshots served by the site (WebP)
  og/                link-preview image of each project and note
  og-image.jpg       link-preview image of all other pages
  robots.txt
plugins/             Vite plugins: Markdown notes, and Firebase-like answers for `npm run preview`
screenshots/         README images (PNG)
scripts/
  prerender.mjs      last build step: one HTML file per page, 404.html and sitemap.xml
  og-images.mjs      makes the link-preview images
  thumbs.mjs         makes the small screenshots shown under a project gallery
  screenshots.mjs    retakes README screenshots and the portfolio project images
e2e/
  site.spec.ts       Playwright browser tests
  accessibility.spec.ts  accessibility checks (axe)
.github/
  workflows/         deploy on merge to main, preview deploy on pull requests
  dependabot.yml     weekly dependency updates
firebase.json        hosting config: redirects, cache rules, security headers
index.html           meta tags, structured data, inline theme script (avoids a flash of the wrong theme)
```

## Useful files in `src/utils/`

| File | Purpose |
| --- | --- |
| `PageMeta.ts` | Title, description and link-preview image of every page |
| `RouteMeta.tsx` | Updates the browser-tab title and canonical URL when the visitor changes page |
| `useTheme.ts` | Light / dark / system theme ([[Theming]]) |
| `palette.ts` | The bright card colors ([[Theming]]) |
| `careerDots.ts` | Draws and moves the dots on Home |
| `careerDays.ts` | Number of days in a period such as "Jun 2024 - Feb 2026" |
| `usePageTransition.ts` | Slides the next page in when the visitor changes page |
| `SkillGlow.ts` | Brand color for each skill or technology chip |
| `CertificatesGlow.ts` | Brand color for each certificate platform |
| `ImageUtils.ts` | Thumbnails via wsrv.nl for external images, fallback to the original |
| `ProjectUtils.ts` | The address of each project (`/projects/trackly`) |
| `DateUtils.ts` | "Issued Mar 2025" formatting |
| `lazyWithReload.ts` | Reloads once if a page's code fails to download right after a deploy |

## How pages are built

`npm run build` builds the site, then renders every page to HTML and saves it (`about.html`, `projects/trackly.html`, …).
In the browser, React takes over that HTML. Two things to know:

- **The first render must be the same for every visitor.** For anything that depends on the visitor (saved theme, today's
  date, …) use `useHydrated()` from `src/hooks/`.
- **A new page** needs a route and an entry in `PAGES` in `src/App.tsx`, a color in `src/data/NavItems.ts`, and its title and description in `src/utils/PageMeta.ts`. The sitemap
  is made from that list.
