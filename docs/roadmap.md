# Roadmap, open work and ideas

Status as of 2026-12-12. PRs #1–#4 are merged to `main`; everything after 2026-11-08 is on `valleys` (PR #5, open). Both branches deploy to <https://dechov.github.io/catchment/>.

Order of work so far has followed Paul's feedback rounds.

## Built so far

| When | What |
| --- | --- |
| 11-07 | Data spike: terrain, 24 NID dams, timeline (33 features, 84 events), schematic aqueducts (PR #1). Ashokan before the dam (PR #2). First three.js scene with time scrubber, filling reservoirs, aqueduct states, views and `?t=&view=` links (PR #3). |
| 11-07 | Tunnels underground + Underground toggle; real OSM aqueduct routes, natural lakes and rivers; seven more valleys with old USGS maps; old Croton River and 1842 Croton Lake; Muscoot, East Branch, Bog Brook, Diverting; dams on real crest lines; sea/Sound/Hudson from coastline; OSM reservoir shores; Manhattan reservoir footprints; ~7 m city patch with USGS 1891–1995 editions (PR #4). |
| 11-08 | Rondout north arm, Cannonsville cliff and Croton Distributing fixes; 1885 Kensico and Rye Pond; map stacks (28 dated editions); artifact checker; phone layout; GitHub Pages; PRs #1–#4 merged. |
| 11-08 | (PR #5) Streaming LOD terrain to the horizon; city's daily-water column; droughts; catchments + tap-to-trace; stream drops, peak labels, water table; ten story episodes; aerial photo toggle; displaced communities per reservoir; soft edges everywhere; tap panel at the bottom; Manhattan maps 1836–1865 (Rumsey); true 1903 Ashokan sheet. |
| 11-10 | See-through water; more, smaller drops; town lists and use-vs-supply chart moved off the map; subtitle; sheet collars trimmed. |
| 11-15 | "What if?" Stormville Reservoir on Fishkill Creek; rain loop (average year); Google Earth touch controls. |
| 11-16 | Maps fade by zoom and by year; regional 1:250,000 maps c.1948 and c.1960 when zoomed out. |

## Next up

The open items from the agreed build list. The order is a suggestion; Paul sets it.

1. **Rain loop with real years.** NOAA monthly rain (nClimGrid back to 1895, or PRISM) and DEP storage by month, so 1960s or 2001–02 show reservoirs below normal. Plan: [layer plan doc](https://claude.ai/artifact/Yb3YHmheogTskxbRst6gkw). Then "by era": before 1842 no withdrawals; each new reservoir captures a bigger share of the same rain.
2. **Sourced water-use, supply and drought series** to replace the rounded numbers in `demand.ts` (NYC Open Data consumption history, DEP histories; label early decades as estimates).
3. **Displaced villages with sourced figures**: names as places that dim as land is cleared, people moved, graves relocated (e.g. Ashokan: 2,720 graves from 40 cemeteries, per a 2025 Highlands Current article; check against a primary source).
4. **Buildings from the old maps**: detect the black squares on 1:62,500 sheets inside each reservoir footprint, show a count ("about 400 buildings removed") and let them disappear during clearing.
5. **Photos in stories**: old and new side by side in episode cards; drowned-village photos you can pull up.
6. **Aqueduct towns layer** (no ghost structures): muted dots where ~70 outside communities tap the system, details in the tap panel, their draw stacked on the city's in the chart. Plan: [aqueduct towns doc](https://claude.ai/artifact/6NAMYsFSP1nJSvw4ScezwH). Summary in [research-notes.md](research-notes.md).

## Known gaps and fixes

- **Ashokan's two basins** should fill separately (west first). Needs DEP filling dates.
- **Synthetic valley floors**: trace the old rivers for Schoharie, Rondout, Neversink, Pepacton, Cannonsville and Kensico from their sheets, as done for Ashokan and New Croton.
- **Check other valleys' early sheets for reprints** that show the planned reservoir (the Ashokan problem).
- **Schematic routes**: City Water Tunnels 1–3, the Delaware bypass and High Bridge. Tunnel depths are a fixed 120 m, not surveyed.
- **Missing spillway elevations** for the smaller Croton reservoirs.
- **Timeline years flagged `approx`** need primary sources.
- **Aerial photos untested** (USGS imagery is blocked from the build container); check on a real device.
- **No map before ~1915 when zoomed out**: nothing at 1:250,000 covers the region before the 1940s; a ~1890s regional source is wanted (the 1:125,000 sheets of c.1900 only cover the NJ and CT corners).
- **No Collect Pond-era (~1800) Manhattan map**: no public georeferenced copy found yet.
- **Touch gestures** were checked with simulated touches; confirm on a phone.
- **Artifact checker**: Paul asked to keep it light; it can grow later.

## Ideas not yet scheduled

Raised by Paul or proposed and liked, not yet built. Each should respect the immersion rule in [vision.md](vision.md).

### Deep time
- **20,000 years ago**: the harbor dry, sea ~120 m lower, the ice edge at Long Island and the Narrows; glacial Lakes Hudson and Albany; the Narrows dam failing about 13,350 years ago and draining the lakes through it.
- **Moodna Creek as a meltwater spillway** draining glacial Lake Wallkill into the Hudson (~15.5 ka per Moss 2016; the delta near Cornwall/New Windsor is inferred).
- **The buried Hudson gorge** in the underground view: bedrock below −700 ft at Storm King, −400 ft at Newburgh–Beacon, −740 ft at the Tappan Zee, filled with till, sand, varved clay and mud. Explains why the Catskill Aqueduct siphon goes ~1,100 ft down into rock.
- Open question from the plan: open the experience with a glacial prologue, or start at 1800? The time bar could squeeze deep time into a sliver.

### Manhattan
- **Made land appearing over time** (about a fifth of today's Manhattan is fill; One WTC stands on made land west of the old Greenwich Street shoreline). Needs an old-shoreline source: hand-trace the 1900 sheets, NOAA historical survey shorelines (1840s on, blocked from the cloud), or the Viele 1865 map's original shoreline.
- **Collect Pond and the Manhattan Company wells (1799)** as the opening episode, once a map exists.
- **The built-up city spreading decade by decade**, traced from dated maps and coloured by census population.
- **Aqueduct lines thickening with the flow they carry.**

### Water and landscape
- **Before the dams (beaver layer)**: chains of beaver ponds and meadows on low-slope reaches, placed by rule (BRAT-style), fading through the fur trade (1610s–1840s), mill dams taking over, beavers returning in the 1900s. Labelled "modelled, not mapped". The beaver → mill dam → reservoir handoff could carry one story episode. Plan in the [layer plan doc](https://claude.ai/artifact/Yb3YHmheogTskxbRst6gkw).
- **Rain loop ledger panel**: five bars (rain, back to air, runoff, stored, taken) in billions of gallons, with "days of city use" as the friendly unit.
- **Follow a drop** from Cannonsville to a Manhattan tap, with elevation and days in transit.
- **Hydropower** as a small extra on the rain loop (aqueduct outlets turning head into a few megawatts).
- **Flood voids**: DEP's deliberate empty space in Cannonsville, Pepacton and Neversink, and the Ashokan release channel; the full-vs-empty tension of multipurpose reservoirs.

### Events and what-ifs
- **The 1841 Old Croton Dam washout**, the system's only real dam failure, as a historical event.
- **"What if Gilboa had failed during Irene (2011)"**: a counterfactual flood down the Schoharie valley.
- **Delaware Aqueduct leak and bypass**: the Roseton and Wawarsing leaks (up to ~35 MGD), the bypass bored in 2019, hookup not before 2027.
- **The 1931 and 1954 Supreme Court decrees** on the Delaware (800 MGD cap, Montague flow target) as an episode or a political layer.
- **City of Newburgh's 2016 switch to the Catskill Aqueduct** after PFOS was found in Washington Lake: a strong local episode for the towns layer.
- **Ashokan's Kingston clause** (§24-361: the city rebuilt part of Kingston's sewers before diverting the Esopus) as a caption.

### Presentation
- **Political layer**: county lines, the Delaware diversion limit, Dutchess left out of the 1905 act.
- **Hand-made models** for the famous dams (New Croton, Kensico, Olive Bridge), if procedural ones stop being enough.
- **Voice narration** for the episodes (captions only so far).
- **Moved cemeteries** as their own markers.

## Open questions for Paul

- Glacial prologue first, or start at 1800?
- Captions only, or plan for voice?
- Aqueduct towns: show estimated start years and pre-2006 volumes (marked), or leave blank? Include temporary and planned buyers (Cold Spring, Wappinger, Kiryas Joel)?
- Beaver layer: is a clearly labelled modelled layer okay? Start after the ice, or at 1600?
- Should the rain loop run on its own clock (as now) or only with the timeline?
- Should the Fishkill what-if use the same water ledger, to show where its water would have come from?
