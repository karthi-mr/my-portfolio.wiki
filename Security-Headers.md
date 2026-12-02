# Security Headers

`firebase.json` sends these headers on every page. `npm run preview` and the browser tests use the same ones.

| Header | Value / purpose |
| --- | --- |
| `Content-Security-Policy` | Only allows what the site needs (below) |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` (the site cannot be embedded in other sites) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Turns off camera, microphone, location, payment and USB |
| `Cross-Origin-Opener-Policy` | `same-origin` |

## Content-Security-Policy

| Directive | Allowed |
| --- | --- |
| `script-src` | This site, plus the inline theme script by its `sha256` hash |
| `style-src` | This site (and inline styles) |
| `font-src` | This site (fonts are bundled) |
| `img-src` | This site, `raw.githubusercontent.com`, `wsrv.nl`, Google's favicon service |
| `connect-src` | This site and `api.emailjs.com` (contact form) |

## Common changes

- **Images from a new site:** add the site to `img-src`. Otherwise the test "nothing on the site is blocked by the
  Content-Security-Policy" fails.
- **Editing the inline theme script in `index.html`:** the build stops and prints the new `sha256-…` value. Replace
  the old hash in `script-src` with it.
- **Calling a new API from the browser:** add it to `connect-src`.
