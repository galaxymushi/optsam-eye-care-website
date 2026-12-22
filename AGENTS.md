# AGENTS.md — Optsam Eye Care website

Static Astro 5 site for Optsam Eye Care & Optical Workshop (Mbagala, Dar es Salaam).
Owner: galaxymushi (account renamed from galaxymushizo-netizen). Content language: mix of English (site chrome) and Swahili (blog posts).

## Live site & branches

- Live: https://galaxymushi.github.io/optsam-eye-care-website/
- `main` — source code (this branch)
- `gh-pages` — built output ONLY. GitHub Pages build_type is "legacy" with source branch `gh-pages`.
- **Deploy is automatic.** `.github/workflows/deploy.yml` builds the site on every push to `main` (or a manual run) and publishes `dist/` to `gh-pages`.
- Adding a blog post means adding one markdown file to `src/content/blog/` and pushing to `main`; the workflow rebuilds and publishes the site.

## Commands

```bash
npm ci                 # install (flaky network: add --fetch-retries=6 --fetch-timeout=600000 --no-audit --no-fund)
npx astro build        # build → dist/
npx astro preview --port 4322   # serves at http://localhost:4322/optsam-eye-care-website/
```

If the build fails with `Cannot resolve entry module astro/entrypoints/prerender` or node_modules
looks partial, do a clean reinstall: `rm -rf node_modules && npm ci`.

## Critical rules

1. `base` in `astro.config.mjs` MUST stay `/optsam-eye-care-website/` (matches repo name). Never remove it.
2. The `gh-pages` branch MUST keep its `.nojekyll` file. When replacing its contents, delete everything
   EXCEPT `.git` and `.nojekyll` — never `rm -rf` with a glob that could match them.
3. Post dates are rendered with UTC getters (`getUTCDate`/`getUTCMonth`/`getUTCFullYear`) — keep it that
   way, the build machine timezone differs from East Africa Time.
4. A new post becomes the featured "New update" (blog hero card + homepage top banner + site-wide
   floating notification) automatically by having the LATEST `pubDate`. Give new posts a later timestamp,
   e.g. `"2026-11-01T12:00:00Z"`.

## Adding a blog post

Create `src/content/blog/<slug>.md`:

```markdown
---
title: "Kichwa cha makala"
description: "Maelezo mafupi (meta description)."
pubDate: "2026-11-01T12:00:00Z"
author: "J.M. Samwel"
authorRole: "Optometrist & Mwanzilishi, Optsam Eye Care"
---

Maudhui kwa markdown. `##` vitowe ni sections.
```

Then commit and push to `main`. Nothing else needs editing — the GitHub Actions workflow builds the site, the banner, floating card and blog index pick the new post up automatically, and `gh-pages` is updated.

## Deploy (automatic)

Every push to `main` (including a new blog post) triggers `.github/workflows/deploy.yml`:

1. `npm ci`
2. `npm run build` → `dist/`
3. Publish `dist/` to `gh-pages` with `peaceiris/actions-gh-pages`

You can also run it by hand: `gh workflow run deploy.yml --repo galaxymushi/optsam-eye-care-website`.

Check the last run with:

```bash
gh run list --repo galaxymushi/optsam-eye-care-website --limit 3
gh api repos/galaxymushi/optsam-eye-care-website/pages/builds/latest --jq '{status, commit}'
```

GitHub Pages CDN may serve stale pages for up to ~10 minutes after deploy. `public/.nojekyll` is copied into `dist/` so `gh-pages` always keeps its `.nojekyll` file.

## Structure

- `src/pages/` — routes (index, about, services, eyewear, work, blog/, contact, sources, privacy)
- `src/content/blog/` — markdown posts (content collection defined in `src/content.config.ts`)
- `src/components/` — `LatestPostBanner.astro` (homepage strip), `FloatingUpdate.astro` (site-wide
  floating "New update" card, dismissible via sessionStorage, hidden on the latest post's own page)
- `src/data/site.ts` — nav, contact details, service rows
- `src/styles/global.css` — design tokens (ink/paper/teal/brass palette, Instrument Serif + Manrope)
