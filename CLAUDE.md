# Working on Catchment

Read [docs/vision.md](docs/vision.md) before changing how anything looks or behaves, and [docs/how-it-works.md](docs/how-it-works.md) before touching the pipeline. [docs/roadmap.md](docs/roadmap.md) has the open work.

## Rules of thumb

- **Immersion first.** Nothing persistent over the map. Details go in the bottom tap panel, charts in side panels toggled from the legend, new layers start off. No ghost or hypothetical structures except a documented what-if plan shown over today's landscape.
- **Sourced or marked.** Cite figures, or label them as estimates in the UI and code. The demand, supply and drought numbers in `web/src/demand.ts` and the monthly shapes in `web/src/rainloop.ts` are rounded approximations: say so whenever they come up.
- **Right map for the year.** Check that a pre-dam sheet doesn't already show the reservoir (reprints keep their old date).
- **No seams.** No straight edges, cliffs or holes. Run `python pipeline/check_scene.py <terrain_dir>` before pushing data changes, and screenshot the affected views at a few years (`?q=low`, SwiftShader flags for headless Chromium).
- **Big files stay out of git.** Terrain rasters and map scans live in the project's shared files under `nyc-water/sim/`; commit only what the web app loads and small curated inputs in `data/`.
- **Blocked hosts.** The cloud build container can't reach OSM Overpass, NYPL, Stanford/Rumsey, archive.org, NYC Open Data or USGS imagery. Fetch those on a local machine as a narrow "fetch raw data, push, stop" task.
- **Deploys.** Pushes to `main` and `valleys` deploy to GitHub Pages.
- **Keep the docs current.** Update `docs/roadmap.md` when something ships and `docs/design-decisions.md` when a choice is made.
