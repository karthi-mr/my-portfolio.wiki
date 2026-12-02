# Portfolio website

Personal portfolio of Karthi, a Senior Data Scientist (AI/ML). The site is live at **https://karthi-22.web.app**.

![Home page](https://raw.githubusercontent.com/karthi-mr/my-portfolio/main/screenshots/home.png)

It is a single-page app built with **React 19, TypeScript, Vite and Tailwind CSS v4**, hosted on **Firebase Hosting**.
Every merge to `main` is linted, built, tested in a real browser and deployed by GitHub Actions.

## Pages

| Page | URL | What it shows |
| --- | --- | --- |
| Home | `/home` | Intro, stat cards, featured projects |
| About Me | `/about` | Background, why hire me, education |
| Projects | `/projects` | Project cards with screenshots, filters, search and a details modal |
| Experience | `/experience` | Timeline of roles |
| Skills | `/skills` | Skills grouped by category |
| Achievements & Certifications | `/certificates` | Certificates with search, platform filter and issue dates |
| Contact Me | `/contact` | Contact form (EmailJS) and direct links |
| Page not found | any other URL | 404 page with links to every page |

## Wiki contents

- [[Getting Started]]: run the site on your computer
- [[Project Structure]]: where everything lives
- [[Updating Content]]: add projects, certificates, skills and experience
- [[Screenshots and Images]]: project screenshots and the README images
- [[Theming]]: light and dark mode
- [[Testing]]: browser tests with Playwright
- [[Deployment]]: GitHub Actions, Firebase Hosting and dependency updates
- [[Security Headers]]: the Content-Security-Policy and how to change it
