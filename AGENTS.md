# worth_it_studio

> Workspace rules (the workspace `AGENTS.md`, loaded via the parent `CLAUDE.md`) apply. This file adds what's specific to this project and wins on conflict.

**Stack:** Eleventy 1 (Nunjucks) · Sass partials + CSS custom properties · Nunjucks pages + i18n JSON, blog posts frozen in `src/_data/posts.json` (old Strapi retired) · deployed to Netlify

## Commands
- pm: `npm`
- dev: `npm start` → `http://localhost:8080`
- ready: `document.readyState == "complete"` (static site, no `#__nuxt`)
- lint / test / build: `npm run lint` (stylelint) / none / `npm run build`
- base_branch: `main`
- pr_host: `github`
- legacy: none

## Code style
- every page has front matter `layout`, `lang`, `locale`, `dir`, `lang_url`, `title`, `description`, `shareImage`, `translationKey` — `src/pages/accessibility.njk:2`
- Hebrew (rtl) pages in `src/pages/`, English mirrors in `src/en/pages/` with the same `translationKey` — `src/en/pages/contact.njk:6`
- UI strings via `"key" | i18n({}, locale)`, never hardcoded in includes — `src/_includes/footer-cta.njk:7`
- page sections are partials in `src/_includes/`, pulled in with `{% include 'name.njk' %}` — `src/index.njk:16`
- each Sass partial `_name.scss` is registered with `@use` in `style.scss` — `src/sass/style.scss:1`
- colours from `_theme.scss` custom properties (`var(--color-main)`), no raw hex in partials — `src/sass/_theme.scss:2`, `src/sass/_typography.scss:54`
- BEM-style classes nested with `&__element` — `src/sass/_home.scss:31`
- logical properties (`margin-inline-end`, `padding-inline-start`) over left/right for RTL — `src/sass/_pricing.scss:32`
- scripts are plain JS loaded with `defer` through the `url` filter — `src/_layouts/base.njk:22`
- tabs, width 4 — `.prettierrc.yaml:1`

## Project rules
none
