# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page marketing site for Cabana Crêpes, a seasonal crêpe/ice-cream kiosk in Morges, Switzerland. The entire site is one static file, `index.html` (HTML + inline CSS + inline JS, no external JS framework, no build step). It's deployed as a static site (see `og:url` → `https://cabana-crepes.vercel.app/`), so there is no server-side code, no bundler, and no dependency manager — just open `index.html` directly in a browser or push to the static host to deploy.

## Commands

There is no build, lint, or test tooling in this repo (no `package.json`). To preview changes, open `index.html` in a browser, or serve the directory locally, e.g.:

```
npx serve .
```

Deployment is whatever push/upload flow the connected static host (Vercel) uses — there's no CLI config (`vercel.json`) checked in.

## Architecture

Everything lives in `index.html`, structured in three parts:

1. **`<head>`**: SEO/meta tags and a JSON-LD `CafeOrCoffeeShop` schema block (`schema.org`) — address, geo coordinates, and `openingHoursSpecification` are duplicated here in a machine-readable form, separate from the human-facing hours below. If business hours or address change, update **both** this JSON-LD block and `HOURS_DATA` in the script.
2. **`<style>`**: all CSS, driven by CSS custom properties defined once in `:root` (colors: `--lake-deep`, `--papaya`, `--coral`, etc.; layout: `--radius`). Change the palette/spacing by editing these variables rather than hunting for literal color values. Sections follow a shell pattern: `section > .wrap > .section-head + content-grid`.
3. **Body + `<script>`**: static markup for the header/hero/lieu/bachata/footer sections, plus two data-driven sections rendered by JS at load time — this is the main thing to know when editing content:
   - **`MENU_DATA`** (top of the `<script>` block) is the single source of truth for the menu. Each entry is a category card rendered into `#menu-grid` by `renderMenu()`. `type: "chips"` renders a flat pill list (e.g. ice cream flavors); `type: "list"` renders name/description rows. Optional `image`/`video`+`poster`/`wide`/`foot` fields control the card's visual and footer text. **To add/edit/remove a menu item, edit `MENU_DATA` only** — never hand-edit the `#menu-grid` HTML, it's overwritten on render.
   - **`HOURS_DATA`** + `SEASON_NOTE` drive `renderHours()`, which fills the hours card, highlights today's row, sets the header status pill (open/closed), and computes seasonal open/closed state from the current month (hardcoded March–October in `renderHours()`). Update `HOURS_DATA`/`SEASON_NOTE` here for hour changes — and remember to mirror any change into the JSON-LD `openingHoursSpecification` in `<head>` too.
   - **`EVENTS_DATA`** (right after `MENU_DATA`) drives `renderEvents()`, which renders into `#events-grid` in the "Actualités & événements" section. Only the **first 3 entries** are displayed (each gets a "Bientôt" badge) — there are no parsed dates, so keep the array manually sorted with the soonest event first and reorder/edit it each year. Set `sponsored: true` on an entry to give it the coral "Notre sponsoring" badge and border.

All images/video referenced by both the static markup and `MENU_DATA` live in `assets/`; when adding a menu item with a photo, drop the file in `assets/` and reference it by relative path.

The page is in French (`lang="fr"`) and content (menu copy, hours, address) should stay in French unless told otherwise.
