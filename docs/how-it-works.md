# How it works

The low-level picture: how data flows from public sources to the browser, what each file does, and the gotchas learned along the way. The top-level [README](../README.md) has the commands to run and regenerate everything; this page explains why it is shaped this way.

## Big picture

```
public sources ──► pipeline/*.py (offline, Python) ──► web/public/data/ ──► web/src/*.ts (three.js, browser)
   AWS terrain tiles        heightmaps, masks,            PNG / JPG / JSON       scene, clock, layers,
   USGS historical topos    map editions, catchments,                            episodes, UI
   OSM, NID, Wikipedia      routes, timeline
```

- Everything heavy happens offline. The browser only loads pre-baked images and JSON, so the site is static (GitHub Pages, no server).
- Exception: the streaming terrain (`web/src/tiles.ts`) fetches AWS Terrarium tiles live, and the aerial photo layer fetches USGS National Map imagery live.
- Large intermediates (terrain rasters ~90 MB, old-map scans ~1 GB+) are **not in git**. They live in the project's shared files under `nyc-water/sim/` (`terrain/`, `oldmaps/<area>/`, `oldmaps/regional/`, `oldmaps/rumsey/`). Small curated inputs (traced rivers, OSM extracts, timeline) are in `data/`.

## Conventions

- **Projection**: web mercator throughout, so heightmaps, maps and streamed tiles line up pixel for pixel. `web/src/geo.ts` has the frame and `lonlat ↔ scene` conversions.
- **Heights**: Terrarium encoding (`R*256 + G + B/256 − 32768` metres) for anything the browser reads; 16-bit PNG + `_meta.json` (min/max metres) for pipeline intermediates. Web exports are quantised to 0.25 m.
- **Vertical exaggeration**: heights in the scene are exaggerated 3×; anything sized in metres (dam cross-sections, the city's water column) uses the same factor.
- **Croton datum**: the 1904 Fishkill report gives elevations "above Croton datum"; `whatif_fishkill.py` treats 364 ft Croton datum as the high-water line.
- **Detail patches**: each rebuilt area (`ashokan`, `new-croton`, `kensico`, `schoharie`, `rondout`, `neversink`, `pepacton`, `cannonsville`, `city`) has, in `web/public/data/`: `<id>_pre.png` (pre-reservoir ground), `_mask.png` (reservoir footprint), `_dam.png` (dam heights), map editions, and an entry in `scene.json`.

## Pipeline, in order

| Step | Script | What it does | Notes |
| --- | --- | --- | --- |
| Dams | `nid_dams.py` | 24 DEP dams from the National Inventory of Dams CSV → `data/dams.geojson` | Height, length, type, year. Type picks the 3D cross-section. |
| Timeline | `build_timeline.py` | Features (reservoirs, aqueducts, tunnels) and dated events → `data/timeline.json` | Cited per feature; inferred years flagged `approx`. |
| Terrain | `terrain.py` | AWS Terrain Tiles for a bbox → 16-bit heightmap + meta + hillshade | Region at z12 (~28 m), valleys at z14 (~7 m). |
| Ashokan floor | `ashokan_predam.py` | Masks the reservoir's flat surface, removes the dam, drops the traced creeks (`data/ashokan_thalwegs.geojson`) to their old beds, fills between | Checked by `compare_contours.py` (20 ft contours over the 1903/1905 sheets). |
| Old maps | `old_maps.py` | Asks The National Map for historical USGS sheets per valley; keeps the latest pre-filling edition per quad | Sheet lists in `oldmaps/<area>/sheets.json`. |
| Valleys | `valley.py <id>` | z14 terrain, sheets warped onto it (clipped to neatlines), reservoir from OSM outline, synthetic or traced floor | New Croton uses `data/thalwegs/new-croton.geojson`; finds 1842 Croton Lake below 49 m upstream of Old Croton Dam. |
| Editions | `map_editions.py` | Dated composites per patch: for each year window, the latest sheet of each quad printed in it | White sheet collars trimmed. |
| Manhattan | `rumsey_editions.py` | Rumsey/Stanford GeoTIFFs → city editions 1836–1865, clipped to the island | CC BY-NC-SA; credit in legend. |
| Regional | `regional_maps.py` | Twelve 1:250,000 sheets (c.1948, c.1960) → zoomed-out drape, tones evened | Albany, Binghamton, Hartford, New York, Newark, Scranton. |
| Web export | `export_web.py` | Terrarium heightmaps, reservoir mask, per-patch PNGs, `scene.json` | Run before the OSM step, which reads `scene.json`. |
| OSM water | `osm_water.py` (+ `osm_rings.py`) | `water_mask.png`, natural lakes/rivers, other towns' reservoirs, `rivers.json`, `routes.json` (cut-and-cover vs rock tunnel), sea from coastline, tidal Hudson | `osm_rings.py` stitches multipolygon members into closed rings (fixes chords across lakes). |
| Catchments | `catchments.py` | Pit-fill, D8 flow direction and drainage area on the region grid (~89 m); labels each cell with the first NYC reservoir its water reaches → `flow.png`, `catchments.json` | Areas within ~5% of DEP's (Ashokan 674 km² vs 257 mi²). |
| What if | `whatif_fishkill.py` | Routes flow over today's terrain, places the Stormville dam where Fishkill Creek at 364 ft backs up ~1,694 acres; measures roads covered from the USGS transportation GeoPackage | Result: 1,686 acres, 46 sq mi, two low dikes, ~17 bn gal vs the report's 10 (probably usable storage). |
| Checks | `check_scene.py` | Cliffs, water on hillsides, map holes, mask spill, each with a `?view=@lon,lat,km` link; exits 1 on problems | Run before pushing. |
| Previews | `preview_map.py`, `render_before_after.py`, `compare_contours.py` | Flat alignment map, before/after renders, contour overlays | Images in `docs/`. |

## The browser app (`web/src/`)

| File | Role |
| --- | --- |
| `main.ts` | Scene setup, camera and touch controls, the clock and time bar, views, URL state, legend toggles, tap panel, map fading by zoom and year (`mapYearFade`). The hub; most features are wired here. |
| `terrain.ts`, `tiles.ts` | Region and patch meshes; streaming LOD quadtree of Terrarium tiles out to the horizon, cutting holes where patches sit; aerial photo tiles. |
| `timeline.ts` | Loads `timeline.json`; fill and build curves per feature. |
| `dams.ts` | Dams along OSM crest lines, wall or embankment by NID type, rising during construction. |
| `catchments.ts` | Catchment tint by system, divides, streams, tap-to-trace upstream area. |
| `flowfx.ts` | Drops running down streams by flow direction, peak labels, water-table sketch in the underground view. |
| `demand.ts` | City use vs dependable supply and population by year, drought storage lows (`storage()`), the side chart. **Rounded approximations.** |
| `displaced.ts` | Communities each reservoir took, with sourced counts where available. |
| `episodes.ts` | Ten story episodes (fly-to, years, caption, optional chart). |
| `rainloop.ts` | The average-year rain loop: monthly rain/snow, evapotranspiration shimmer, runoff speed, storage. Approximate monthly shapes. |
| `whatif.ts` | The Stormville "What if?" view, outside the timeline. |

### URL parameters

`t=<year>`, `view=<id>` or `view=@lon,lat,km`, `story=<n>` (1-based), `ug=1` (underground), `q=low|high` (mesh detail), `tiles=0` (no streaming terrain), `tilesrc=<base>` (local tile mirror).

### Visual states over time

Aqueducts and tunnels are hidden before construction. Under construction: amber dashes. In service: the system's colour, with dashes moving along as flow. Retired: grey (`lineState` and the update loop in `main.ts`). A dam rises over its construction years; the reservoir's water plane climbs from the old floor to today's level over its filling years; in droughts all full reservoirs draw down together and the bed shows as mud.

## Gotchas and lessons

- **Modern DEMs show reservoirs as flat lids and include the dam.** Every rebuilt valley removes both.
- **"Flat water at the reservoir's level" is fragile**: stitched surveys put parts of one reservoir at different heights (Rondout). Prefer OSM outlines.
- **OSM multipolygons come in pieces**: draw rings, not members (`osm_rings.py`).
- **Map reprints keep their original date** but may show later features (Ashokan's Rosendale 1903 reprint showed the planned reservoir). Check each pre-dam sheet visually.
- **Map collars** (white margins, title blocks) show as stripes unless trimmed; Rumsey maps also need clipping to Manhattan so their borders don't spill onto New Jersey.
- **The 1900 USGS city sheets can't be read automatically for water vs land**, so made land around Manhattan is still open (see [roadmap.md](roadmap.md)).
- **Beaver Kill flow direction in Ashokan's east basin is uncertain** (both ends lower than Ashton in the middle).
- **Boyds Corner (1872) and Middle Branch (1878)** predate every USGS survey, so the earliest maps already show them as lakes.

## Working environment

- **Blocked from the cloud build container**: OpenStreetMap Overpass (resets even when allowlisted), NYPL, David Rumsey / Stanford downloads, archive.org, NYC Open Data, USGS imagery, github.io. Allowlisted and working: AWS terrain tiles, NID, The National Map / `prd-tnm` S3 (historical topos), Wikipedia.
- **Fetching blocked data**: run a narrow "fetch, commit raw data, push, stop" task on a local machine. Don't let that session build features in parallel.
- **Headless screenshots**: add `?q=low` and launch Chromium with SwiftShader flags; take a screenshot at several years per valley before pushing visual changes.
- **Deploys**: pushes to `main` or `valleys` deploy to <https://dechov.github.io/catchment/>.
