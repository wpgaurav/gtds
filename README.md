# gtds

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=flat&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/gauravtiwari)

The design system powering [gauravtiwari.org](https://gauravtiwari.org).

Plain CSS. No build step. No framework. Tokens, components, and page-block
styles extracted from the live site's inline `<style id="md-…">` blocks.

## Install

```bash
git clone https://github.com/gauravtiwari/gtds.git
```

Or drop in a single file:

```html
<link rel="stylesheet" href="https://cdn.example.com/gtds/index.css">
```

## Usage

Import everything:

```css
@import "gtds/index.css";
```

Or pick what you need:

```css
@import "gtds/core/globals.css";     /* tokens + WP preset classes */
@import "gtds/core/dark-mode.css";
@import "gtds/options/typography.css";
@import "gtds/options/buttons.css";
```

## Structure

```
core/         Tokens, reset, dark mode
options/      Typography, buttons, header, menus, utilities, effects
dropins/      Search box, share, lead capture
page-blocks/  Section-level compositions (testimonials, features, etc.)
fonts/        @font-face declarations + bundled woff2 files
graphics/     Logo, brand icons, portraits
```

## Fonts

`fonts/fonts.css` declares three families:

| Family          | Role    | Bundled | License                      |
| --------------- | ------- | ------- | ---------------------------- |
| FinlandikaPro   | Body    | ✅ yes  | MIT (with this repo)         |
| md-icon         | Icons   | ✅ yes  | MIT (with this repo)         |
| GTReallySans    | Display | ❌ no   | Commercial (Grilli Type)     |

GTReallySans is not redistributed. Either license it from Grilli Type and drop
`ReallySansLarge-Black.woff2` into `fonts/`, or swap the `@font-face` for any
display face you prefer.

## Graphics

Logo, brand icons, and portraits live under `graphics/`. Everything there is
MIT-licensed along with the rest of the repo.

### Tokens

All tokens live on `:root` in `core/globals.css`. Everything derives from them.

- **Colors** — `--color-primary`, `--color-text`, `--color-bg`, plus the full WP palette (`--wp--preset--color--*`) and gradient presets
- **Spacing** — `--space-xs` through `--space-3xl`, plus named aliases (`--space-single`, `--space-double`, …)
- **Typography** — `--font-body`, `--font-head`, `--font-serif`, `--font-mono`; `--fs-xs` through `--fs-5xl`
- **Radius** — `--radius-xs` through `--radius-xl`, `--radius-full`
- **Shadow** — `--shadow-sm` through `--shadow-xl`, `--main-shadow`, `--button-shadow`
- **Breakpoints** — `--bp-wide` (1280px), `--bp-desktop` (1080px), `--bp-tablet` (992px), `--bp-tablet-sm` (768px), `--bp-mobile` (640px), `--bp-mobile-sm` (400px)

### Dark mode

Driven by `[data-theme="dark"]` on `<html>` (falls back to
`prefers-color-scheme`). See `core/dark-mode.css`.

## Provenance

Extracted from inline `<style id="md-*">` blocks on gauravtiwari.org. The site
runs on Marketers Delight; `md-` prefixes come from that theme.

One minor source typo was fixed during extraction
(`scroll- smooth` → `scroll-behavior: smooth` in `page-blocks/pb-123.css`).

## Support This Project

The tokens, components and page-block styles behind gauravtiwari.org are here as plain CSS, with dark mode included and no build step or framework to set up. I extracted them from the live site's inline style blocks and released them under the MIT license.

If you pulled the gtds tokens into your own project instead of building spacing and type scales from scratch, you can buy me a coffee.

<a href="https://buymeacoffee.com/gauravtiwari"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" height="50"></a>

Starring the repo helps as well, and when a component or token breaks in your setup, an issue that names the file and the browser tells me where to look.

## License

MIT — see [LICENSE](./LICENSE).
