# Quan Zhou's website

GitHub Pages builds this site with Jekyll. All pages share `_layouts/default.html` and `assets/css/main.css`.

## Update the site

| Content | File |
| --- | --- |
| About | `_pages/about.md` |
| Profile, contact links and CV URL | `_config.yml` under `author` |
| Research | `_data/papers.yml` |
| Teaching | `_data/teaching.yml` |

Research groups papers by `status`. Use `Published`, `Under Review` or `Working`. Each entry displays its `citation` or falls back to its `title`. The last two groups share one numbered list.

## Enable a page

Talks, Portfolio and CV are disabled in `_pages/`. To publish Talks, edit `_pages/talks.md` and set `published: true`. Jekyll will include it at `/talks/`, in the navigation and in the sitemap. The About page links directly to the CV PDF even when the CV page is disabled.

To add a new page, copy `_pages/talks.md`, then change its title, permalink and navigation settings. The menu sorts published pages by `nav_order` and uses `nav_title` when present. Omit `nav_order` to publish a page without listing it in the menu.

The original posts and notebook files are preserved under `_archive/`. They are excluded from the generated site. Restoring the math post also requires its notebook link and MathJax.

## Preview with Docker

Run `docker compose up -d` from the repository root and open [localhost:4000](http://localhost:4000/). The container uses the GitHub Pages image's bundled gems and watches the read-only source directory. Changes to pages, data and CSS trigger a rebuild and browser refresh.

Run `docker compose restart site` after editing `_config.yml`. Run `docker compose down` to stop the preview.

## Preview with Ruby

With Ruby and Bundler installed, run

```sh
bundle install
bundle exec jekyll serve
```

Run `bundle exec jekyll build` to generate `_site/`.

## Credits

Adapted from [AcademicPages](https://github.com/academicpages/academicpages.github.io) and Michael Rose's [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) under the [MIT license](LICENSE). The four icons in `assets/icons.svg` were converted from [Font Awesome Free](https://fontawesome.com/) glyphs by Fonticons, Inc. under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
