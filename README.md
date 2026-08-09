# rocharm.dev

Ricardo Rocha's blog about the shift in software engineering driven by AI:
moving from hands-on coding toward system design and orchestration, and
grounded, non-hype notes on working with AI tooling day to day.

Built with [Jekyll](https://jekyllrb.com/) and the
[Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme,
loaded via the [remote theme](https://mmistakes.github.io/minimal-mistakes/docs/quick-start-guide/#remote-theme-method)
method so theme updates are just a `bundle update`.

## Local development (macOS)

### 1. Ruby toolchain

Check what you already have:

```bash
ruby -v      # want 3.x, not the macOS system Ruby (2.6)
rbenv -v
bundle -v
```

If any are missing, install with [Homebrew](https://brew.sh/):

```bash
brew install rbenv ruby-build
rbenv install 3.3.6
rbenv global 3.3.6

# add rbenv to your shell (zsh is the macOS default)
echo 'eval "$(rbenv init - zsh)"' >> ~/.zshrc
source ~/.zshrc

gem install bundler
```

Verify with `ruby -v` — it should print the rbenv-managed 3.3.6, not
`/usr/bin/ruby`. If it still shows the system Ruby, open a new terminal tab
(rbenv shims need a fresh shell) and re-check `which ruby` (expect
`~/.rbenv/shims/ruby`).

### 2. Install gems and serve

```bash
bundle install
bundle exec jekyll serve
```

Visit `http://localhost:4000`. `jekyll serve` watches for file changes and
rebuilds automatically; add `-l` (`--livereload`) to also auto-refresh the
browser.

## Deployment

Deployment is handled by `.github/workflows/pages.yml`, which builds the
site with Jekyll and publishes it via GitHub Actions on every push to
`main` (this avoids the version limits of GitHub Pages' built-in Jekyll
build, so the Gemfile above is free to use current Jekyll/theme versions).

One-time repo setup: **Settings → Pages → Build and deployment → Source →
GitHub Actions**.

## Custom domain (rocharm.dev)

Once the domain is confirmed/purchased:

1. Add a file named `CNAME` (no extension) at the **repository root**
   containing just:
   ```
   rocharm.dev
   ```
   This file is picked up by the Pages build automatically — don't put it
   under `_site` or a subdirectory. (GitHub also lets you set this from
   **Settings → Pages → Custom domain**, which writes the same file back
   into the branch Pages deploys from.)
2. At your DNS provider, point the domain at GitHub Pages:
   - Apex (`rocharm.dev`): four `A` records to GitHub's Pages IPs
     (`185.199.108.153`, `.109.153`, `.110.153`, `.111.153`), or an `ALIAS`/`ANAME`
     record if your DNS provider supports one.
   - `www.rocharm.dev` (optional): `CNAME` record to `r0charm.github.io`.
3. Back in **Settings → Pages**, re-enter the custom domain once DNS has
   propagated and enable **Enforce HTTPS**.

Full reference: <https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site>.
