# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, prerendered SvelteKit site that shows Karlsruhe's waste-collection
calendar on a map: pick a pickup day, toggle the waste types you care about, and
see the matching streets highlighted in each category's color. It covers all five
types the city publishes — **Sperrmüll** (Straßensperrmüll, the annual bulky-waste
date) plus the recurring **Restmüll**, **Bioabfall**, **Wertstoff** and **Papier** —
with Sperrmüll enabled by default. The runtime is **Bun**, the UI is **Svelte 5 +
SvelteKit (adapter-static)**, the map is **MapLibre GL** over OpenStreetMap raster
tiles. Deployed to GitHub Pages.

`README.md` is the user-facing overview (what the app does + how to refresh data);
this file is the detailed engineering reference. Keep the two in sync when the
data pipeline or commands change.

**Language convention.** Code, comments, and script log output are written in
**English**; the user-facing UI is in **German** (it's a Karlsruhe-local tool, so UI
strings in `src/` stay German). The word *Sperrmüll* is kept verbatim everywhere —
in German UI, in English comments, and in the source-site match strings.

## Commands

```bash
bun run dev            # local dev server (vite)
bun run build          # static build into build/  (set BASE_PATH for subpath hosting)
bun run check          # svelte-kit sync + svelte-check type checking
bun run data:cache     # Overpass-heavy: (re)build the committed caches in data/
bun run data:refresh   # cheap Karlsruhe-only scrape, regenerates static/data/*.json
```

There is no test suite. `bun run check` is the only verification gate. (Note: the
`scripts/` Bun files are outside the svelte-check tsconfig, so type errors there are
not caught by `bun run check` — run the scripts to validate them.)

Three env vars tune the scripts (all other knobs are now plain constants in
`scripts/lib/shared.ts`, `build-cache.ts`, and `refresh-data.ts` — edit them there
if you need to change batch sizes, retries, Overpass endpoint, etc.):

```bash
SPERRMUELL_YEAR=2026 bun run data:refresh      # target a specific calendar year (default: current year)
SPERRMUELL_QUICK=1 bun run data:cache          # smaller batches / lower concurrency
SPERRMUELL_LIMIT=50 bun run data:cache         # cap streets processed
```

## Architecture

The app is a **three-part pipeline**: a slow Overpass cache build, then a cheap
scrape that produces the JSON data files, then a purely static frontend that
renders them. Scripts share `scripts/lib/shared.ts` (the `declare const Bun` blocks
are intentional — the scripts are *not* part of the SvelteKit type world); the
frontend shares only the file contracts in `src/lib/types.ts`.

### Stage 0 — cache build (`scripts/build-cache.ts`, `bun run data:cache`)

Does **all** the slow, rate-limited, intermittently-flaky Overpass/OSM work and
writes two **committed** caches into `data/`:

- `data/osm-house-numbers.json` — normalized street → real OSM house numbers
  (year-independent). An empty array means "asked Overpass, none found".
- `data/geometry-cache.json` — normalized street → raw GeoJSON line/point ways,
  fetched in shrinking batches because Overpass intermittently returns partial
  `200 OK`s; genuinely unmapped streets fall back to a point.

Run **on demand**, not on every build. Progress is written after every Overpass
batch, so it is resumable without any signal handling. Because the results are
committed, CI never touches Overpass.

### Stage 1 — scrape (`scripts/refresh-data.ts`, `bun run data:refresh`)

The source site (`web4.karlsruhe.de/service/abfall/akal/akal_2024.php`, onto
which Karlsruhe consolidated all years) has no public calendar — you can only
POST a street + house number and read back that address's schedule. This script
reads the committed caches and probes **only** the (un-throttled,
parallelizable) Karlsruhe site, merges the fresh schedules with any existing
historical data in `static/data/*.json`, and writes two committed outputs:

