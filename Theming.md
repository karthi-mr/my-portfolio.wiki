# Theming

The site has a light and a dark theme.

- By default it follows the visitor's system setting.
- The navbar button cycles **System → Light → Dark**. The choice is saved in `localStorage` under the key `theme`.
- A small inline script in `index.html` sets the theme before the page draws, so there is no flash of the wrong theme.
  If you edit that script, the build stops and prints the new `sha256-…` hash to put in `firebase.json` ([[Security Headers]]).

![Home in the light theme](https://raw.githubusercontent.com/karthi-mr/my-portfolio/main/screenshots/home-light.png)

## How it works

`src/utils/useTheme.ts` adds the class `dark` or `light` to `<html>`. `src/index.css` defines the color tokens
(`--bg`, `--surface`, `--fg`, `--muted`, …) for each theme and exposes them to Tailwind, so components use
classes like `bg-surface` and `text-muted` that work in both themes.

For a one-off light-theme style, use the `light:` variant, for example `text-white light:text-slate-900`.

All animations respect the visitor's "reduce motion" setting.
