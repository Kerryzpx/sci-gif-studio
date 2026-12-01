# SciGIF Studio

A single-file web app that creates **looping scientific schematic GIFs** — entirely in your
browser, no install, no upload, no dependencies.

## How to run

Just double-click `index.html` (it works from the file system), or serve it locally:

```
python -m http.server 8321 --directory .   # run from the repo folder
# then open http://localhost:8321
```

## Templates

| Template | Shows |
|---|---|
| GO/chitosan laminate — H₂O permeation (cross-section) | A GO/chitosan composite laminate edge-on: 2–9 rows of GO flakes in brick order, each a patchwork of oxidized domains (orange) carrying grafted chitosan chains and bare graphitic domains (grey). H₂O drops in from the feed and works its way down — along each gallery it hops from one chitosan tip to the next with a short sorption stop (dashed H-bond), slides fast over the graphitic patches and falls through the slit where a flake ends; CO₂ barely sorbs and is turned back at the outer brush. The feed streams left to right as in the lamellar template. Sliders for layers, flake length L, interlayer d, flake thickness, membrane width, support thickness, oxidized fraction, chitosan density/length, molecule size, sorption stop and speed (860 × 480, 5 s / 16 fps) |
| GO/chitosan composite — 3D chitosan channels (H₂O / CO₂) | Pseudo-3D close-up: a GO sheet (hydrophobic) drawn as a ball-and-stick carbon lattice with epoxy / OH groups and edge COOH (or, optionally, the old flat slab), with parallel chitosan chains as shaded space-filling CPK atoms and a cyan glow; H₂O enters the hydrophilic channels between the chains (blue arrow) and travels along them, CO₂ rattles at the mouth and is turned away (red arrow). Camera yaw / pitch / zoom, 2–4 chains, molecules per channel, channel opacity, GO oxidised-site density and atom size (860 × 600, 5.5 s / 16 fps) |
| Hydrogen uses — isometric city (power, transport, industry, buildings) | An isometric city block for a "What is H₂ used for?" slide: an H₂ hub (sphere tank fed by an electrolyser, wind turbines and solar panels) sends H₂ through cyan pipelines, with the molecules visibly flowing, to an H₂ turbine power plant, an H₂ refuelling station, a steel works and ammonia plant, and homes with fuel cells / office towers. Cars, buses, H₂ trucks and a train drive the roads, turbines turn, stacks release only water vapour. Sector titles and small tags are editable (900 × 640, 6 s / 15 fps) |
| Pathway length — thickness vs flake size (3 panels) | Reference GO laminate (thickness *l*) between a thinner one (*l′*, fewer rows) and one of the same thickness made of smaller flakes; H₂ and CO₂ stream left to right over each laminate, some drop in and follow the dashed tortuous route and vanish below, which gets shorter both ways. Rows, flake length, small-flake ratio, flake thickness, gap, molecule size and labels are adjustable; optional flux ∝ 1/path and path-length readout (1240 × 290, 5 s / 20 fps) |
| GO + inert spacer laminate — acts on D, not S (cross-section) | The GO/chitosan cross-section with chitosan swapped for round inert spacers wedged between plain GO flakes: the gallery opens (d ↑), so both gases speed up and a share of gas B leaks through — the spacer changes diffusivity, not sorption (860 × 540, 5 s / 16 fps) |
| Thin vs thick GO laminate — pathway length (2 panels) | Two brick-wall GO laminates side by side (few vs many rows) with a flowing feed; permeants enter at a top-row slit and follow an optional dashed route, so the longer path of the thick film shows as a lower flux; CO₂ is passed per gallery with a set probability (930 × 475, 6 s / 20 fps) |
| Large vs small GO flakes — pathway length (2 panels) | The same pair built from long vs short flakes at equal thickness: small flakes shorten each gallery leg and the route, at the cost of more sieving events (930 × 400, 6 s / 20 fps) |
| Thin film: loose large flakes vs tight small flakes (2 panels) | A thin film of large wrinkled flakes with through-gaps (gaps do not sieve) next to tightly stacked small flakes; staircase row offset adjustable per panel (930 × 330, 6 s / 20 fps) |
| Pure vs mixed gas in one GO gallery — competition (D down, S up, P same) | One gallery fed with pure CO₂ and one with H₂ + CO₂: the same CO₂ crosses per loop, but in the mix it waits longer at each site — diffusivity falls, sorption rises, permeability is unchanged (640 × 224, 6 s / 20 fps) |
| Membrane basics — feed / membrane / permeate | Cartoon of a membrane between feed and permeate: H₂ hops through, CO₂ bounces off and one leaks; thickness bracket *l* and flux arrow *J* (680 × 560, 6 s / 15 fps) |
| Gas transport mechanism (pick one of six) | One of viscous (Poiseuille) flow, Knudsen diffusion, molecular sieving, solution–diffusion, surface diffusion or capillary condensation, chosen from a menu, with a small and a large gas (600 × 420, 4 s / 15 fps) |
| Graphene nanopore — H₂ / CO₂ sieving (3D atoms) | Atomistic graphene sheet (every carbon drawn, ball-and-stick) with an H-terminated nanopore, seen at an angle: H₂ turns end-on and slips through to the permeate, CO₂ lands on the pore and is blocked (red ring) or bounces off the lattice; the aperture ring turns green while H₂ crosses. |
| GO laminate — H₂ / CO₂ through interlayer galleries (3D atoms) | Two stacked GO layers drawn atom by atom (epoxy / –OH on both faces, sp³ carbons puckered, C=O / –OH on flake edges), each two flakes with an inter-flake slit; the slits are offset. H₂ drops through the top slit, hops along gallery O groups and leaves through the bottom slit; CO₂ is blocked at the slit or held on top-face O groups. Spacing, slit width / offset and O coverage adjustable. |
| Crumpled GO formation — flat film to cGO (3D, PS shrink film) | A GO film cast on a polystyrene shrink film is heated (140 °C): the PS shrinks and thickens, the film buckles into fine wrinkles, then coarse faceted crumples sweep in from the edges until the whole film is crumpled cGO; it cools and fades back to flat. Flat-shaded 3D mesh with facet glints, thermometer, shrink arrows and stage captions. |
| GO/CS laminate — sieving H₂O from alcohol vapours | Mixed vapour (H₂O, MeOH, EtOH, IPA, n-BuOH) over a GO/chitosan laminate: H₂O hops chitosan tip to tip through the galleries, MeOH passes slowly, EtOH jams in the first gallery and backs out, IPA and n-BuOH bump the surface. Key with kinetic diameters and pass bars; per-species counts adjustable (1020 × 566, 8 s / 20 fps) |
| Gas dehydration — glycol (TEG) absorption | Wet gas bubbles up a tray contactor through lean TEG; H₂O dissolves (ringed, carried in the liquid) and dry gas leaves overhead; rich TEG passes the lean/rich exchanger to a still column on a fired reboiler, where the water boils off. Carrier selectable (CH₄ / H₂ / CO₂) (900 × 560, 8 s / 20 fps) |
| Gas dehydration — compression + cooling (knock-out) | Compressor (gas packs closer and heats up), finned air cooler with fans, then a knock-out drum: below the dew point H₂O condenses into droplets that fall out and are drained; a set share stays as vapour (960 × 460, 10 s / 20 fps) |
| Gas dehydration — adsorption on silica gel (twin beds) | Two silica-gel beds: the bed on line takes up H₂O behind a moving front (gel turns blue → pink) while the other is heated and vents its water; valves swap halfway; a magnifier bowl shows beads loading and releasing water (960 × 600, 8 s / 20 fps) |
| Amine scrubbing (absorber + stripper) | Absorber and stripper columns in a loop: lean amine takes up CO₂ from the flue gas, rich amine is heated in the stripper and CO₂ leaves at the top (800 × 560, 6 s / 15 fps) |
| Pathway engineering — coupled vs decoupled (3 panels) | Conventional GO laminate (one tortuous route sets both flux and sieving) next to a pathway-engineered laminate with aligned Å-scale pores (path ≈ thickness, one sieving gate), plus a permeance–selectivity map; the map, bars and path guide can each be switched off (1240 × 560, 6 s / 16 fps) |
| P–S map — flat vs crumpled GO insets (title slide) | Compact permeance–selectivity map with a hand-drawn flat GO laminate below the trade-off line and crumpled multidomain GO above it, linked by a "strain-induced crumpling" arrow (600 × 510) |
| P–S map — lamellar + crumpled template insets | The same map with the *Lamellar GO* and *Crumpled GO cross-section* templates of this studio running live as text-free insets; tick "Use my Lamellar / Crumpled settings" to drive the insets with your own settings of those templates (600 × 680) |
| Flow reactor (packed bed) | Gas molecules flowing through a catalyst bed, changing color as they convert (defaults set up for CO₂ methanation: CO₂ + 4 H₂ → CH₄ + 2 H₂O over Ni/Al₂O₃) |
| Gas separation membrane (2D) | Feed flowing over a horizontal membrane: choose any pair from H₂, He, H₂O, N₂, O₂, CO, CH₄, CO₂ and set the permeated fraction of each — permeating molecules pass through the pores, the rest are swept to the retentate (defaults set up for H₂/CO₂ separation through a graphene oxide membrane) |
| Lamellar GO membrane — tortuous path | A GO laminate drawn as a brick wall of flakes of length L in offset rows, separated by interlayer galleries of height d, on a macroporous support. The molecules' route is generated from the drawn gaps rather than sketched alongside them: a permeating molecule runs along a gallery until the flake above it ends, drops through that slit and starts again one layer down, so its path is many times the film thickness — that long path is the low permeance, while the gallery height (keyed to gas A's size) is the sieve that keeps the larger gas out. The dashed guide is the real route of the first permeating molecule, not a decoration. Flow speed ¼× to 3× (default ⅓×) plus a separate in-membrane slowdown, and a size slider for every part — layers, flake length L, interlayer spacing d, flake thickness, membrane width, support, molecules and labels (defaults show H₂/CO₂; 860 × 540, ≈ 0.37 MB at 4 s / 20 fps) |
| Gas separation membrane (3D slab) | The generic membrane figure drawn in perspective: the feed enters from the left and fans out over the slab's top face, the permeating gas drops straight through into the permeate space below, and the rejected gas is swept across and off to the right as retentate, with a hollow ΔP arrow on the left for the driving force. Molecules follow the slab's own axes and shrink as they recede, and anything under the top face is hidden by the slab. Any gas pair, a permeated fraction for each, and a size slider for every part — slab width, depth and thickness, molecules, arrows, ΔP arrow and labels — so it can be re-proportioned for a slide (defaults show H₂ permeating and CO₂ retained; 880 × 460) |
| Polymeric membrane (solution–diffusion) | Dense polymer film with entangled chains and no size-sieving pores: both gases dissolve at the feed face, hop between free-volume elements and desorb into the permeate. Gas A diffuses faster, gas B is more soluble and lingers at half the rate, so both get through — high flux, low selectivity (the Robeson trade-off). Every route starts and ends off-canvas, so no molecule wraps inside the frame. Flow speed ¼× to 4× (default ½×; 3× is left out because it would put gas B at 1.5×, which does not tile the loop) and a molecule-size slider (defaults show H₂/CO₂; 800 × 500) |
| Crumpled GO membrane — cross-section (cGO) | Strain-crumpled GO laminate with a multidomain structure (Zhang et al., *Nat. Nanotechnol.* 2025): expanded interlayer pockets take gas up quickly, compact domains sieve it — gas A rides the interlayer channel and threads the sieve to the permeate, gas B is mostly swept to the retentate (defaults show H₂/CO₂) |
| Crumpled GO membrane — 3D view (cGO) | The same separation seen in 3D: a static crumpled graphene oxide flake with H₂ slipping through the wrinkled laminate into the permeate, while bulkier CO₂ is turned away at the surface and sweeps off to the sides. Only the gas moves. Raise “CO₂ break-through” above 0 for a finite rather than perfect selectivity |
| Cryogenic distillation (tray column) | A cryogenic sieve-tray column: the feed is cooled in a heat exchanger and expanded through a J–T valve into the middle of the column. The volatile gas rises through the trays as vapour to the condenser and leaves overhead; the heavy gas runs across each tray and down each downcomer as liquid into the reboiler sump. Includes reflux droplets, boiling bubbles, tray liquid tinted by composition, rectifying/stripping brackets and a temperature gradient labelled with the boiling points (defaults show H₂/CO₂ at ~30 bar, −50 °C top / −5 °C sump; choose N₂/O₂ for air separation; 720 × 800, ≈ 0.56 MB at 3 s / 20 fps) |
| Steam methane reforming (SMR) | Top-fired reformer with burner flames and Ni catalyst tubes (CH₄ + H₂O → CO + 3 H₂), a waste-heat boiler, then a water–gas shift bed (CO + H₂O → CO₂ + H₂). Each gas packet enters as CH₄ + 2 H₂O and leaves as CO₂ + 4 H₂; every molecule changes species in place, with a flash, as it crosses a reaction front (800 × 560, ≈ 0.6 MB) |
| Coal gasification (entrained flow) | Slagging entrained-flow gasifier: coal–water slurry and O₂ meet at the top burner, coal particles swirl down through the flame and shrink as they gasify to CO + H₂ (+ some CO₂), the ash melts to slag at the throat and freezes in the water quench; syngas leaves through the dip tube, quench and scrubber, then takes on steam and passes a water–gas shift bed where each CO becomes CO₂ with a new H₂ behind it, so the product is H₂ + CO₂. Refractory lining, reaction equations with ΔH° (760 × 680, ≈ 0.6 MB) |
| Pressure swing adsorption (PSA) | Twin-bed PSA cycle: one column adsorbs gas B at high pressure while gas A passes through as product, the other is blown down at low pressure to release gas B as off-gas — beds swap every half cycle, with pressure gauges and valve highlights. Flow speed runs from ¼× to 3× (default ⅓×); the adsorbed gas slows by taking longer over its single trip per half cycle, so it still reaches its bead before the swap (defaults show H₂ purification over a zeolite bed) |
| Catalyst surface reaction | Adsorption → surface reaction (color change) → desorption on an atomic surface |
| Particle diffusion | Brownian-style particle motion in a container |
| Reaction energy diagram | A marker crossing the activation barrier, with Ea and ΔE annotations |
| Traveling wave | Propagating sine wave with oscillating medium particles |
| Catalytic / process cycle | Four-step cycle diagram with a marker traveling around it |

