# Personal website: Miguel Sousa Lobo

Academic website for Miguel Sousa Lobo (Associate Professor of Decision Sciences, INSEAD, Singapore), hosted on GitHub Pages. This file briefs Claude Code on the structure, the content sources and the conventions to follow.

## Stack

- Jekyll, built by GitHub Pages (no GitHub Actions workflow needed). Use only plugins that GitHub Pages supports.
- Content is Markdown pages at the root plus YAML data files in `_data/`. Pages render their content from the data files with Liquid.
- Layouts, includes and styles are not written yet (`_layouts/`, `_includes/`, `assets/css/`). Until they are, GitHub Pages applies its default theme.
- Local preview: `bundle install` then `bundle exec jekyll serve` (requires Ruby; the `Gemfile` pins `github-pages`). Without Ruby, push to GitHub and check the published site.

## Folder structure

| Path | Contents |
|---|---|
| `_config.yml` | Site settings; excludes `CLAUDE.md` and `sources/` from the build |
| `index.md` | Home page: name, position, bio, links |
| `research.md` | Research streams (defined in its front matter) with the papers in each, plus INSEAD Knowledge articles |
| `publications.md` | Publication list grouped by type, rendered from `_data/publications.yml` |
| `teaching.md` | Teaching areas; programmes still to be added |
| `_data/profile.yml` | Name, title, contact, education, positions, links, research and teaching areas, Scholar metrics, short and long bio |
| `_data/publications.yml` | All publications, one record each (single source of truth) |
| `_data/writing.yml` | INSEAD Knowledge articles |
| `assets/files/publications.bib` | BibTeX for all publications |
| `assets/img/` | Photo (not yet added) |
| `sources/` | Captures of the INSEAD profile and Google Scholar (30 Nov 2026) and the discrepancies between sources; not published |
| `_starter/` | Earlier placeholder page (`index.html`) and stylesheet (`style.css`); not published. The stylesheet may be reused for the design |

## Content rules

- `_data/publications.yml` is the single source of truth for publications. When a record changes, update `assets/files/publications.bib` to match. Research streams refer to papers by `id`.
- Author order, volume, issue and pages follow the publisher record (Crossref), not the INSEAD page; see `sources/discrepancies.md`.
- Citation counts and Scholar metrics are dated snapshots (`as_of`). Do not present them as current without refreshing. Google Scholar blocks scripted access, so refresh by hand from the profile page.
- Positions, dates and titles come from `_data/profile.yml`. Do not add facts that are not in the data files or `sources/`; ask instead.
- `TODO` marks items that need input from Miguel. On pages, keep TODOs inside HTML comments so they are not published.

## Writing conventions

- Plain, precise, analytical prose. No promotional language or superlatives.
- American spelling in prose (judgment, modeling, optimization, center). Keep official names as they are (the course "Uncertainty, Data and Judgement", ADGM).
- Bios in the third person ("Miguel Sousa Lobo is...").
- Avoid em dashes; use commas, colons or parentheses. Avoid forced idioms and constructions such as "is where X lives", "is the whole game", "earns its keep".
- Paper titles in title case as published; journal names in italics; DOIs linked as `https://doi.org/<doi>`.

## Open items

- Photo: the INSEAD profile photo is 329×329 px (URL in `sources/insead-profile.md`). A higher-resolution photo is needed in `assets/img/`, matching `photo` in `_data/profile.yml`.
- CV: the INSEAD "Download CV" link opens a PDF that was not captured. Save it as `assets/files/cv.pdf` if the site is to link it.
- Title: he is no longer Chair of the Decision Sciences area, although some INSEAD pages still say so. Never describe him as current Chair.
- Years for education and positions (other than the Middle East Campus, 2013–2019).
- Teaching programmes and courses; current working papers; ORCID, SSRN and LinkedIn links; dates of the INSEAD Knowledge articles.
- Repository name and domain (`<username>.github.io` for a user site); then set `url` in `_config.yml`.
- Items in `sources/discrepancies.md`.
