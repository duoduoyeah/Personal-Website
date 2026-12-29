# Personal Website

The Cloudflare build uses `https://duoduoyeah.com` at the domain root. The [GitHub Pages preview](https://duoduoyeah.github.io/Personal-Website/) keeps its existing `/Personal-Website/` path.

## Tech stack

- **Jekyll** — static site generator (`_config.yml`, `_layouts/`, `_includes/`, `_posts/`, `_pages/`).
- **Cloudflare Workers Static Assets** — serves the generated files in `_site/`. The `github-pages` gem supplies the Jekyll plugins for both builds.
- **Minima** — base theme, overridden where needed.
- **Custom CSS** — `assets/css/theme.css` with a 3-state (light / dark / system) toggle backed by `localStorage` and `prefers-color-scheme`.
- **Vanilla JS** — theme toggle in `_includes/header.html`; no framework, no build step.
- **Chart.js 4** — loaded from CDN per-post for interactive figures (see `_drafts/interactive-charts-with-chartjs.md`).
- **Ruby / Bundler** — `Gemfile` pins the `github-pages` gem set.

## Layout

```
_config.yml            site config
_layouts/home.html     post-list layout
_includes/             head + header partials (theme toggle lives here)
_pages/                top-level pages (index, publications)
_drafts/               writing drafts excluded from the site
_posts/                dated blog posts (created when a draft is ready to ship)
assets/css/theme.css   dark-mode overrides
```

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

## Cloudflare deployment

Connect this repository to Workers Builds with `main` as the production branch
and `duoduoyeah` as the Worker name. Keep automatic dependency installation
enabled. Leave the separate build command blank and use `npx wrangler deploy`
as the deploy command. Wrangler runs the production Jekyll build with
`_config.cloudflare.yml` before uploading the contents of `_site/`.

Run `bundle install` and `npx wrangler dev` to preview the domain-root build
locally. Run `npx wrangler deploy --dry-run` to check the build without publishing.
Manage the custom domains in the Cloudflare dashboard under **Settings → Domains & Routes**.
