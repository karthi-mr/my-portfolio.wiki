# Portfolio website

Personal portfolio of Karthi, a Senior Data Scientist (AI/ML). The site is live at **https://karthi-22.web.app**.

![Home page](https://raw.githubusercontent.com/karthi-mr/my-portfolio/main/screenshots/home.png)

It is built with **React 19, TypeScript, Vite and Tailwind CSS v4**, hosted on **Firebase Hosting**.
The build writes one finished HTML file per page, so search engines and link previews see the right page.
Every merge to `main` is linted, built, tested in a real browser and deployed by GitHub Actions.

## Pages

| Page | URL | What it shows |
| --- | --- | --- |
| Home | `/home` | Animated career dots, short intro, three large project cards, skills, certificates |
| About Me | `/about` | Background, why hire me, education |
| Projects | `/projects` | Project cards with screenshots, filters, search and a details modal |
| One project | `/projects/trackly` | The Projects page with that project open; every project has its own link |
| Experience | `/experience` | Jobs and career breaks, newest first |
| Skills | `/skills` | Skills grouped by category |
| Certificates | `/certificates` | Certificates with search, platform filter and issue dates |
| Notes | `/notes` | Short write-ups; each note has its own page, `/notes/<name>` |
| Résumé | `/resume` | Résumé built from the site's data, made for printing or saving as PDF |
| Contact | `/contact` | Contact form (EmailJS) and direct links |
| Page not found | any other URL | 404 page with links to every page |

## Wiki contents

- [[Getting Started]]: run the site on your computer
- [[Project Structure]]: where everything lives
- [[Updating Content]]: add projects, certificates, skills, experience and notes
- [[Screenshots and Images]]: project screenshots, link-preview images and the README images
- [[Theming]]: page colors, light and dark mode, animations
- [[Testing]]: browser tests with Playwright and accessibility checks
- [[Deployment]]: GitHub Actions, Firebase Hosting and dependency updates
- [[Security Headers]]: the Content-Security-Policy and how to change it
