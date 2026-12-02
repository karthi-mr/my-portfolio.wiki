# Screenshots and Images

## Project screenshots

Project images are WebP files in `public/projects/`, named `<project>-<view>.webp`
(for example `trackly-board.webp`). The site serves them directly, so they load fast and need no outside service.

Guidelines:
- Take desktop shots at **1440×900** and save them at most **1280 px wide**.
- Take phone shots at **390×844** (2× pixel density) and save them **600 px wide**.
- Save as WebP at about 80% quality. Most images end up at 20–50 KB.
- Use sample data, never real customer data or passwords.
- Show the light theme once if the app has one, and one phone view.

Then list them in the project's `projectImageLinks` ([[Updating Content]]). A test checks that every local image
listed in `ProjectsData.ts` exists ([[Testing]]).

Screenshots hosted on GitHub also work (`https://github.com/<owner>/<repo>/blob/<branch>/<path>`). The site turns them
into small thumbnails through wsrv.nl and falls back to the original if that service is down.
Images from any **other** site must be allowed in the Content-Security-Policy ([[Security Headers]]).

## The portfolio's own screenshots

```bash
npm run screenshots
```

This builds the site and opens it in Chrome. It retakes the README images in `screenshots/*.png` and the
"Personal Portfolio" project images in `public/projects/portfolio-*.webp`. Run it after a visible design change and
commit the updated images.

![Projects page](https://raw.githubusercontent.com/karthi-mr/my-portfolio/main/screenshots/projects.png)
