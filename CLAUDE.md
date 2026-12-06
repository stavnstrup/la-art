# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Hugo static site for the artist Lisbeth Aggerbeck (lisbethaggerbeck.dk), deployed on Netlify (`netlify.toml` pins `HUGO_VERSION`). Bilingual: Danish (default, `content/da`, served at root) and English (`content/en`). No theme — all templates live in `layouts/`. There are no tests or linters.

## Commands

```sh
npm install            # postcss + autoprefixer (used only in production builds)
hugo server            # dev server; SCSS compiled with Dart Sass, no PostCSS
hugo server -D         # also render drafts — needed for the labels/værkliste pages
hugo                   # production build to public/ (Dart Sass → PostCSS → minify → fingerprint)
```

Requires Hugo extended plus a `dart-sass` binary on PATH (see `layouts/_partials/head.html`).

## Content model

- Artworks are page bundles under `content/{da,en}/{painting,paperpainting,drawing}/<slug>/` containing `index.md` + the image. Each section's `_index.md` cascades `type: art`, so they render via `layouts/art/`.
- Artwork front matter (`id`, `title`, `height`, `width`, `method`, `year`, `price`, `exPrice`, `status`, `fileName`, `medie`, `draft`, `weight`, `exhibition`, `exOrder`, `labels`) is **generated**, not hand-written: `scripts/csv2md` reads `scripts/LA-ART-data - {painting,drawing,paperpainting}.csv` (exports of a spreadsheet, untracked) and writes both language versions. Change data in the CSVs and regenerate rather than editing many `index.md` files by hand. Run scripts from inside `scripts/`.
- `status: "privat"` means privately owned — price is replaced by the i18n `privat` string. `params.showPrices` in `hugo.toml` controls whether prices show in galleries.
- The `content/{da,en}/exhibition/index.md` page is a hand-maintained list of exhibitions, grouped under Kommende/Nuværende/Tidligere (Upcoming/Current/Past). Within each group the newest exhibition is always listed first.

## Exhibition printouts (labels & værkliste)

The `labels` section (cascade `draft: true`, so dev-only) produces printable material for the current exhibition:

- `data/udstilling.json` is the **active** exhibition. The dated `data/YYYY-<name>.json` files are archives; `udstilling.json` is a copy of the current one.
- `scripts/syncExhibition <json>` builds such a file from the CSVs' `exhibition`/`labels` columns (`x` = included): IDs go into `painting`/`paperpainting`/`drawing`, plus `labelsInclude` (labels only) and `labelsExclude` (on show but no label).
- `_shortcodes/makelabels.html` (used by `ark1..4.md`, 10 labels per sheet via `start`/`end`) selects pages by matching `Params.id` against the IDs in `udstilling.json`. Note the manual loop instead of `where ... "in"` — an int/uint64 type mismatch broke that in newer Hugo.
- `_shortcodes/assetlist.html` (værkliste) uses `udstilling.json` only for the header text; the artworks themselves come from front matter `exhibition: "x"`, sorted by `exOrder`.

## Images

`_shortcodes/img.html` and `layouts/art/section.html` generate responsive `srcset` webp resizes from page-bundle resources; the single-artwork page (`layouts/art/page.html`) serves the original image.