## Usage

1. Pick a template (A–Z) or one of your presets, then tweak its colors, labels, and parameters in the sidebar.
2. Set canvas size, optional title, duration, and frame rate.
3. Click **Export GIF** — the file downloads immediately and loops forever.
4. **Save current frame as PNG** grabs a still for figures.

### Transparent background

Tick **Canvas → Transparent background** to export a GIF without a background, e.g. to
lay it over a coloured slide. A GIF pixel is either fully transparent or fully opaque, so:

- pixels more see-through than **Edge cutoff** become transparent;
- everything else that is partly covered (anti-aliased edges, glows, translucent fills)
  is blended onto the **Edge matte** colour — set it to the colour of your slide;
- the preview shows a checkerboard where the GIF will be transparent;
- **Save current frame as PNG** keeps the real alpha channel.

Transparent GIFs are somewhat larger: a frame whose successor uncovers background
has to be cleared (GIF disposal 2) and the next frame stored whole.

### Removing text and arrows

The **Text & arrows** box lists every label and every arrow the current template
draws (it fills in as the animation plays). Untick an item to remove it from the
preview and the export, or use **Show text labels / Show arrows** to switch whole
groups off. Hovering a list entry outlines that element in magenta in the preview
(the outline never appears in exports). Labels are matched by their text, arrows by
the line of template code that draws them, so one entry may cover a family of arrows
drawn in a loop.

