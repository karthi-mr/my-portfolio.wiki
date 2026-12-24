# Deployment

The site is hosted on **Firebase Hosting** (project `portfolio-52e42`, target `karthi`) at https://karthi-22.web.app.

## Automatic deploys

| When | Workflow | Result |
| --- | --- | --- |
| A pull request is opened or updated | `firebase-hosting-pull-request.yml` | Lint, build, browser tests, then a **preview URL** posted on the pull request |
| A commit lands on `main` | `firebase-hosting-merge.yml` | Lint, build, browser tests, then deploy to the **live** site |

The deploy only happens if every step passes. To redeploy without a new commit, open **Actions →
Deploy to Firebase Hosting on merge → Run workflow**.

The workflows need the repository secret `FIREBASE_SERVICE_ACCOUNT_PORTFOLIO_52E42`.

## Typical flow

1. Make changes on a branch.
2. Open a pull request and check the preview URL.
3. Merge into `main`; the live site updates a few minutes later.

## Dependency updates

Dependabot (`.github/dependabot.yml`) opens:
- one pull request per week with all minor and patch npm updates (Mondays, 7 days after a release),
- separate pull requests for major versions and security fixes,
- one pull request per month for GitHub Actions updates.

Each one runs the same checks. Merge it when they are green. Dependabot pull requests get no preview deploy
because they cannot read the Firebase secret.

## Addresses

`npm run build` writes one HTML file per page, and `firebase.json` serves them without `.html` (`cleanUrls`).
`/` redirects to `/home`, a trailing slash is removed, and unknown addresses get `404.html` with status 404.

## Caching

`firebase.json` caches built assets (`/assets/**`) for a year, since their file names change on every build,
and images for a day. Pages are never cached, so visitors always get the latest version.
