# Vision: what Catchment is for

*Catchment: how New York was quenched.* A 3D, scrubbable history of New York City's water supply, rendered for the web, that you can explore freely or watch as a story.

This page records the intent behind the project in Paul's own framing, collected from the planning conversations (November 2026). Quotes are his words, lightly trimmed. Read it before adding a feature: most design calls in [design-decisions.md](design-decisions.md) follow from the principles here.

## The original ask (2026-11-06)

> Would be really, really awesome to work toward a simulation of the whole history of the NYC water system, with reservoirs, dams, tunnels, etc. Being able to scrub through time (or just watch a programmed linear history using the same view) and see how things were before, and see dams going up (maybe in some simplified way), valleys filling, tunnels being built and having water run through. Should be in 3D (but rendered to the web), ideally using actual geometry (and terraforming when necessary…?).

So, from day one:

- **The whole history**, not one reservoir: Croton (1830s) through Catskill and Delaware to today's Delaware Aqueduct bypass.
- **One scene, one clock, two ways to drive it**: scrub freely, or press play and watch a narrated linear history in the same view.
- **Before and after**: see the valleys as they were, then the dams rise and the water climbs.
- **Real geometry**: real terrain, real routes, real maps, with the ground rebuilt where the reservoirs drowned it.

## Paul's first reaction to the plan

Written right after the plan doc and found later in a draft; it still sets the direction.

> Oh wow, yeah it would be awesome to be able to go 20k years ago and see things before even NY harbor was filled, and maybe also see how Moodna Creek and others looked when the glaciers were running off / receding.
>
> Drowned villages (with photos you could pull up, when possible, yes). The idea of a moved cemetery is quite interesting to me.
>
> I like the idea of cutting the ground away to see tunnels below.
>
> Would be great to have rainfall be part of it too, if possible. Showing more of a closed system? I understand about not showing real hydraulics at first though.
>
> There could be a lot of complexity here, so let's try to balance the opportunities against the complexity. Definitely want to pack a bunch with simplicity if possible, and not deliver a confusing experience, but also would like to explore the richness of the different things we could be showing. Showing/hiding different layers might be part of this.

## Principles

### 1. Immersion first; information must not get in the way

The clearest standing rule, said by voice on 2026-11-15:

> In general, I just want it to feel and to refine this experience of it feeling immersive and informational and not letting the information get in the way of the immersion.

In practice (from his feedback on 2026-11-08 and 2026-11-10):

- Nothing persistent sits over the thing you are looking at. "I don't like the list of flooded towns covering the reservoirs. It's info I want to have available but not so in your face, or obscuring things."
- Tap results go in a fixed panel at the bottom, not over the tapped spot ("then you can't see the spot you pressed").
- Charts are side panels you switch on, not objects on the map. The city's use-vs-supply column was moved off Fifth Avenue for this reason.
- Water is see-through, so the old map shows faintly under it ("it's kind of jarring to see the solid color over the dense map texture").
- New layers start off and are toggled from the legend.

### 2. Physical and visceral over abstract

> Any ideas for how we can make a visual comparison between the supply and demand, in a way that feels physical / visceral, would be welcome. Slightly abstract representations are worth considering, but I'm wary of it being too abstract.

> If it's possible to illustrate the drought(s) in a physical way, that would be really great.

Prefer water levels falling to bare mud over a gauge; drops running down real streams over arrows; the old map on the old ground over a caption.

### 3. Old maps are the signature

> I love the old map overlays, let's do more of that indeed.

> Would be cool to have more overlaid maps I think, in general. When maps fade out, we just have blank terrain, which is a large contrast with the maps.

Dated USGS sheets, georeferenced and draped on the rebuilt ground, are the most distinctive thing in the scene. Every area should have a map appropriate to the year and zoom, and the right edition for the year matters (a map that already shows a reservoir before it was built is a bug).

### 4. Catchments are the namesake

> With catchment being the name we should really double down on showing those clearly, both on the macro level like the full system or per watershed, down to much smaller scales and catchments for arbitrary water sinks.

And the landscape as a body of water:

> For the flow of the water throughout the whole watershed(s) to be represented somehow, as both groundwater (imagining the whole landscape as a bit of a body of water in a sense?) and streams and such.

The core story: rain on the Catskills becomes a glass of water in Manhattan.

### 5. Show who drinks it, and who paid for it

- **The city as consumer.** "It would actually be useful/important to have NYC (and its expanding population and geography) be represented well, as *consumers* of the water. Without that it's difficult to understand what the supply is even for."
- **Towns along the aqueducts.** "Quite a significant amount of the water served by the aqueducts is sold to areas outside the city, right? And those have their own growing populations."
- **The displaced.** "If there's any way to better show where there were actually populations being displaced (despite being mostly a physical terrain map / simulation), that would be awesome."

### 6. Real history first, then "what if"

> Another thing I would love to explore with this, is alternate history simulations, so branching off of the real timeline with stuff like "What if their wish to dam the creek in Fishkill came true"… were there real plans for that that we could tell the story of, and build a simulation of?

But with a limit (2026-11-15): "I don't really like the idea of showing a ghost reservoir or filtration plant or hypothetical thing like that, but I do want to go ahead with the Fishkill Stormville plan and show what that would be and what it would flood. In the modern day." What-ifs must be grounded in a real, documented plan, and shown against today's landscape.

### 7. Shareable, on a phone

> Can we make it display well and easily interacted with on the phone, and deploy somewhere so I can share it with folks from my phone?

It is a narrative, shareable piece, not just a tech demo. Touch should feel like Google Earth (one finger pans, pinch zooms, two fingers up/down tilt, twist turns).

### 8. Seamless and smooth

> One thing that bothers me is all the square and rectangular boundaries, for the terrain tiles, as well as map image edges. Circles or even arbitrary curves might be better than the straight lines.

> Some adaptive approach to rendering high resolution when you're looking at something closely and lower resolution when things are farther away… so it doesn't truncate the whole land area as a square.

> I don't think the local historical map textures should show up until you're zoomed in enough to benefit from them. It's pretty jarring when you're zoomed way out and just see small isolated spots.

No visible squares, seams or cliffs. The land runs to the horizon. Detail and maps fade in with zoom and with time.

### 9. Honest about what is sourced

Not stated as a quote, but held throughout: every figure is either sourced (and cited) or marked as an estimate. Reconstructed ground is labelled as reconstructed. Modelled layers say "modelled, not mapped". The rounded demand, supply and drought numbers are flagged as approximate wherever they appear.

## Scope guardrails

From the plan (2026-11-06) and still in force unless changed:

- Flow is a picture, not a hydraulic simulation.
- No building-level detail or photoreal water.
- Tunnel alignments stay approximate; DEP does not publish exact ones.
- Simple procedural dams rather than hand-made models (hand-made models for the famous dams are a "later, maybe").
- Balance richness against confusion: layers are how to have both.

## Related

- [design-decisions.md](design-decisions.md): what was decided and why.
- [roadmap.md](roadmap.md): what is built, what is next, open ideas.
- The original plan doc: [NYC Water History in 3D](https://claude.ai/artifact/7ar4CxqWiGdjeNMVFFmz3P) (private Claude doc; the parts that still matter are summarised here).
