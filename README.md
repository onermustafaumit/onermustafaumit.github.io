# onermustafaumit.github.io

Personal site of Mustafa Ümit Öner. Plain Jekyll, built and hosted by GitHub Pages. There is no theme, no JavaScript and no build pipeline to maintain: push to `master` and GitHub rebuilds the site.

## Where things live

| To change…                         | Edit                          |
|------------------------------------|-------------------------------|
| Home page text                     | `index.md`                    |
| About / experience                 | `about.md`                    |
| Selected work                      | `work.md`                     |
| Research intro                     | `research.md`                 |
| Publications                       | `_data/publications.yml`      |
| Talks                              | `_data/talks.yml`             |
| Teaching                           | `_data/teaching.yml` (+ PDF in `files/`) |
| Name, job title, profile links, nav| `_config.yml`                 |
| Look and feel                      | `assets/site.css`             |
| Page frame (header/footer/meta)    | `_layouts/default.html`       |

Pages are Markdown. You can also use plain HTML inside them.

## Add a publication

Add an entry to `_data/publications.yml`, newest first within its group:

```yaml
- group: journal            # journal | preprint | abstract | interview
  authors: First Author, Mustafa Umit Oner, Last Author
  title: Paper title
  venue: Journal Name, 12(3):456
  year: 2026
  links:
    - { label: paper, url: "https://doi.org/..." }
    - { label: code, url: "https://github.com/..." }
  featured: >-              # optional: also shows on /research/ with this note
    One or two plain-language sentences.
```

`Mustafa Umit Oner` is bolded automatically.

## Add a talk or course

Append to `_data/talks.yml` (a title plus a list of events) or to `_data/teaching.yml` (put the syllabus PDF in `files/`).

## Add writing

There is no blog right now. To start one, create `_posts/YYYY-MM-DD-slug.md` with front matter `title:` and add `{ title: Writing, url: /writing/ }` to `nav` in `_config.yml`. You'll also need a `writing.md` page that lists `site.posts`. Only do this once there is a real article to publish.

## Preview locally

Requires Ruby (3.x) and Bundler.

```sh
bundle config set --local path vendor/bundle   # once
bundle install                                  # once, or after Gemfile changes
bundle exec jekyll serve --livereload           # http://127.0.0.1:4000
```

Optional check for broken internal links and images:

```sh
bundle exec jekyll build && bundle exec htmlproofer ./_site --disable-external
```

## Publish

Commit and push to `master`. GitHub Pages ("Deploy from a branch: master / root" in the repo's Settings → Pages) builds and publishes within a minute or two. To try larger changes first, work on a branch and preview locally. Only `master` is published.

## Technology and licences

- **Jekyll** (MIT), run by GitHub Pages through the `github-pages` gem (MIT).
- Plugins, all MIT and on GitHub Pages' allow-list: `jekyll-seo-tag` (meta, Open Graph, canonical URLs), `jekyll-sitemap` (`/sitemap.xml`), `jekyll-redirect-from` (keeps old URLs working).
- `html-proofer` (MIT), used for local checks only.
- No third-party themes, fonts, icons, images or scripts. Fonts are the visitor's system fonts. The favicon is a simple self-made monogram.
- Code in this repo is MIT. Text and portrait are © Mustafa Ümit Öner; syllabi use Bahçeşehir University templates. See `LICENSE`.
