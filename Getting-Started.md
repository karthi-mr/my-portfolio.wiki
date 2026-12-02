# Getting Started

## Requirements

- **Node.js 22** (the version GitHub Actions uses)
- **Google Chrome**, only for the browser tests and the screenshot script

## Run the site

```bash
npm install
npm run dev
```

Vite prints a local URL (usually http://localhost:5173). Changes show up in the browser as soon as you save.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run build` | Type-check, then build the production site into `dist/` |
| `npm run preview` | Serve the production build (with the same security headers as Firebase) |
| `npm run lint` | ESLint |
| `npm run test:e2e` | Build, then run the browser tests ([[Testing]]) |
| `npm run screenshots` | Build, then retake the README screenshots and the portfolio's own project images ([[Screenshots and Images]]) |

## Contact form

The contact form sends email through [EmailJS](https://www.emailjs.com/). Create a `.env.local` file in the project folder:

```bash
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

Without these the rest of the site works normally; only sending the form fails.
`.env.local` is ignored by git, so the values never end up in the repository.
