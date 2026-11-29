# copilots-for-isabelle.github.io

The website of the Copilots for Isabelle organization, built with
[Hugo](https://gohugo.io) and a layout of its own (no theme), styled after
[formalproof.ai](https://formalproof.ai).

```bash
hugo server     # preview at http://localhost:1313, reloads on save
hugo            # build into public/
```

CI pins Hugo 0.170.1 (`.github/workflows/pages.yml`); use that version or newer.

```
hugo.toml                    title, description, links, header menu
content/_index.md            the home page: heading, lead, the Overview text
data/team.toml               the team; photos in assets/images/team/
data/universities.toml       the universities' logos and where they sit on the team grid
data/publications.toml       publications and formal developments, newest first
layouts/baseof.html          the page skeleton
layouts/home.html            the home page: Overview, Team, Publications
layouts/_partials/team.html, publications.html   the two lists
layouts/page.html            a single page
layouts/section.html         a folder of pages, listed as cards
layouts/404.html             page not found
layouts/robots.txt           points crawlers at the sitemap
layouts/_partials/           head (metadata), header, footer
assets/css/main.css          the one stylesheet, minified and fingerprinted by Hugo
static/images/               the Isabelle logo, light and dark; logos/ the universities'
.github/workflows/pages.yml  build on every push to main, deploy once public
```

## Content

- **Home page**: `content/_index.md`. `heading` may mark a word with `*...*`, which
  is set in the accent red; `lead` is the line under it; the body is the Overview.
- **Team**: one `[[members]]` per person in `data/team.toml`, with `given`,
  `family`, `role` (`investigator` or `researcher`), `affiliation`
  (`University of Sheffield`, ...), `photo`, a file in `assets/images/team/`,
  and `url`, the homepage the name links to.
  The caption reads "Given Family" and under it "(role, affiliation)". Everyone is shown the same way, in one list sorted by
  family name, whatever the order in the file or the role. Hugo crops each photo
  to a square around the face (`Smart` anchor) and converts it to WebP; if a crop
  goes wrong, set `anchor` on that person to one of Hugo's anchors (`Top`,
  `Center`, `Left`, ...). Photos must carry no metadata (camera, location):
  strip it with `exiftool -all= -tagsfromfile @ -icc_profile` before committing.
- **Past interns**: one `[[interns]]` each in `data/team.toml`, with `given`, `family`
  and optionally `url`. They are listed by name under "Past Interns", below the team
  grid, sorted by family name.
- **University logos** sit on the team grid next to their people, placed by
  `row`, `column` and optional `rows`/`columns` spans in `data/universities.toml`.
  The people fill rows 2-3, columns 2-4, alphabetically; row 1 is above them,
  column 1 to their left, row 4 below. When the team changes, re-place the logos.
  In dark mode each logo gets a white plate so it keeps its own colors.
- **Publications**: one `[[entries]]` in `data/publications.toml` each, with
  `authors`, `title`, `venue`, `date` (`"YYYY-MM-DD"`, the first public version)
  and `url`, optionally a `note` shown on its own line under the venue (e.g.
  "To appear in ..."). They are shown newest first by `date`, whatever the order in the
  file; the year printed after the venue is taken from `date`. Venues follow
  DBLP's style. Write `authors` in full: the page shortens first names to
  initials ("K. Kappelmann"), keeping the last word as the family name.
- **A page**: `content/<name>.md` with a `title` (and optionally `description` for
  search and social cards, `lead` for the line under the heading) is served at
  `/<name>/`.
- **A section**: a folder `content/<name>/` with an `_index.md` lists the pages in
  it as cards.
- No `content/quaaa/` or `content/formalproof.ai/`: those URLs belong to the
  project site https://copilots-for-isabelle.github.io/quaaa/ and the redirect
  to https://formalproof.ai.

## Style

The palette, fonts (Inter and JetBrains Mono, from Google Fonts) and components
are taken from formalproof.ai's `assets/style.css` and `assets/quick-start.css`:
the tokens on `:root`, the dark set under `prefers-color-scheme`, the prose
column, code blocks, cards and footer. They are copies, so a change to the
palette there has to be made here by hand.

Code blocks are highlighted by Hugo with classes (`noClasses = false`), and
`main.css` maps the few token classes it colors onto the palette.

## Publishing

The workflow builds the site on every push to `main`. While the repository is
private, the deploy job is skipped (the free plan does not publish Pages from
private repositories), so the build only checks that the site compiles.

At launch:

1. Settings → General → Change visibility → Public.
2. Settings → Pages → Source: **GitHub Actions**.
3. Actions → Pages → Run workflow (or push to `main`).