### Saving your settings as presets

The template list is sorted A–Z. Your own presets sit above it, under **My presets** (marked ★).

Once you change anything (template options, hidden text or arrows, canvas, animation or
transparency), a yellow bar asks whether to save the settings as a preset. Switching to
another template with unsaved changes asks the same question:

- **Save preset** adds the settings to **My presets** under a name you choose.
- **Update “…”** overwrites the preset you started from. **Save as new** keeps that preset and adds a new one.
- **Don't save** keeps the changes for this session but does not store them. You are only asked again
  if you change something else.
- **Revert** goes back to the template defaults, or to the preset as it was saved.

Presets are stored in this browser (`localStorage`). Use **Export presets / Import presets…** to keep
them in a `.json` file or to move them to another computer. Hidden arrows are stored by the code
line that draws them, so after an update to `index.html` a preset may show an arrow it used to hide.

### Panel width

Drag the line between the sidebar and the preview to make the panel wider or narrower. The width is
remembered. Double-click the line to go back to the default width.

All animations are built from integer-frequency motion, so every exported GIF
loops seamlessly. Exports use a built-in GIF89a encoder (LZW compression, one global
palette for the whole animation), so the app works fully offline.

Tips:
- PowerPoint, Google Slides, Twitter/X, and most journals' supplementary
  material accept GIFs directly.
