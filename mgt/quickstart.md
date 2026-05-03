# SNDevs Site — Quickstart

## Prerequisites

- Ruby 2.7+ (macOS ships with it; `ruby -v` to check)
- Bundler (`gem install bundler`)

## Setup

```bash
git clone https://github.com/sndevs/sndevs-com.git
cd sndevs-com
bundle install
```

## Local dev server

```bash
bundle exec jekyll serve --livereload
```

Opens at [http://localhost:4000](http://localhost:4000). Changes auto-reload.

## Structure

| Path | Purpose |
|------|---------|
| `_config.yml` | Jekyll configuration |
| `_pages/` | Static pages (about, faq, 404) |
| `_posts/` | Blog posts (date-prefixed markdown) |
| `_data/navigation.yml` | Site navigation links |
| `_sass/minimal-mistakes/skins/_sndevs.scss` | Brand color skin |
| `assets/css/main.scss` | Font imports and style overrides |
| `_includes/head/custom.html` | Google Fonts and favicon |
| `mgt/` | Management docs (excluded from build) |

## Adding a page

Create a markdown file in `_pages/` with front matter:

```yaml
---
title: "Page Title"
permalink: /your-page/
---

Your content here.
```

Then add it to `_data/navigation.yml` if it should appear in the nav.

## Adding a post

Create a file in `_posts/` named `YYYY-MM-DD-title.md`:

```yaml
---
title: "Post Title"
date: YYYY-MM-DD
---

Post content here.
```

## Deployment

Pushes to `main` auto-deploy via GitHub Pages. The CNAME file maps to sndevs.com.
