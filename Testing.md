# Testing

The site has browser tests written with [Playwright](https://playwright.dev/) in `e2e/`.
They run against the **production build** served by `vite preview`, in Google Chrome, on two screen sizes:
**desktop** and **mobile** (Pixel 7).

```bash
npm run test:e2e          # build, then run every test
npx playwright test       # run against an existing build (after npm run build)
npx playwright test -g "certificates"   # only tests whose name matches
```

## What is covered

- Every page loads without errors, and unknown addresses give a real 404
- The HTML of every page in the sitemap has its own title, description and address, without running JavaScript
- Navbar, footer links, theme toggle and back-to-top button
- Project filters, search, details modal, project links (old ones too); the "Built with" badge
- Every local project screenshot, thumbnail, cover and clip listed in the data exists
- Certificate search, platform filter, "Show all" and issue dates
- Skills grouped by category
- Dots show their date and job, project clips play and stop, and opening a project doesn't download every screenshot
- Home: the dots move through their three scenes, labels never overlap, skill areas highlight, project cards
- The page animation, and that it is skipped with reduced motion
- Career breaks on the Experience page and the résumé
- Résumé sections and printing; opening a note and going back
- Contact page links and the email copy button
- Nothing on the site is blocked by the Content-Security-Policy

## Accessibility checks

`e2e/accessibility.spec.ts` runs [axe](https://github.com/dequelabs/axe-core) on every page in both themes and both screen
sizes, plus an open project and the mobile menu. It fails on problems such as text with too little contrast or buttons
without a name, and lists the elements to fix. Automatic checks find many problems, not all of them.

A new page is checked once you add its address to `PAGES` in both test files.

## In GitHub Actions

The same tests run on every pull request and before every deploy. If a test fails, the run uploads a
`playwright-report` artifact (traces and screenshots) that you can download from the run's summary page.