- Keep durations ≤ 5 s and the canvas ≤ 800 px wide for small file sizes.
- Lower the frame rate to ~12 fps to cut file size roughly in half.
- What really drives file size is how much of the frame *moves*. Pixels that are
  identical to the previous frame are written as transparent and cost almost
  nothing, so a static background is close to free and fewer molecules means a
  smaller file. Measured on the cGO template at 700 × 620, 3 s, 20 fps: 0.71 MB
  with its default 18 H₂ + 9 CO₂, 0.44 MB at 12 fps. At 4 s / 30 fps but only
  6 H₂ + 3 CO₂ it is 0.58 MB — twice the frames, still smaller, because far less
  of each frame changes.

## Adding your own template

Open `index.html` and add an entry to the `TEMPLATES` object with:
- `name`, `desc` — shown in the sidebar,
- `params` — an array of
  `{key, label, type: color|range|text|checkbox|select, def, min, max, step}`
  (a `select` takes `options: [[value, label], ...]` and hands `draw` the value as
  a **string**),
- `draw(ctx, t, P, W, H)` — a canvas draw function where `t ∈ [0,1)` is the
  loop phase and `P` holds the current parameter values,
- `canvas: {w, h}` — optional; the canvas size to switch to when the template is
  selected, for templates that need a shape other than the 800 × 450 default,
