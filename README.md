# Tomorrow's Changelog

A daily, clearly labeled **speculative** changelog written from 2030 (`v2030.MM.DD`), where every future entry is footnoted to the real arXiv papers, GitHub repos and announcements of the day, with a plausibility line and a confidence %. Pipeline: **daily report → Hugo → GitHub Actions → GitHub Pages**.

Live: `https://t-el.github.io/tomorrows-changelog/`

Every day a new report lands in `content/reports/YYYY-MM-DD.md` on `main`, with commit message `report: YYYY-MM-DD`. That push triggers `.github/workflows/deploy.yml`, which builds with Hugo and deploys to GitHub Pages.

```
Report writer ──commit content/reports/YYYY-MM-DD.md──▶ main ──▶ GitHub Actions (hugo --minify) ──▶ GitHub Pages
```

## What's in the repo

| Path | What it does |
|---|---|
| `hugo.toml` | Site config: name, SEO, menus, palette defaults, monetization settings (empty = hidden on the public site). |
| `docs/report-style.md` | **The report spec**: front matter, section order, sourcing rules, safety line, checklist. |
| `content/reports/` | Daily reports. `2026-11-27.md` is the reference sample (footnotes via Markdown `[^s1]`). Permalinks: `/reports/YYYY/MM/DD/`. |
| `content/about/`, `content/advertise.md` | About page and Advertise page (mailto `elkarroumytaha@gmail.com`). |
| `scripts/publish-report.sh` | Validates a report (front matter + required sections), build-checks it, commits and pushes. |
| `layouts/_partials/get_cover.html`, `get_cover_base.html`, `cover.html`, `templates/` | Auto-generated cover images and Open Graph / Twitter share tags. |
| `layouts/_partials/extend_head.html`, `extend_post_content.html` | Money blocks (AdSense, newsletter, sponsor, affiliates), rendered only when configured. |
| `layouts/_partials/social_icons.html`, `footer.html` | Subpath-safe RSS icon; footer without personal links. |
| `assets/css/extended/theme.css` | Retro-futurist sunset palette: indigo night, amber + magenta (dark default, warm-paper light). |
| `layouts/single.html` | PaperMod single template plus an automatic "Speculative" notice above every report. |
| `assets/images/cover-base.png.b64` | Branded 1200×630 cover base, stored base64 and decoded by Hugo at build time. |
| `assets/fonts/*.ttf.b64` | Chakra Petch (SIL OFL, see `OFL.txt`), Latin subset, base64, decoded at build to paint the title and the `v2030.MM.DD` line on synthwave covers. |
| `.github/workflows/deploy.yml` | Build and deploy to Pages on every push to `main`. PaperMod is checked out pinned to commit `118119693d8b5ac211b939775678310973bcb232` (no submodule; `themes/` is gitignored). |

Why base64 assets: the repo is managed through the GitHub API (text files only), so binary images and fonts are stored as `.b64` and decoded with `resources.FromString … encoding.Base64Decode` during the build. To change the cover, edit a PNG locally and run `base64 -w0 cover-base.png > assets/images/cover-base.png.b64`.

Built in: RSS (`/tomorrows-changelog/index.xml`, plus `/reports/index.xml` and per-tag feeds), `sitemap.xml`, `robots.txt`, tags, archive, search, reading time, share buttons.

## Cover images

Every report gets a cover (and matching `og:image` / `twitter:image`) automatically: Hugo paints the title and date onto the cover base. To use a custom image, put it under `static/images/` or `assets/images/` and set (no leading slash, so the `/tomorrows-changelog/` subpath stays intact):

```yaml
cover:
  image: "images/my-cover.png"
  alt: "Short description"
```

## Setup

1. Repo: `t-el/tomorrows-changelog` (public).
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. Actions → "Deploy Hugo site to GitHub Pages" → run (or push any commit). `baseURL` is injected by `actions/configure-pages`.

Daily writer: a scheduled Grok Bot routine reads the last few days of arXiv, GitHub trending and announcements, writes the speculative changelog per `docs/report-style.md`, and commits `content/reports/YYYY-MM-DD.md` with message `report: YYYY-MM-DD`. Locally you can use:

```bash
scripts/publish-report.sh /path/to/draft.md            # date defaults to today (Africa/Casablanca)
NO_PUSH=1 scripts/publish-report.sh draft.md           # commit only
```

### Local development

```bash
git clone https://github.com/adityatelange/hugo-PaperMod themes/PaperMod
(cd themes/PaperMod && git checkout 118119693d8b5ac211b939775678310973bcb232)
hugo server -D          # http://localhost:1313
```

## Monetization notes

Settings live in `[params.monetization]` in `hugo.toml`. A block renders only when its fields are filled in; empty means nothing appears on the public site.

1. **Newsletter**: set `newsletterAction` (Beehiiv, Buttondown, ConvertKit, MailerLite form action) and optionally `newsletterCTA`.
2. **Sponsors**: set `sponsorText` + `sponsorURL`. Good fits: AI/dev tools, futurism books and podcasts, conferences, research-heavy job openings. Label sponsored items. The `/advertise/` page is always public.
3. **Affiliates**: add `[[params.monetization.affiliates]]` entries (`name`, `url`, `blurb`); rendered with `rel="sponsored"` and a disclosure.
4. **AdSense**: after ~20–30 quality posts, set both `adsenseClient` and `adsenseSlotInArticle`. Keep the speculative labeling intact; ad networks dislike content that could read as fake news.

## Content policy

Every 2030 entry is speculative and must be footnoted to a real source; footnotes and the Today's signals list contain only real, checked links. No invented sources, quotes or facts about real people or companies. See `docs/report-style.md` §4.
