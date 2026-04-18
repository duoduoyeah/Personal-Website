# Personal Website

Source for [duoduoyeah.github.io/Personal-Website](https://duoduoyeah.github.io/Personal-Website).

## Tech stack

- **Jekyll** — static site generator (`_config.yml`, `_layouts/`, `_includes/`, `_posts/`, `_pages/`).
- **GitHub Pages** — hosting, built from `main` via the `github-pages` gem.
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
_pages/                top-level pages (index, blog)
_drafts/               work-in-progress posts (previewed with --drafts, not published)
_posts/                dated blog posts (created when a draft is ready to ship)
assets/css/theme.css   dark-mode overrides
```

## Local preview

```bash
bundle install
bundle exec jekyll serve --drafts
```
