# Updating Content

All content lives in `src/data/`, except notes, which are in `src/content/notes/`. Edit a file, check it with `npm run dev`, then open a pull request.
Filters, counts and the dots on Home update automatically.

## Projects: `ProjectsData.ts`

Add an object to `projectsData`. The order in the file is the order on the page; featured projects come first.

```ts
{
  projectTitle: "Trackly – Project Management App",
  category: "Full Stack",            // optional: badge + filter ('Full Stack', 'Backend', 'Frontend', 'AI/ML', 'Data Science' or any text)
  featured: true,                    // optional: listed first, "Featured" badge, listed on the résumé
  builtWith: "Claude Code",          // optional: "Built with Claude Code" badge
  projectDescription: `One paragraph about the project.`,
  projectGitHubLink: "https://github.com/karthi-mr/project-management-app",
  demoUrl: "https://example.web.app/", // optional: "Live demo" button
  coverImage: "/projects/example-cover.svg", // optional: picture on the card and in the link preview
  clip: "/projects/trackly-clip.mp4", // optional: short silent clip of the app
  projectImageLinks: [
    { imageTitle: "Dashboard", projectImageLink: "/projects/trackly-dashboard.webp" },
  ],
  techStacks: ["Python", "FastAPI", "React"],
  keyFeatures: ["One feature per line."],
},
```

- The three large cards on Home are the `SHOWCASE` list in `src/pages/Home.tsx`.
- `coverImage` is used instead of the first screenshot. Use it for a drawing when a project has no screenshots, or when the
  first one is hard to read at a small size. With no screenshots and no `coverImage`, the card gets a generated cover.
- `clip` plays while a mouse points at the card, and from the **Play clip** button in the project's details (also on phones).
  That button needs at least one screenshot. How to make covers and clips: [[Screenshots and Images]].
- Screenshot links can be local files in `public/projects/` or GitHub file links. See [[Screenshots and Images]].
- A tech-stack name gets its brand color from `src/utils/SkillGlow.ts`. Add new names there; unknown names use a neutral color.
- Each project has its own address, made from the part of its title before " – ": "Trackly – Project Management App" is at
  `/projects/trackly`. Renaming a project changes its link.
- Run `npm run og-images` after adding a project or a local screenshot, and commit the images it makes ([[Screenshots and Images]]).

## Certificates: `CertificatesData.ts`

```ts
{
  label: 'Practice Python',
  url: 'https://www.codechef.com/certificates/public/ae799ff',
  certificateProvider: 'CodeChef',   // any text; becomes a filter option with the site's own icon
  issued: '2025-07-23',              // optional: 'YYYY-MM' or 'YYYY-MM-DD', shows "Issued Jul 2025"
},
```

Add `highlight: true` to a key certificate: it is shown first on the page and listed on the résumé (8 fill the grid).

Dated certificates are listed newest first. Platform colors are in `src/utils/CertificatesGlow.ts`.

## Skills: `SkillsData.ts`

```ts
{ name: 'Docker', Icon: SiDocker, category: 'Tools' },
```

- `Icon` comes from [react-icons](https://react-icons.github.io/react-icons/) (`Si…` brand icons) or [lucide-react](https://lucide.dev/icons/).
- Any `category` works; each one becomes its own section and filter option.
- Brand colors are in `src/utils/SkillGlow.ts`.

## Experience: `ExperienceData.ts`

```ts
{
  id: 3,
  companyName: 'Company',
  position: 'Senior Data Scientist',
  period: 'Jun 2026 - Present',
  location: 'Chennai, India',                          // optional
  current: true,                                       // optional: "Current" badge (list order = file order, so put it first)
  stints: [{ label: 'Full Time', period: 'Jun 2024 - Oct 2025' }], // optional: separate periods at one company
  dotsLabel: { name: 'Company', detail: 'Data scientist' }, // optional: shorter text next to the dots on Home
  keyPoints: ['What you did, one point per line.'],
},
```

The order in the file is the order on the page, newest first. A career break is an entry with `isBreak: true`, an empty
`position` and one sentence in `keyPoints`; it is shown smaller, without a color. Every entry gets one dot per day on Home,
and in the career view, pointing at (or tapping) a dot shows its date and the company name.

## Education: `EducationData.ts`

Degree, school, period, major and marks, shown on the About and Résumé pages.

## Notes: `src/content/notes/`

Add a Markdown file. Its name is its address: `my-first-note.md` becomes `/notes/my-first-note`. Each file starts with:

```
---
title: My first note
date: 2026-12-24
description: One or two sentences for the list, Google and link previews.
tags: Python, SQL
draft: true
---
```

- `tags` and `draft` are optional. Drafts show up with `npm run dev` only and are never published; remove the line to publish.
- The build stops if the title, date or description is missing.
- Run `npm run og-images` for the note's link-preview image.

## Résumé

`/resume` fills itself from the experience, skills, projects, certificates and education data. It lists the featured projects
and the key certificates. Only the headline and summary are in `ResumeData.ts`.

## Contact details and navigation

- `ContactData.ts`: email, phone, WhatsApp, GitHub, LinkedIn and résumé links used across the site.
- `NavItems.ts`: the menu order, each page's color ([[Theming]]) and the one-line teaser on its "Next" card.

## SEO

When you add a page, add its title and description in `src/utils/PageMeta.ts`. The sitemap is made by the build.
