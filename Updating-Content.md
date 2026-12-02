# Updating Content

All content lives in `src/data/`. Edit a file, check it with `npm run dev`, then open a pull request.
Filters, counts, the Home page stats and the "Next" cards update automatically.

## Projects: `ProjectsData.ts`

Add an object to `projectsData`. The order in the file is the order on the page; featured projects come first.

```ts
{
  projectTitle: "Trackly – Project Management App",
  category: "Full Stack",            // optional: badge + filter ('Full Stack', 'Backend', 'Frontend', 'AI/ML', 'Data Science' or any text)
  featured: true,                    // optional: listed first, "Featured" badge, shown on Home (max 3)
  builtWith: "Claude Code",          // optional: "Built with Claude Code" badge
  projectDescription: `One paragraph about the project.`,
  projectGitHubLink: "https://github.com/karthi-mr/project-management-app",
  demoUrl: "https://example.web.app/", // optional: "Live demo" button
  projectImageLinks: [
    { imageTitle: "Dashboard", projectImageLink: "/projects/trackly-dashboard.webp" },
  ],
  techStacks: ["Python", "FastAPI", "React"],
  keyFeatures: ["One feature per line."],
},
```

- With no screenshots (`projectImageLinks: []`) the card gets a generated cover.
- Screenshot links can be local files in `public/projects/` or GitHub file links. See [[Screenshots and Images]].
- A tech-stack name gets its brand color from `src/utils/SkillGlow.ts`. Add new names there; unknown names use a neutral color.
- Each project has a share link: `/projects?project=<title-in-lowercase-with-dashes>`.

## Certificates: `CertificatesData.ts`

```ts
{
  label: 'Practice Python',
  url: 'https://www.codechef.com/certificates/public/ae799ff',
  certificateProvider: 'CodeChef',   // any text; becomes a filter option with the site's own icon
  issued: '2025-07-23',              // optional: 'YYYY-MM' or 'YYYY-MM-DD', shows "Issued Jul 2025"
},
```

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
  keyPoints: ['What you did, one point per line.'],
},
```

## Contact details and navigation

- `ContactData.ts`: email, phone, WhatsApp, GitHub, LinkedIn and résumé links used across the site.
- `NavItems.ts`: the navbar order and the one-line teaser on each page's "Next" card.

## SEO

When you add a page, also add its title in `src/utils/RouteMeta.tsx` and its URL in `public/sitemap.xml`.
