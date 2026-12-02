# Testing

The site has browser tests written with [Playwright](https://playwright.dev/) in `e2e/site.spec.ts`.
They run against the **production build** served by `vite preview`, in Google Chrome, on two screen sizes:
**desktop** and **mobile** (Pixel 7).

```bash
npm run test:e2e          # build, then run every test
npx playwright test       # run against an existing build (after npm run build)
npx playwright test -g "certificates"   # only tests whose name matches
```

## What is covered

- Every page loads, has the right title and heading, and the 404 page works
- Navbar, footer links, theme toggle and back-to-top button
- Project filters, search, details modal and share links; the "Built with" badge
- Every local project screenshot listed in the data exists
- Certificate search, platform filter, "Show all" and issue dates
- Skills grouped by category, Home stat cards and their links
- Contact page links and the email copy button
- Nothing on the site is blocked by the Content-Security-Policy

## In GitHub Actions

The same tests run on every pull request and before every deploy. If a test fails, the run uploads a
`playwright-report` artifact (traces and screenshots) that you can download from the run's summary page.
