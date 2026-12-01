# Dark Sky Dispatch: a boxlang-ssg demo site

A complete, fictional blog for the made-up Cinder Ridge Astronomy Club, built with [boxlang-ssg](https://github.com/robertz/boxlang-ssg) 1.2. It exists to show every feature of the generator in one working site. Every person, place and observation in it is invented.

The generator skips `README.md` at the site root, so this file is not published.

## Run it

Requires BoxLang 1.19+ and boxlang-ssg 1.2.0 or later (`redirectFrom`, `prc.toc`, `assetUrl()` and dates from git are not in 1.1).

```sh
install-bx-module boxlang-ssg bx-yaml bx-markdown bx-jsoup
ssg serve            # http://localhost:8080/, live reload
ssg build            # writes _site/
ssg build --drafts   # also builds the draft and the future-dated post
ssg check            # builds, then reports internal links that point at nothing
```

`install-bx-module` creates the `ssg` command in `~/.boxlang/bin/`; put that folder on your `PATH`. Without it, write `boxlang module:ssg` in place of `ssg`.

## Where each feature lives

| Feature | Where to look |
|---|---|
| Markdown posts with YAML front matter | `posts/*.md` |
| A post written as a BoxLang template, reading CSV data | `posts/light-pollution-survey.bxm` |
| Folder defaults (`type`, `author`, `categories` for every post) | `posts/_defaults.yml` |
| Date taken from the file name | `posts/2026-01-12-first-light-for-the-dispatch.md` (no `date` key) |
| Future-dated post, hidden until `--drafts` or its date | `posts/2026-12-14-geminids-watch-party-report.md` |
| Draft (`published: false`) | `posts/comet-hunting-draft.md` |
| `slug` override | `posts/how-to-read-a-star-chart.md` → `/2026/02/star-charts-101/` |
| Permalink pattern per type | `permalinks.post` in `ssg-config.json` → `/:year/:month/:slug/` |
| Excerpts: front matter `excerpt`, `<!--more-->`, first paragraph | `choosing-your-first-telescope.md`, `messier-marathon-2026.md`, `perseids-from-the-ridge.md` |
| Previous / next links | `_includes/post.bxm` (`prc.previous`, `prc.next`) |
| Table of contents from `prc.toc` | "On this page" in `_includes/post.bxm`, shown on posts with three or more `##`/`###` headings |
| Redirects from old URLs (`redirectFrom`) | `posts/how-to-read-a-star-chart.md` → `/2026/02/how-to-read-a-star-chart/` and `/guides/star-charts.html` redirect to `/2026/02/star-charts-101/` |
| Tags, one page per tag, tag cloud | `tags.bxm` → `/tags/<tag>/`, `tag-index.bxm` → `/tags/` |
| Custom taxonomy (`categories`) | `taxonomies` in `ssg-config.json`, `categories.bxm`, `category-index.bxm` |
| Pagination over a collection | `blog.bxm` → `/blog/`, `/blog/page/2/`, … |
| Pagination over a data struct, merged into `prc` | `authors.bxm` + `_data/authors.yml` → `/authors/<id>/` |
| YAML data | `_data/authors.yml`, `_data/events.yml` (`events.bxm`) |
| CSV data | `_data/observations.csv` (`observing-log.bxm`), `_data/sky-quality.csv` |
| JSON data in a nested folder | `_data/nav/main.json`, `_data/nav/footer.json` → `collections.global.nav.*` |
| Layout, views and partials | `_includes/layouts/main.bxm`; views `page`, `post`, `wide`; `_includes/partials/` |
| Choosing a view per page | `view: wide` on the listing pages |
| Layout and view front matter filling missing keys | `ogImage` in `layouts/main.bxm`, `bodyClass` in each view (overridden by `index.bxm`) |
| Helper functions for every template | `_includes/applicationHelper.bxm` (`formatDate`, `readingTime`, `tagUrl`, `authorOf`, `relatedPosts`, …) |
| Custom config keys read in templates | `site` in `ssg-config.json` → `config.site.*` |
| `baseUrl`, `relUrl()`, `absUrl()`, `prc.absoluteUrl` | canonical and Open Graph tags in the layout, `feed.xml`, `sitemap.xml`, `robots.txt`, `llms.txt` |
| `assetUrl()`: a content hash on the stylesheet URL | `_includes/layouts/main.bxm` → `/assets/css/site.css?v=…` |
| Nested folder `index` page | `about/index.md` → `/about/` |
| Atom feed with authors, categories and full content | `feed.bxm` → `/feed.xml` |
| Sitemap, with `lastmod` from git history (`prc.lastModified`) | `sitemap.bxm` → `/sitemap.xml` |
| Page list for AI agents | `llms.bxm` → `/llms.txt` |
| Non-HTML output with `fileExt` | `robots.bxm` → `/robots.txt` |
| `layout: none` | `feed.bxm`, `sitemap.bxm`, `robots.bxm`, `llms.bxm` |
| `excludeFromCollections` | the feed, sitemap, robots, llms and `404.md` |
| Custom 404 page | `404.md` → `/404.html` |
| `passthru` | `assets/` is copied as-is |
| `ignore` | `notes/` is never built |
| `minify` | on in `ssg-config.json` |

## Notes

- `baseUrl` is set to `https://darksky.example.org/` so the feed and sitemap get absolute links. Change it before you publish. `serve` ignores it and previews at the root.
- Links written by hand inside Markdown (for example in `about/index.md`) cannot call `relUrl()`, so they assume the site is served from the root of its host. Templates use `relUrl()` throughout.
- In `collections`, the `content` of a `.bxm` document is its template source, not its rendered output. So the feed only includes full content for Markdown posts, and post cards only show a reading time for them.
- `prc.lastModified` (the sitemap's `lastmod`) comes from each file's last commit, so it is right on a build server. A shallow clone has no history: the build warns and falls back to file modified times. Check out with full history (`fetch-depth: 0` with `actions/checkout`), or set `"gitDates": false`. Files you have changed but not committed keep their modified time.
- The events list compares dates with the build date. Events in the past drop off on the next build.
