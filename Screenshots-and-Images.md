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

The project details show small versions of the local screenshots under the gallery, from `public/projects/thumbs/`.
`npm run og-images` makes them. If one is missing, the full image is shown instead, but a test fails.

## Drawn covers

Projects without screenshots have a simple drawing: `public/projects/<project>-cover.svg`, **720×450**, flat shapes in the
site's bright colors, 1–3 KB each. Keep the important parts away from the edges, because cards crop the picture a little and
show badges in the top corners. Set it as the project's `coverImage`.

## Clips

SkillForge, Trackly and Pathway have a short silent clip: `public/projects/<project>-clip.mp4`.

- **1280×800**, H.264 MP4 (plays in every browser), 5–8 seconds, about 0.5 MB, no sound.
- Show one clear action, such as dragging a task across a board, with the mouse pointer visible.
- Use sample data only.

On cards a clip is downloaded only when a mouse points at the card, and never for visitors who turned motion off or save data.

## Link-preview images

LinkedIn, WhatsApp and others show an image next to a shared link. Every project and note has its own in `public/og/`
(1200×630 JPG), made from its title and, for projects, the cover or first screenshot:

```bash
npm run og-images
```

Run it after adding a project or note, or after changing a title, cover or screenshot, and commit the images.
All other pages use `public/og-image.jpg`, which the same command makes. If a project or note has no image yet, the build prints a reminder.

## The portfolio's own screenshots

```bash
npm run screenshots
```

This builds the site and opens it in Chrome. It retakes the README images in `screenshots/*.png` and the
"Personal Portfolio" project images in `public/projects/portfolio-*.webp`. Run it after a visible design change and
commit the updated images. Then run `npm run og-images` too, since the portfolio's own preview image uses the Home screenshot.

![Projects page](https://raw.githubusercontent.com/karthi-mr/my-portfolio/main/screenshots/projects.png)