- `anim: {duration, fps}` — optional; the loop length and frame rate to switch to.

Draw every label with `text()` and every arrow with `arrow()`, `fatArrow()`,
`arcArrow()` or `vArrow2()` — that is what makes them show up in the **Text & arrows**
list. Leave the background unpainted (the app fills it, or leaves it transparent).

The exporter builds one palette for the whole animation and stores each frame as
a difference from the one before. Two consequences worth designing around: parts
of the scene that never move are nearly free, and a `draw` that jitters every
pixel slightly on every frame will blow up the file for no visible gain.

Use only **integer multiples** of `t` inside `sin/cos` (or phase-local motion
with fade-in/out) so the GIF loops without a visible seam.

The SMR, gasifier, PSA, cryogenic distillation, 3D membrane slab and lamellar GO
templates have a size slider (in %) for every part — furnace/gasifier width and
height, tubes, pellets, flames, boiler, scrubber, shift reactor width and height,
columns, trays, adsorbent beads, flakes, interlayer spacing, molecules, coal
particles, pipes and labels.
They lay themselves out in design units from those sizes (see `fitLayout`), so
a part that grows pushes its neighbours aside, and the whole drawing shrinks
to fit the canvas if it no longer does. It never scales up past the default,
so shrinking one part leaves margin rather than inflating everything else.

For flow slower than one pass per loop, use `flowCount` / `flowPhase` (see the
SMR, gasifier, PSA, 3D membrane slab, polymer and lamellar GO templates): at
speed 1/m every mover gets m copies spaced 1/m apart in phase, which hand over to one another at the loop point, so ½×, ⅓× and
¼× still loop seamlessly.
