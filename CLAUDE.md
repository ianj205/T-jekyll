# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

This is a **Jekyll 4.2 static site** deployed on [Render](https://render.com). It serves as a minimal, demonstration-grade Jekyll blog using the default Minima theme. The live site is at `https://jekyll.onrender.com`.

## Tech Stack

| Component | Version | Role |
|-----------|---------|------|
| Ruby | 3.0.0 | Runtime language |
| Jekyll | ~> 4.2.0 | Static site generator |
| Minima | ~> 2.5 | Default Jekyll theme |
| Kramdown | 2.3.1 | Markdown processor |
| Liquid | 4.0.3 | Template engine |
| Rouge | 3.26.0 | Syntax highlighting |
| jekyll-feed | ~> 0.15.0 | RSS/Atom feed generation |
| Bundler | 2.2.4 | Ruby dependency manager |

## Repository Structure

```
T-jekyll/
├── _config.yml                  # Jekyll site configuration (restart server after changes)
├── _posts/                      # Blog post content files
│   └── YYYY-MM-DD-title.ext     # Post naming convention (required)
├── index.md                     # Homepage (layout: home)
├── about.md                     # About page (layout: page, permalink: /about/)
├── 404.html                     # Custom 404 error page
├── Gemfile                      # Ruby gem dependencies
├── Gemfile.lock                 # Locked dependency versions (commit this file)
├── .ruby-version                # Ruby version pin (3.0.0)
├── .gitignore                   # Excludes _site/, .sass-cache/, .jekyll-metadata
├── LICENSE                      # MIT License
└── README.md                    # Brief project description and Render deploy link
```

**Generated at build time (not in git):**
- `_site/` — compiled static output

## Development Workflow

### Setup

```bash
# Install Ruby 3.0.0 (use rbenv or rvm)
bundle install
```

### Local Development Server

```bash
bundle exec jekyll serve
```

- Starts at `http://localhost:4000` by default
- Auto-regenerates on file changes (except `_config.yml`)
- **Restart the server** after any changes to `_config.yml`

### Building the Site

```bash
bundle exec jekyll build
```

Output is written to `_site/`.

### Updating Dependencies

```bash
bundle update        # Update all gems within Gemfile constraints
bundle update <gem>  # Update a specific gem
```

Always commit `Gemfile.lock` after updating.

## Content Conventions

### Blog Posts

- Live in `_posts/`
- File name **must** follow: `YYYY-MM-DD-title-with-hyphens.markdown` (or `.md`)
- All posts require YAML front matter:

```yaml
---
layout: post
title:  "Post Title Here"
date:   2024-01-15 10:00:00 -0800
categories: category1 category2
---
```

- Categories affect the URL: `/:categories/:year/:month/:day/:title`

### Pages

- Markdown (`.md`) or HTML files at the root
- Require YAML front matter with `layout` and optionally `permalink`:

```yaml
---
layout: page
title: Page Title
permalink: /custom-url/
---
```

### Code Highlighting

Use Liquid tags for syntax-highlighted code blocks:

```liquid
{% highlight ruby %}
def hello(name)
  puts "Hi, #{name}"
end
{% endhighlight %}
```

Or standard fenced code blocks (kramdown supports GFM):

````markdown
```ruby
def hello(name)
  puts "Hi, #{name}"
end
```
````

## Site Configuration (`_config.yml`)

Key settings:

| Key | Current Value | Notes |
|-----|--------------|-------|
| `title` | `Jekyll on Render` | Site name shown in header |
| `url` | `https://jekyll.onrender.com` | Production base URL |
| `baseurl` | `""` | No subdirectory path |
| `permalink` | `/:categories/:year/:month/:day/:title` | URL structure for posts |
| `theme` | `minima` | Active theme gem |
| `markdown` | `kramdown` | Markdown processor |
| `plugins` | `[jekyll-feed]` | Active plugins |

`_config.yml` is **not hot-reloaded** — restart `bundle exec jekyll serve` after changes.

## Deployment

The site deploys to **Render**. The README links to `https://render.com/docs/deploy-jekyll` for deployment setup. No CI/CD configuration files are present in the repository.

## Testing

There is no automated test suite. Verification is manual:

1. Run `bundle exec jekyll serve` and check `http://localhost:4000`
2. Confirm posts render at their expected URLs (`/:categories/:year/:month/:day/:title`)
3. Verify RSS feed at `/feed.xml`
4. Check the 404 page by visiting a nonexistent path

## Git Conventions

- The `master` branch is the primary/production branch
- `Gemfile.lock` is committed and should be kept up to date
- `_site/`, `.sass-cache/`, and `.jekyll-metadata` are gitignored and should never be committed
- Dependency bump commits from Dependabot follow the pattern: `Bump <gem> from X to Y`
