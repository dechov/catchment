# Design decisions

A log of the choices that shaped Catchment, with the reason for each. Newest decisions that override older ones say so. Dates are 2026.

## Foundations

| Date | Decision | Why |
| --- | --- | --- |
| 11-06 | **three.js with terrain prepared offline in Python**, not Cesium or deck.gl. (The plan suggested react-three-fiber; the app ended up as plain three.js + Vite + TypeScript.) | Rebuilding drowned valleys means the terrain mesh has to be ours to change. Cesium is better at globes and streaming but awkward for per-era terrain edits. |
| 11-06 | **MVP = the whole system at low fidelity, plus Ashokan in detail.** Paul picked this over "Ashokan only" and "tunnels first". | It sets up the full timeline and tests the hardest part, rebuilding a valley before its dam, early. |
| 11-07 | **Name: Catchment.** Other candidates were Thalweg, Gravity Fed, Fill Line, Freeboard, Headwaters, Drowned Valleys. | Paul liked it; water and terrain at once. It later became a design brief: catchments are the centrepiece. |
| 11-10 | **Subtitle: "How New York was quenched"** (Paul's). | Says the whole thirst-and-growth story in four words. |
| 11-06 | **Water is a flat plane at a level e(t)** per reservoir, hidden by terrain where the ground is higher. | The shoreline creeps up the valley with no extra work. |
| 11-08 | **GitHub Pages, public repo**, deployed from `main` and `valleys` by `.github/workflows/pages.yml`. | A stable public link that works on phones and redeploys on every push. |

## Rebuilding the drowned valleys

| Date | Decision | Why |
| --- | --- | --- |
| 11-06 | Three tiers for the ground under a reservoir: (1) bathymetry where public, (2) contours from pre-dam topo maps, (3) a synthetic floor from the traced old river. | Best data first, a labelled fallback otherwise. In practice no usable public bathymetry turned up, so tiers 2–3 are what's used. |
| 11-07 | **Ashokan: hand-trace Esopus Creek and Beaver Kill** from USGS Rosendale 1903 and Slide Mountain 1905, drop them to their old beds, fill between creeks and shore. | Max depth comes out 57 m vs the published 58 m. Floor between the creeks is interpolated, so small drowned hills are missing. |
| 11-07 | **The other valleys get a synthetic floor** (depth grows with distance from shore and toward the dam, scaled to published max depth or 85% of dam height). New Croton later got a traced river too. | Right volume and overall shape quickly; tracing each old river is the known upgrade. |
| 11-07 | Per valley, use **the latest USGS sheet printed before filling**, preferring 1:24,000, then 1:31,680, then 1:62,500. New Croton stops at 1900 because the 1902 Tarrytown sheet already prints the planned reservoir. | The map should show the valley as it was. |
| 11-08 | **Reservoir outlines from OpenStreetMap** instead of "flat water at the reservoir's level" in the DEM. | Rondout's north arm was cut off where two surveys were stitched at slightly different heights; Cannonsville got a straight cliff where OSM outlines were drawn piecewise (fixed by stitching rings, `osm_rings.py`). |
| 11-08 | **Watch for reprints**: Ashokan's "1903" Rosendale sheet in use was a later reprint with the planned reservoir drawn in; switched to the true 1903 printing. | Paul caught it. Other valleys' early sheets may have the same problem (unchecked). |
| 11-08 | **Ashokan's two basins** should fill as two pools (west first, east over the dividing weir). | Paul asked; likely true, but the filling dates were never confirmed, so it is still one schedule. See [roadmap.md](roadmap.md). |

## Maps through time

| Date | Decision | Why |
| --- | --- | --- |
| 11-08 | **Map stacks**: each area has dated editions; each shows from its print year until the next replaces it; the first post-dam edition comes in once the reservoir is full; later editions (into the 1990s) take over so a patch is never bare. | Paul: "when maps fade out, we just have blank terrain". Also fixed Kensico showing its reservoir early. |
| 11-08 | **Early Manhattan from David Rumsey via Stanford** (Colton 1836, Dripps 1851/52, Colton 1855, Viele 1865), CC BY-NC-SA, credited in the legend, clipped to the island. | NYPL Map Warper is retired; Rumsey's Georeferencer needs a login; Stanford's georeferenced copies need neither. No public georeferenced ~1800 (Collect Pond) map was found. |
| 11-16 | **Maps fade by zoom**: a valley map only shows (and loads) within about twice the valley's width. | "It's pretty jarring when you're zoomed way out and just see small isolated spots." |
| 11-16 | **Maps fade by year**: full from 30 years before print to 20 after, fading over 15 years earlier / 20 later. | Paul asked; also stops an old edition standing in for decades. |
| 11-16 | **Regional USGS 1:250,000 drape when zoomed out**, editions c.1948 and c.1960, tones evened out, fading toward the region edge. | Paul asked for larger-scale maps zoomed out. Nothing uniform at that scale exists before the 1940s. |

## Look and feel

| Date | Decision | Why |
| --- | --- | --- |
| 11-07 | **Tunnels drawn underground** (rock tunnels at a fixed 120 m with shafts at portals, dotted where seen through terrain); cut-and-cover runs on the surface; an **Underground** see-through toggle. | Paul: "the tunnels shouldn't go over the top of the terrain". |
| 11-07 | **Natural lakes, ponds and rivers always shown** (from OSM). | So reservoirs don't look like the only water around. |
| 11-07 | **Dams along their real OSM crest lines**, with a cross-section by NID type: masonry/concrete gravity wall or earth embankment with riprap and grass. They rise during construction. | Paul: the box dams "don't look like dams and they're not even oriented". |
| 11-07 | **Sea, Sound and tidal Hudson from the OSM coastline**, not "ground below 0.25 m". | The old rule mangled Manhattan and missed the Hudson north of Newburgh. |
| 11-08 | **Streaming level-of-detail terrain to a fogged horizon** (`web/src/tiles.ts`), with the rebuilt valley patches replacing tiles locally. | Paul's idea: high detail near the camera, coarse far away, no square edge to the world. |
| 11-08 | **No straight seams**: wandering map fades, tile normal maps and morphing, patch rims overlapping tiles, smooth catchment divides. | Paul: "circles or even arbitrary curves might be better than the straight lines". |
| 11-10 | **See-through water; more, smaller drops.** | Paul's asks. |
| 11-10 | **Labels and charts off the map**: flooded-town lists only in the tap panel; the city's use-vs-supply column replaced by a legend-toggled side chart. | Immersion rule (see [vision.md](vision.md)). |
| 11-15 | **No ghost reservoirs or filtration plants** for the aqueduct towns. | Paul, by voice. |
| 11-08 → 11-15 | **Touch**: first one finger rotates / two pan; then (11-15) Google Earth style: one finger pans, pinch zooms, two fingers up/down tilt, twist turns, with the twist direction reversed at Paul's request. Mouse: left-drag pans, right-drag turns. | Paul's asks, in that order. |

## Data and honesty

| Date | Decision | Why |
| --- | --- | --- |
| 11-07 | Timeline years flagged `approx` when inferred. | Some construction years were from memory or inference. |
| 11-08 | Demand, supply and drought figures in `web/src/demand.ts` are **rounded approximations**, said so in the UI. | NYC Open Data is blocked from the build environment; a sourced series is still a TODO. |
| 11-08 | Displaced-community figures only where a source gives one (Wikipedia per reservoir for now). | Sourced or nothing. |
| 11-15 | The Fishkill what-if uses the **1904 report's own figures** (1,694 acres, 364 ft Croton datum, 49 sq mi, 10,000 Mgal), not Wikipedia's 52.7 billion gallons, which isn't in the report text read so far. | Primary source wins; the dam site is reconstructed and labelled as such. |
| 11-08 | `pipeline/check_scene.py` runs **automatic artifact checks** (cliffs, water on hillsides, map holes, mask spill) before pushing. Paul asked not to go overboard on it. | "I probably won't be able to manually catch them all." |

## Process

- **Stacked PRs** (#1 data spike → #2 Ashokan → #3 scene → #4 valleys), merged in order on 11-08; later work sits on `valleys` (PR #5).
- **Cloud vs Mac**: the cloud build environment can't reach OpenStreetMap Overpass, NYPL, Rumsey/Stanford, NYC Open Data or USGS imagery. Those fetches ran in a Remote Control session on Paul's Mac, pushing raw data only. Lesson learned on 11-07: give such sessions a narrow "fetch and stop" brief, or two sessions build the same feature in parallel (the Mac's branch `claude/project-thread-fx8j0l` duplicated routes and map patches; only its routes/lakes were merged).
- **Big files stay out of git.** Terrain outputs, old-map scans and Rumsey PNGs live in the project's shared files (`nyc-water/sim/…`), not the repo. The raw Rumsey branch (`claude/project-thread-8dlfzd`, ~70 MB) was never merged and can be deleted.
