# How this site works

Personal reference notes.
Not committed unless you decide to.

## Toolchain problem you hit

`bundle exec jekyll serve` failed with a bundler version mismatch.
Root cause: your shell is running the macOS system Ruby (2.6), not an rbenv-managed Ruby.
Gemfile.lock wants bundler 4.0.9, the system Ruby install doesn't have it.

Fix (from README.md):

```bash
brew install rbenv ruby-build
rbenv install 3.3.6
rbenv global 3.3.6
echo 'eval "$(rbenv init - zsh)"' >> ~/.zshrc
source ~/.zshrc
gem install bundler
```

Open a new terminal tab after this (rbenv shims need a fresh shell).
Verify with `which ruby` — expect `~/.rbenv/shims/ruby`, not `/usr/bin/ruby`.
Then:

```bash
bundle install
bundle exec jekyll serve
```

Visit `http://localhost:4000`.
Add `-l` (`--livereload`) to auto-refresh the browser on file changes.

## Stack

Static site generator: Jekyll.
Theme: Minimal Mistakes, loaded via `remote_theme` in `_config.yml` — not vendored in the repo.
Local `_layouts/`, `_includes/`, `_sass/` override matching theme files.
Jekyll checks local first, falls back to the theme.

## Repo structure

- `_config.yml` — site-wide settings: title, author, nav, plugins, permalinks, per-type defaults.
- `_pages/` — static pages (about, etc). Included via `include: [_pages]` since Jekyll skips underscore dirs by default.
- `index.md` — homepage.
- `_data/` — YAML/JSON data files, usable in templates.
- `assets/` — images, css, js, served as-is.
- `_site/` — build output. Gitignored, never edit directly.
- No `_posts/` yet. Blog posts go there, filename format `YYYY-MM-DD-title.md`. Front matter can stay minimal since `_config.yml` already sets defaults (`layout: single`, `author_profile: true`, `read_time: true`, etc.) for `type: posts`.

## Workflow

1. Edit files.
2. `bundle exec jekyll serve -l`, check `localhost:4000`.
3. Commit, push to `main`.
4. `.github/workflows/pages.yml` builds and deploys via GitHub Actions automatically. No manual deploy step.

## Adding a first post (not done yet)

Create `_posts/YYYY-MM-DD-title.md` with front matter:

```yaml
---
title: "Post title"
date: 2026-08-08
---
```

Content below the front matter in Markdown.
