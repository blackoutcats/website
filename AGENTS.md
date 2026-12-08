# AGENTS.md — Rules for editing this site

Guidelines for AI agents (and humans) making changes to the BlackOutCats Studio website.

## Project overview

A single-page website that mimics the studio's itch.io creator profile
(https://boc-studio.itch.io/). It lists the studio's games with covers,
descriptions, and links to their itch.io pages.

## Tech rules

- **One self-contained `index.html`**: all markup and CSS live in that file.
- **No JavaScript.** Everything is plain HTML + CSS.
- **All pictures are vendored.** Every image lives in `images/` and is
  referenced with a relative path (`images/...`). Never hotlink images from
  external CDNs. The only remaining absolute URLs are:
  - `og:image` / `twitter:image` meta tags (link scrapers require absolute
    URLs; they point at this repo's own `og-image.jpg` served by GitHub Pages).
  - Navigational links (itch.io game pages, social profiles).

## Design system

Theme colors are defined as CSS variables in `:root` — always use the
variables, do not hardcode colors:

| Variable      | Value     | Usage                          |
|---------------|-----------|--------------------------------|
| `--ui-bg`     | `#5b4c32` | header band background         |
| `--page-bg`   | `#ffb432` | page background                |
| `--panel-bg`  | `#f5aa28` | panels                         |
| `--border`    | `#cd8a16` | borders, accent chips          |
| `--text`      | `#222222` | main text                      |
| `--text-soft` | `rgba(34,34,34,.75)` | descriptions        |
| `--text-faint`| `rgba(34,34,34,.5)`  | tags                |
| `--radius`    | `26px`    | global border radius (itch.io look) |

Font: `sans-serif` stack. Link color: black (`--link`), no underline until hover.

## Layout rules

- **Fixed-size game cards.** Cards are always 315px wide (the cover images'
  natural 315×250 size). Cards must never scale with window size — they only
  reflow to fewer columns. Grid: `grid-template-columns: repeat(auto-fill,
  min(315px, 100%))`.
- **Max 3 games per row.** Content container (`--inner_column` /
  `.profile_content`) max-width is `1015px` (= 3×315 + 2×15 gaps + 2×20 padding).
- **Center the games as a group on the page**: `.game_grid` uses
  `justify-content: center`. Text inside each card stays left-aligned.
- **No responsive scaling.** No `@media` queries; the header title and cards
  keep a fixed size at every viewport width.

## Game card structure

Each `.game_cell` contains, in order:

1. `.game_thumb` — cover image wrapped in a link to the game's itch.io page.
2. `.game_title` — title, also linked to the itch.io page. No price tag.
3. `.game_text` — short description.
4. `.game_tags` — comma-separated bold tags (genre and/or platform), e.g.
   `Survival, Windows`. No `Tags:` prefix. Styled 12px bold `--text-faint`.

No author/credit line inside cards.

## Header

- Dark band (`--ui-bg`) with a circular 56px avatar (`.avatar`, uses
  `images/og-image.jpg`) to the left of the studio name
  **"BlackOutCats Studio"** in an `<h1>`.
- Below the header, a `.user_links` row: itch.io profile, X/Twitter, Bluesky —
  icons must be inline SVGs filled with `currentColor`, each with an
  `aria-label`. No footer with "itch.io · Community profile".

## Link previews (SEO)

- `og:*` and `twitter:card` (type `summary`) meta tags in `<head>`.
- Preview image is `images/og-image.jpg` (399×399), referenced with its
  deployed absolute URL `https://blackoutcats.github.io/website/images/og-image.jpg`.
- If the deployment URL ever changes (e.g. custom domain), update `og:url`
  and both image URLs.

## Git conventions

- Commit messages use conventional-commit prefixes: `feat:`, `fix:`.
- Multi-line commits add a Linux-kernel-style trailer on its own line after a
  blank line:
  `Assisted-by: GLM-5.3-Flash (OpenCode)`
- Pushing to the remote is the human operator's responsibility. Agents must
  not push by default — only when explicitly instructed. (Branch: `master`.)

## Verification workflow

- Before committing visual changes, render the page and inspect a screenshot:
  `chromium --headless --disable-gpu --no-sandbox --window-size=1200,900
  --screenshot=/tmp/opencode/site.png "file://$PWD/index.html"`
- Verify centering, card sizes, and that all images load from `images/`.