- `static/data/calendar.json` — small, inlined into the prerendered HTML:
  `{ year, generatedAt, categories, days }`. `categories` is the source-of-truth
  list of the five waste types (key + German `label` + `color`); `days` is the
  sorted union of every pickup date, each tagged with which categories occur
  citywide that day (drives the date picker's highlight).
- `static/data/street-data.json` — large, fetched client-side: per street its
  `geometry` (`null` when OSM has none — still listed, just not drawn) and, per
  category, the **indices into `calendar.days`** on which it is collected.

**iCal-only recurring scrape + historical merge.** Karlsruhe discontinued
scheduled Straßensperrmüll starting in 2027, so new scrapes query only the
source's **iCal export** (`ical` form button) for the four recurring
categories (`Restmüll`, `Bioabfall`/`Biomüll`, `Wertstoff`, `Papier`). The iCal
returns the forward-looking schedule (~6.5 months from the query date, holiday
shifts already applied) in one request (`SUMMARY:` = category, `DTSTART` = date).
Unknown streets or unknown house numbers silently fall back to the default first
street, a street-wide calendar without house number, or a house-number range
(e.g. `0-36Z`), so `fetchRecurring` validates `X-WR-CALNAME` against the exact
`"Abfuhrtermine <street> <houseNumber>"` string (normalized) and falls through
valid-but-empty calendars (`OSM_PROBE_LIMIT` / `FALLBACK_PROBES`).

To preserve past dates (including historical 2026 Sperrmüll dates and earlier
months of the forward-only iCal window across mid-year refreshes), `main` loads
existing `static/data/*.json` schedules before writing and merges per `(street,
category)`: existing dates strictly before `fresh[0]` are kept, and overlapping
future dates are replaced by `fresh`.

Geometry assembly here is pure computation (no network): it loads the committed
geometry cache and joins each scraped street to its geometry, keeping `geometry:
null` for any street without a real (non-point) geometry rather than plotting a
meaningless dot — the point-fallbacks live only in the Stage 0 cache. It rounds
coordinates to ~1 m and runs `disambiguateMultiCluster`, which uses any
preserved **Sperrmüll** day map (several districts reuse a street name, and only
Straßensperrmüll's geographically-contiguous routes make "nearest same-day street"
meaningful — falling back to the largest cluster when no Sperrmüll date exists).
A street with `null` geometry still shows in the list, just not on the map. Long
streets can have different recurring days per section; we take one representative
house number's schedule.

Street-name normalization (`ß`↔`ss`, suffix `strasse`↔`straße`, uppercasing) is the
recurring footgun — the Karlsruhe source uses `strasse`, OSM uses `straße`, and a
naive global swap corrupts names like `Brahmsstrasse`. See `normalizeStreet` and
`streetAliases` in `scripts/lib/shared.ts`.

### Stage 2 — frontend (`src/routes/`, `src/lib/`)

Single prerendered page (`prerender = true` in `+page.ts`/`+layout.ts`). `+page.ts`
fetches only the small `calendar.json` at build time — SvelteKit inlines a `load`
result into the prerendered HTML, so the multi-MB `street-data.json` is fetched
**client-side after mount** (in `+page.svelte`) instead, to keep `index.html` small
and not block first paint. `+page.svelte` holds the **category toggles** (chips,
Sperrmüll on by default), the day selector (`DatePicker.svelte`, a German
month/weekday calendar fed the enabled categories' days so its highlight reacts to
the toggles), the collapsible street list (each street badged with its categories'
colors; shows "Lädt…" until the client file resolves), a geolocation button wired to
MapLibre's `GeolocateControl`, and a light/dark theme toggle (`ThemeToggle.svelte`).
`MapView.svelte` owns the MapLibre map, colors each feature by its `category`
property via a `match` expression, and refits bounds whenever the selected
`FeatureCollection` changes; dark mode is a CSS inversion of the light-only OSM
raster basemap (the saturated category colors survive the hue-rotate).

`src/lib/street-data.ts` builds the selected day's `FeatureCollection` purely from
the prebuilt file — no network at runtime. `buildStreetLookup` turns each street's
schedule arrays into `Set`s of day indices; `selectStreetsForDay(lookup, dayIndex,
enabled)` returns the streets collected on that day for any enabled category (drives
both the list and the map), and `buildFeatureCollection` emits one feature per
(street, category) so overlapping categories render in their own colors. It reuses
the scraper's `normalizeStreet`; a street with `null` geometry is omitted from the
map but still listed.

## Deployment

Two GitHub Actions workflows, deliberately split so deploys never touch the data
pipeline:

- `.github/workflows/pages.yml` — runs on every push to `master` (and manual
  `workflow_dispatch`): install → `build` (with `BASE_PATH=/Abfuhrtermine-KA`) → deploy
  to Pages. It does **not** scrape or build caches; it just renders the committed
  `static/data/*.json`.
- `.github/workflows/refresh.yml` — **on-demand only** (`workflow_dispatch`): install
  → `data:refresh` → commit the regenerated `static/data/*.json`. That commit's push
  to `master` then triggers `pages.yml`, so a refresh and its deploy are two separate
  workflows chained by the push.

`data:refresh` relies on the committed `data/` caches and never touches Overpass;
`data:cache` is run manually (locally) whenever OSM house numbers or geometry need
refreshing, and its output is committed. `BASE_PATH` is read by `svelte.config.js` to
set the SvelteKit base path for subpath hosting — local builds omit it.
