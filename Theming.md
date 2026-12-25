# Theming

## Colors

The bright colors (sun, mint, coral, lilac, pink, sky) are defined at the top of `src/index.css` and always carry dark text.

- **Page color:** `color` of each entry in `src/data/NavItems.ts`. It fills the title area, tints the background and marks the
  page in the menu and on the "Next" card. In CSS it is available as `--page`.
- **Card colors:** `colorCard(index)` in `src/utils/palette.ts` gives a card its background and readable text, buttons and
  tags. Change the order of `CARD_COLORS` there to change which card gets which color.
- The accessibility tests fail if text on a color is too hard to read ([[Testing]]).

The fonts are Funnel Display (titles) and Funnel Sans (text), both bundled with the site. The build preloads them; if you change a
font, update the names in `preloadFonts` in `vite.config.ts` (the build stops if it can't find them).

## Light and dark

- By default it follows the visitor's system setting.
- The menu button cycles **System → Light → Dark**. The choice is saved in `localStorage` under the key `theme`.
- A small inline script in `index.html` sets the theme before the page draws, so there is no flash of the wrong theme.
  If you edit that script, the build stops and prints the new `sha256-…` hash to put in `firebase.json` ([[Security Headers]]).

![Home in the light theme](https://raw.githubusercontent.com/karthi-mr/my-portfolio/main/screenshots/home-light.png)

## How it works

`src/utils/useTheme.ts` adds the class `dark` or `light` to `<html>`. `src/index.css` defines the color tokens
(`--bg`, `--surface`, `--fg`, `--muted`, …) for each theme and exposes them to Tailwind, so components use
classes like `bg-surface` and `text-muted` that work in both themes.

For a one-off light-theme style, use the `light:` variant, for example `text-white light:text-slate-900`.

## Animations

| Animation | Where |
| --- | --- |
| Dots on Home, one per day of the career | `src/utils/careerDots.ts`, text in `src/components/CareerStage.tsx` |
| Pointing at or tapping a dot shows its date and job (only in the career view, not on the name) | `careerDots.ts`, `dayOf` in `src/utils/careerDays.ts`, `.dot-tip` in `src/index.css` |
| Project cards play a clip | `src/hooks/useHoverClip.tsx` |
| The next page slides in over the old one | `src/utils/usePageTransition.ts`, `.page-slide` in `src/index.css` |
| The new theme spreads out from the button | `src/components/ThemeToggle.tsx`, `.theme-wipe` in `src/index.css` |

Visitors who turned motion off see everything in place without movement. Browsers without view transitions switch page and
theme directly.
