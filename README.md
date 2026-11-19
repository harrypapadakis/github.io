# harrypapadakis.com

Personal academic website of Harry Papadakis, built with the
[Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template
and deployed to GitHub Pages by `.github/workflows/jekyll.yml` on every push to `main`.

## Where things live

| What | Where |
|---|---|
| Homepage (bio, research, news) | `_pages/about.md` |
| CV page | `_pages/cv.md` |
| CV PDF and its LaTeX source | `files/CV_Papadakis.pdf`, built from `_cv/CV_Papadakis.tex` with XeLaTeX |
| Publications | `_publications/` (one Markdown file per paper), PDFs in `files/` |
| Sidebar, site title, links | `_config.yml` (`author:` block) |
| Top menu | `_data/navigation.yml` |

## Run locally

```sh
docker compose build
docker compose run --rm -p 4000:4000 jekyll-site bundle exec jekyll serve -H 0.0.0.0 -w --force_polling --config _config.yml,_config_docker.yml
```

The page JavaScript must be built once before the local preview works (CI builds it on deploy):

```sh
npx uglify-js assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js
```

## Rebuild the CV PDF

```sh
cd _cv && xelatex CV_Papadakis.tex && cp CV_Papadakis.pdf ../files/
```
