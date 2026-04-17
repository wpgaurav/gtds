# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Plain-CSS design system extracted from the live inline `<style id="md-*">`
blocks on gauravtiwari.org. No build, no package manager, no tests — just CSS
files organized by role.

## Architecture

Four tiers, loaded in this order (see `index.css`):

1. **`core/`** — `:root` tokens (`core/globals.css` is the source of truth for all CSS custom properties), a critical base reset, and dark-mode overrides driven by `[data-theme="dark"]` with a `prefers-color-scheme` fallback.
2. **`options/`** — opt-in layers: typography scale, buttons, header, menus, utility classes, visual effects. Each file assumes `core/` is already loaded.
3. **`dropins/`** — optional self-contained components (search box, share UI, lead capture).
4. **`page-blocks/`** — full section compositions (`pb-*.css`). Numeric IDs match the source system's block IDs on the live site; they aren't semantic.

Every visual value references a token defined in `core/globals.css`. When extending, add new tokens there rather than hardcoding values. WordPress preset classes (`.has-*-color`, `.has-*-background-color`, `.has-*-gradient-background`) are generated from those same tokens and live in `globals.css`.

## Re-syncing from gauravtiwari.org

The source of truth is the live site. To update:

1. `curl -sL https://gauravtiwari.org/ -o /tmp/gt.html`
2. Extract each `<style id="md-…">…</style>` block to its corresponding file under `core/`, `options/`, `dropins/`, or `page-blocks/` (see `README.md` "Provenance" for the mapping).
3. `npx prettier --write "**/*.css"` to format.
4. Re-apply the known source typo fix: `scroll- smooth` → `scroll-behavior: smooth` (and `scroll- auto` → `scroll-behavior: auto`) in any `pb-*.css` that contains it.
5. Skip instance-specific drop-ins that hardcode IDs like `#cta_bar_<hash>` — they aren't reusable design-system material.

## Conventions

- No raw color/spacing values in new CSS — always reference a `--*` token from `globals.css`.
- Preserve `md-`-derived class names where they appear; downstream users may rely on them matching the live site.
- Don't introduce a bundler or package.json unless the user asks — the repo is deliberately build-free.
