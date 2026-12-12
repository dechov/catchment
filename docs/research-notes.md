# Research notes

Facts gathered for Catchment's features, with where they came from. Each item says whether it is **sourced** (a citation was read), **from memory** (background knowledge, not checked), or **estimate** (our arithmetic). Check anything marked otherwise before putting it in the UI as fact.

## The Stormville Reservoir (Fishkill what-if)

- **Sourced.** The state's Commission on Additional Water Supply (Burr, Hering and Freeman), report of 1904, p. 16 ([archive.org](https://archive.org/details/reportcommissio01burrgoog)): a reservoir "at Stormville, on Fishkill Creek, covering 1,694 acres", high water 364 ft above Croton datum, 49 sq mi draining to it, 10,000 million gallons. Also proposed: Billings Reservoir on Sprout Creek (969 acres, 372.5 ft).
- **Not confirmed.** Wikipedia's "52.7 billion gallons" and "$17.4M" figures, and the line that it could be built "more quickly than those of any other supply of equal amount", were not found in the report text read so far.
- **Unknown.** Why it was dropped. A plausible guess is opposition from Dutchess (see below), unconfirmed.
- **Reconstruction** (`pipeline/whatif_fishkill.py`): dam just north of Stormville, east of the Taconic Parkway; 1,686 acres, 46 sq mi, two low dikes; ~17 billion gallons gross (estimate; the report's 10 is probably usable storage). Covers ~15 km of road today, 2 km of it Route 216, and 0.8 km of the old Beacon rail line (USGS National Transportation Dataset).

## Dutchess County left out

- **Sourced.** NYC Administrative Code §24-360 (from the 1905 Water Supply Act) lets municipalities in Ulster, Greene, Delaware, Schoharie, Sullivan, Orange, Westchester and Putnam, plus the Village of Deposit, take city water. Dutchess isn't listed and no reversal was found.
- **Secondary only.** Why: Dutchess landowners pushed an anti-eminent-domain law around 1900 (Brownstoner 2019; Upstater 2016). The 1903–05 session laws or NYT coverage would settle it.
- No evidence any Dutchess town taps the Delaware Aqueduct today. The Town of Wappinger had a 2012 plan to connect. The 1991 Dutchess County Water and Wastewater Authority act allows contracting to buy city water.

## Towns along the aqueducts

Full plan: [Catchment: aqueduct towns layer](https://claude.ai/artifact/6NAMYsFSP1nJSvw4ScezwH).

- **Sourced.** DEP 2025 water quality report, p. 3: 39.0 billion gallons a year to "70 communities and institutions outside New York City", "more than a million people" in Westchester, Putnam, Orange and Ulster. That's ≈107 MGD, ≈11% of 363.4 billion gallons delivered (estimate from those figures).
- **Sourced.** The ten largest buyers take ~83%; nine are in Westchester, the tenth is the Town of New Windsor (DEP 2014). Westchester says the city supplies 85% of its residents.
- **Sourced.** Raw water rate FY2026: $2,228.45 per million gallons within the per-person allowance (~125.64 gal/person/day per Tarrytown's report), $6,599.82 above it. Only upstate costs count toward the rate.
- **Sourced.** City of Newburgh switched to the Catskill Aqueduct in 2016 after PFOS in Washington Lake; New Windsor went all-Catskill in 2019; Town of Newburgh and Marlborough draw from the Rondout–West Branch Tunnel.
- **Gap.** Start years for most buyers aren't published.
- **Paul's direction.** No ghost reservoir or filtration plant; dots, tap panel and chart only.

## The water budget

From the water budget thread (2026-11-14). The key idea: water management doesn't add water; it moves it in space, time and quality.

| System | Watershed | Rain in (MGD) | Runoff | NYC takes | Storage |
| --- | --- | --- | --- | --- | --- |
| Catskill | 571 sq mi | ~1,300 | ~700 | ~400 (40%) | 140 bn gal |
| Delaware | ~1,010 sq mi | ~2,250 | ~1,150 | ~500 (50%) | 320 bn gal |
| Croton | 375 sq mi | ~830 | ~390 | ~100 (10%) | 95 bn gal |
| **Total** | **~2,000 sq mi** | **~4,400** | **~2,250** | **~1,000** | **~580 bn gal** |

- **Sourced**: areas, storage, shares (National Academies 2020 review; EPA). City take ~1.00 billion gallons a day (DEP reservoir page, Nov 2026).
- **Estimate**: rain and runoff, from ~47 in of precipitation and 22–26 in of runoff. About half of rain goes back to the air.
- Storage ≈ 1.6 years of use but only ≈ 0.7 years of runoff (estimate). NYC exports ~45% of its watersheds' runoff.
- **Sourced**: the 1954 Supreme Court decree caps NYC at 800 MGD from the Delaware basin and requires flow above 1,750 cfs at Montague.
- **Sourced**: 1952–2005 trend in the Catskills: rain up 136 mm per 50 years, no significant runoff trend, snowmelt peak moved from early April to late March (Burns et al. 2007, USGS).
- **Estimate**: reservoir evaporation ~50 MGD (~30,000 acres × ~2 ft/yr).

## Catchments computed vs published

`pipeline/catchments.py` areas vs DEP: Ashokan 674 km² (257 mi² = 666 km²), Cannonsville 1,206 km² (454 mi² = 1,176 km²), Croton system 1,013 km² (375 mi² = 971 km²). Within ~5%.

## Displaced communities

- **Sourced (Wikipedia, per reservoir)**: Ashokan about 2,000 residents across 12 communities; Pepacton 974 people. Hamlets such as Olive City, Brown's Station, Brodhead's Bridge, Ashton, Shokan and West Hurley (Ashokan); Arena, Pepacton, Shavertown and Union Grove (Pepacton).
- **Newspaper, to verify**: 2,720 graves from 40 cemeteries relocated for Ashokan (Highlands Current, Jan 2025).

## Glacial geology (deep time)

From the Hudson glacial geology thread (2026-11-01).

- **Sourced**: ~20 ka the ice edge stood at Long Island and the Narrows; sea level ~120 m lower. As the ice retreated, the Narrows moraine dammed glacial Lake Hudson, then Lake Albany. About 13,350 years ago the dam failed and ~3,200 km³ drained in ~80 days, carving the Hudson Shelf Valley (Donnelly et al. 2005; Thieler et al. 2007).
- **Sourced**: Moodna Creek drained glacial Lake Wallkill into the Hudson once the ice passed (~15.5 ka; Moss 2016). The date doesn't line up with 13.35 ka above; unresolved. A delta near Cornwall/New Windsor is inferred.
- **Sourced**: bedrock below −700 ft at Storm King, −400 ft at Newburgh–Beacon, −740 ft at the Tappan Zee; the 1907 Storm King borings found "nothing… but mud, sand, and bowlders" to nearly 700 ft (Scientific American 1907). Fill, bottom up: till, meltwater sand and gravel, varved clay, estuary mud.
- **From memory**: the Catskill Aqueduct siphon is ~1,100 ft down in rock.

## Dams, floods and failures

- **Sourced**: Old Croton Dam washed out in January 1841 while unfinished, the system's only dam failure.
- **Sourced**: Gilboa (Schoharie) found below modern stability standards in 2005; 80 post-tensioned anchors from 2006; Irene (Aug 2011) overtopped the spillway and forced evacuations of Middleburgh and Schoharie; the dam held; ~$350M rebuild.
- **Sourced**: New Croton Dam's record discharge, 33,000 cfs, on Oct 16, 1955.
- **Sourced/from memory**: DEP keeps flood voids in the Delaware reservoirs under the basin flow agreements and draws Ashokan down via its release channel before storms.

## Delaware Aqueduct leak

- **Sourced**: leaks in the Rondout–West Branch Tunnel, mainly at Roseton under the Hudson and smaller at Wawarsing, noted 1988 (Wikipedia) or 1992 (DEP), up to ~35 MGD. Bypass tunnel bored by 2019; the Oct 2024 hookup was stopped in Nov 2024 for drought; DEP (May 2025) says not before 2027.

## Beavers

From the beaver thread (2026-11-14); feeds the "before the dams" layer idea.

- **From memory / sourced in the layer plan**: pre-contact North America held tens of millions of beavers or more (60–400 million is Seton's old range). Dam density 2–4 per km of stream in Minnesota, 9–16 in Quebec (Naiman et al. 1988). New York lost ~60% of its wetlands from the 1780s to the 1980s (Dahl 1990).
- The fur trade ran from the Dutch at Fort Orange (1610s) to the 1830s–40s, when silk hats ended it. Astor's fur money went into Manhattan land.
- Beavers move water in time and space without adding any, like the reservoirs, but as many small, leaky steps that bank water underground.
- Read: Ben Goldfarb, *Eager* (2018).

## Map sources that didn't work

- **NYPL Map Warper**: retired; links redirect to an archive page.
- **mapwarper.net**: has a Viele 1865 copy behind a human check.
- **David Rumsey Georeferencer**: needs a login. Stanford's georeferenced Rumsey GeoTIFFs worked.
- **Regional maps before the 1940s**: no single-scale series covers the whole region.
