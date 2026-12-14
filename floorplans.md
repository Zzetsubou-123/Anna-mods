# Designing SVG floorplans

How interiors are drawn in this project, and how to make a new one that looks
as clean as the home. Reference implementation: `js/data/home.js`, symbols in
`js/data/symbols.js`, styling in `css/stage.css` under "Floorplan". An interior is exported as `interior({ name, spawn, rooms, walls, windows, lamps, decor, doors, locations, … })` from `js/data/floorplan.js`, which fills the defaults (parent `town`, 800×500 canvas). `npm run validate` checks that every door's hinge and closed points are wall ends (the gap matches the wall split).

## 1. Canvas and grid

- Every map is an 800 × 500 viewBox. The map scales to fit the stage, so think
  in these units, not pixels.
- **Everything sits on a 10-unit grid.** Wall centerlines, furniture corners,
  door gaps. If a coordinate doesn't end in 0, you're probably eyeballing it.
- Leave a margin: the building outline starts at (60, 40) and ends at
  (740, 460). The empty band around it is what makes the plan read as an object
  on the stage.
- Rooms are rectangles or L-shapes. Decide the room grid first, on paper or in
  a comment at the top of the file, before touching furniture:

  ```
  bedroom   60..330 × 40..250       living   330..740 × 40..300
  study     60..330 × 250..460      bathroom 560..740 × 300..460
  ```

## 2. Walls

Walls are **data** on the map (`walls`), drawn by the renderer as filled
rectangles and read by the pathfinder as obstacles. Never draw a wall inside
`decor` — the walker would stroll through it.

- Thickness is `WALL` (6) in `symbols.js`. Wall rectangles are centred on the
  grid line, 3 either side.
- Each entry is `[x1, y1, x2, y2, ext?]`. `ext` is `[start, end]`, each `1` or
  `0`: `1` extends that end by half the thickness so it fills the corner where
  it meets another wall; `0` stops it dead. **Use `0` at every door gap** so
  the gap stays exactly the width you intended.
- Door gaps are 40 wide. One wall segment ends at the gap, the next starts
  after it:

  ```js
  [330, 40, 330, 180, [1, 0]],   // down to the gap
  [330, 220, 330, 380, [0, 0]],  // between two gaps
  [330, 420, 330, 460, [0, 1]],  // after the gap, into the corner
  ```

- Draw the outer walls first, then interior partitions. Comment each segment
  with which rooms it separates; you will thank yourself later.

## 3. Rooms and floors

Rooms are data on the map, one entry per room:

```js
rooms: {
  study: { name: 'Study', tone: 'work', floor: 'M60 250 H330 V460 H60 Z', label: [72, 268], dark: s => isDark(s.slot) },
}
```

- `floor` is a path using the wall centerlines as corners; the wall rectangles
  cover the seam. L-shaped rooms are one path. The renderer draws it **first**
  and reuses the same path as the room's shade.
- `tone` (optional) tints that floor: `sleep`, `work`, `live`, `bath`, `cook`,
  `public`. The colours are a few steps apart on purpose. Omit it and the room
  stays `--floor`.
- `label` is where the room name goes (see §7 for placement).
- `dark` (optional) hides the room's contents under an opaque shade: furniture,
  decor and character markers disappear and can't be clicked. It's a default —
  a boolean or a function of state, like "dark at night" above. Storylines
  override it with `setRoomDark('study', true | false | null)`.
- Each room also has an empty `overlay` group above its shade, for things like
  animated text. Give the room an `overlay(s)` function returning SVG markup
  and it is re-rendered on every state change. Home bedroom uses this for
  join nights: `flags.bedSexOverlay` is always `missionary` (draws
  `img/bed_overlays/missionary_top.png`) inset on the bed with rounded,
  feathered edges (hidden while the room is dark). Locked join then swaps to
  macro-scenes. Renderer also accepts `cowgirl` / `doggy` / `creampie`.

Layer order on the map, bottom to top: floors → decor → locations → character
markers → rooms (shade, label, overlay) → doors. Doors stay visible on a dark
room because they sit in the wall, not in the room.

## 4. Doors

Doors are data, not drawing. Each has a hinge point and two leaf endpoints:

```js
bedroom: { name: 'Bedroom door', hinge: [330, 180], closed: [330, 220], open: [370, 180], isOpen: true }
```

- `hinge` is one end of the gap, `closed` the other end (the leaf lies across
  the gap), `open` is the hinge swung 90° into whichever room it opens into.
- Doors open **into the room they lead to**, not into the corridor: bedroom
  and study doors open into the living room (that is where you stand when you
  open them), the bathroom door opens into the bathroom.
- `exit: true` makes clicking it leave the map instead of toggling.
- No swing arcs. They are an architect's convention for clearance, not
  something a player needs. The leaf line alone reads as a door.

Keep the 40-unit swing clear of furniture. An open leaf through a bookshelf
looks wrong even if nothing is technically broken.

## 5. Furniture: use symbols

Never hand-draw a piece of furniture inside a map file. Add a function to
`symbols.js` and call it. This is what keeps every chair the same chair.

```js
svg: bed(70, 50, 120, 180),
svg: desk(70, 290, 60, 130, 'left'),   // monitor against the left wall, chair on the right
svg: s => desk(70, 290, 60, 130, 'left') + (s.flags.tissuesOnDesk ? tissues(108, 352) : ''),  // state overlay, like bin(full) or bedStains(level) / usedCondom / floorClothes / floorWet / sofaClothes+sofaCondom(+2)+sofaWet on the sofa
```

Writing a new symbol:

- Signature is `(x, y, w, h)` for rectangular things, `(cx, cy)` for round or
  small things. Orientation is a string argument (`'top'`, `'left'`…) when it
  matters.
- Draw the outline first, then one or two interior details that make it
  recognisable from above: pillows on a bed, a sink basin and four hob rings on
  a counter, armrests on a sofa, a tank behind a toilet. **Two details,
  maximum.** More and it becomes an illustration instead of a plan symbol.
- Use `rx` of 2–8 on rectangles. Hard corners look like boxes; big radii look
  like blobs.
- Don't set `stroke` or `fill` in the symbol. Put a material class on the shape
  (`wood` is the default when you set none): `linen`, `pillow`, `cloth`,
  `cushion`, `ceramic`, `water`, `metal`, `screen`, `foliage`, `bark`, `stucco`,
  `glass`, `stone`, `hob`, `mat`, `felt` (casino tables). Stroke-only marks (a
  blanket fold, shelf lines, legs) get `detail` so they don't fill. Colours live
  in `css/stage.css` and follow the dark theme. The one exception is
  `stroke-width="3"` on something like a chair back that needs to read heavier
  than its outline. Casino extras in `symbols.js`: `feltTable`, `roulette`,
  `slotBank`, `chipTray`, `safe`.
- Keep inner shapes at least 8 units from the outline so they survive being
  scaled down.

Rough reference sizes (grid units): single bed 90×180, double 120×180,
nightstand 30, chair 22, dining table r 32, sofa 120×60, desk 60 deep,
kitchen counter 50 deep, bathtub 110×60, toilet ~24×28.

## 6. Three visual tiers

A plan should be readable at a glance. Which things are *walls*, which can I
*click*, which are just *there*? That is three tiers, and the CSS enforces them:

| tier | group / class | stroke | fill |
|---|---|---|---|
| walls | `.wall` | none | ink, solid |
| interactive furniture | location with `svg:` → `.building.furniture` | ink, 1.5 | material class, else wood |
| decor | `.decor` | ink-soft, 1.2 | material class, else wood |
| town building | `.building` without `svg` | ink, 1.5 | `tone` (`home`, `cafe`, `work`, `shop`, `drug`, `stay`, `church`), else stucco |

Hover and current turn the stroke accent; they leave the fill alone. While
employed, the town building for `JOBS[job].workplace.map` also shows a
briefcase `.job-badge` (and `.workplace` accent stroke) — toggled in
`renderLocations`. Overlays
on a piece (`bedStains`, `tissues`, `usedCondom`, `floorClothes`, `floorWet`) keep their own fill. Room
labels are a quieter tier: 10px, soft ink, uppercase. Outdoor maps (`outdoor: true`)
get a grass `.ground` and roads in `--mat-road`.

A location's `name`, `desc`, `icon`, `actions`, `svg` and `visible` may each
be a **function of state** instead of a value; the renderer re-evaluates them
on every change. That is how a desk is "Empty desk" until you have the job, or
the staff kitchenette doesn't exist for visitors:

```js
name: s => s.job === 'office' ? 'Your desk' : 'Empty desk',
actions: s => s.job === 'office' ? ['work'] : [],
visible: s => s.job === 'office',
```

Hidden locations can't be clicked and hide any character markers on them.

The rule for sorting: **if the player can do something with it, it is a
location; otherwise it is decor.** Don't make decor interactive to fill out a
room, and don't make a location out of something that only has one trivial
action — attach that action to a nearby piece instead.

## 7. Placement

This is where most "it looks off" comes from.

- **Anchor to walls.** Beds, wardrobes, desks, counters, sofas, tubs, toilets
  all go against a wall, 10 units off the centerline (so 7 off the wall face).
  Floating furniture is for dining tables and rugs, nothing else.
- **Orient toward something.** The desk faces a wall, the chair sits behind it.
  The sofa faces the TV. A bed's pillows are at the wall end.
- **Respect doors.** Nothing within the 40-unit swing, and nothing in the path
  from a door to the room's main piece.
- **Match the room.** A study has a desk and shelves. If you need a sixth piece
  to make a room feel full, the room is too big.
- **Labels go in the empty corner**, not the top-left by default. Check the
  render: if a label touches furniture, move the label, not the furniture.

## 8. Workflow

1. Sketch the room grid in the file header comment.
2. Floors → walls → labels → doors. Render. Fix walls before adding anything
   else; furniture hides wall mistakes.
3. Interactive furniture as locations, with actions.
4. Decor.
5. Render again, look at it at the size it will be played at, fix overlaps.

Rendering outside the browser is quick and worth doing every few edits:

```sh
node --input-type=module -e "
import { HOME as MAP } from './js/data/home.js';
import fs from 'fs';
const furn = Object.values(MAP.locations).map(l => '<g class=\"loc\">' + l.svg + '</g>').join('');
const doors = Object.values(MAP.doors || {}).map(d => { const [tx,ty] = d.isOpen ? d.open : d.closed;
  return '<path class=\"leaf\" d=\"M' + d.hinge[0] + ' ' + d.hinge[1] + ' L' + tx + ' ' + ty + '\"/>'; }).join('');
fs.writeFileSync('/tmp/plan.svg', '<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 800 500\" width=\"800\" height=\"500\" style=\"background:#f4f2ee\"><style>.floor{fill:#f4f1eb}.wall{fill:#1f1d1a}.decor{stroke:#6d6862;stroke-width:1.2;fill:#c9b08a}.linen{fill:#f7f2ea}.foliage{fill:#7d9674}.water{fill:#b4ccd0}.stone{fill:#d9d3c8}.stucco{fill:#e6dfd4}.detail{fill:none}.loc{stroke:#1f1d1a;stroke-width:1.5;fill:#c9b08a}.leaf{stroke:#6d5644;stroke-width:3;stroke-linecap:round;fill:none}</style>' + MAP.decor + furn + doors + '</svg>');
"
qlmanage -t -s 800 -o /tmp /tmp/plan.svg   # macOS; or open /tmp/plan.svg in a browser
```

Swap `HOME` / `./js/data/home.js` for the map you're working on.

## 9. Lamps and windows

**Lamps** are data on the map, like doors:

```js
lamps: {
  study: { name: 'Desk lamp', x: 120, y: 300, room: 'study' },
}
```

They render above the rooms layer so they stay clickable in a dark room, and
their on/off state lives in `state.lamps`. A lamp that is on shows a warm bulb;
at night it also casts a soft radial glow (`--lamp`). Lamps are purely visual
and independent of room darkness (§3), which is a story device. If a
storyline wants the two linked, it can: a room's `dark` may read
`isLampOn(s, lampId, mapId)`, or a script can react to `lamp:on` / `lamp:off`
(both cancellable, so "the bulb's gone" is possible too).

Put lamps where a lamp would be: on a nightstand, on a desk, beside a sofa;
one per room is plenty.

**Fixed lights** are the non-interactive counterpart — street lamps in town,
ceiling fittings in the café and office:

```js
lights: [
  { x: 140, y: 238 },                               // street lamp: ring + bulb symbol, glow when dark
  { x: 250, y: 250, r: 150, kind: 'ceiling' },      // glow only, no symbol
]
```

No state, no clicks: the whole `.lights` group gets `.lit` at evening and
night (`isDark`) and the glows fade in. `r` is the glow radius (default 72).

**Windows** are data on the map, like walls:

```js
windows: [
  [57, 100, 6, 100, 'right'],   // x, y, w, h, direction the light enters
],
```

The renderer draws them over the wall as a lighter band, and the
`windowLight` effect casts a soft beam into the room in the given direction —
sun-coloured by day, moon-blue in the evening and at night, dimmer in rain or
snow. Make them the wall's thickness (6) and 60–120 long, on outer walls
only, and only where a window makes sense (a café front, not a bathroom).

Light stops at walls: a lamp's or light's glow is clipped to the room it stands in (the lamp's `room`, else the room under it). Outdoors, or where there's no room, enterable buildings, houses (`enterable: false`, `obstacles`) and plain building footprints are masked out of the glow; drawn places like the park are not. Put a light inside the room it should light.

## 9b. Effects

Visual effects are small objects registered with `addEffect()` in
`js/data/effects.js` (registry in `js/effects.js`). Each says when it's
`active(s)`, and either draws SVG into a map layer — `lighting` (under the
room shades, so dark rooms stay dark) or `overlay` (over everything) — or
toggles a `stageClass` so CSS can animate something over the stage. Window
light, rain and snow are the built-ins. Weather effects only show on maps
with `outdoor: true`.

## 10. Outdoors

The same approach works outside; only the symbols change:

- `tree(cx, cy, r)` — canopy circle with a trunk dot and three radial ticks.
  Vary `r` (11–19) and cluster in twos and threes; a row of identical trees
  looks like a hedge.
- `bush(cx, cy, r)` — plain small circle, for filling corners.
- `pond(cx, cy, rx, ry)` — ellipse with a dashed inner shoreline.
- `bench(x, y, w)` — a thin rect with two leg ticks.
- Beach: `palm`, `duneGrass`, `rocks`, `umbrella`, `towels` (bus stop uses the
  town-style `icon: 'bus'` box). Changing rooms are a small walled cabin on the
  east sand (`walls` / `rooms.changing` / door, interior partition into two
  booths; `lockers` + `bench` west, `beachStall` east as `stall`) — same
  dark-room + door rules as interiors; `listen` (ear, west of the door) appears
  during a stay-outside beach cuck — he can roam the sand; door stays shut.
  Sand is a `<path class="sand" fill-rule="evenodd">` over the outdoor ground
  with a hole punched for the changing-room footprint (floor + walls are drawn
  under decor, so a full sand rect would bury them); the sea is a `water` path
  with a scalloped shore, a `sand wet` strip, and a dashed `foam` line. Deep
  water is an `obstacles` band. Materials `--mat-sand`, `--mat-sand-wet`,
  `--mat-foam` in `css/base.css`.
- Mark a photo spot with `cameraMark(cx, cy)` (Lucide camera; same idea as
  `ear` for listening). Use it on locations tied to a Camera app shot
  (`js/data/camera.js`).

Outdoor decor goes in `<g class="decor outdoors">`. Trees and bushes carry
`foliage` (and a `bark` trunk dot); the town ground is a grass rect drawn
because the map is `outdoor`. Keep trees off the roads and 10+ units from buildings.

**Background houses** that aren't enterable are `house(x, y, w, h)` in a
`.decor.houses` group — a footprint with a ridge line, no label — and the
same rects go in the map's `obstacles` list so the walker goes around them.

A **place that is not a building** (a park, a square) is a location with an
`svg` drawing instead of a labelled box: compose it from the symbols and put
its name in a `<text>` inside the drawing — text inside a drawn location is
styled as a label automatically.

## 11. Walking and pathfinding

The player is a pin on the map and walks where you click (`js/player.js`),
along a path found on a 10-unit grid (`js/nav.js`). Clicking a location walks
to it first, then enters it. What blocks a cell:

- walls (that's why they are data, §2)
- door leaves — a closed door seals its gap, an open leaf is a thin obstacle
  along the wall
- visible locations' hit boxes (the walker goes *around* furniture and
  buildings, and stops on the ring of cells just outside) — unless the
  location sets `walkable: true` (floor overlays you can still click, e.g.
  home `floorMess` clothes / wet spot)
- the whole floor of a dark room (§3)

Decor is walkable, so don't rely on a decor table to block a corridor.

Every map needs a `spawn: [x, y]` — where the player stands on entering,
normally just inside the front door. Coming back *up* to a parent map puts
the player just below the building they left. Keep spawn points and the cells
around door gaps free of furniture, or the player will have nowhere to stand.

The pathfinder is character-agnostic (`findPathToPoint`, `findPathToLocation`
take any start point). NPCs use the same grid (`js/npc.js`).

## 12. Checklist before calling it done

- [ ] Every coordinate is a multiple of 10
- [ ] All four outer walls present (a `Z` in a path closes to the last `M`, not the start — use explicit segments)
- [ ] Walls are in `walls`, not drawn in `decor`; door gaps exactly 40, wall ends at gaps use `ext = 0`
- [ ] `spawn` set, inside the front door, on a free cell
- [ ] Each door opens into the room it leads to; nothing in its swing
- [ ] Every room has an entry in `rooms` with a floor path and a label
- [ ] No furniture drawn inline — all from `symbols.js`
- [ ] Everything that can be used is a location; everything else is decor
- [ ] Big pieces touch a wall; chairs face their table/desk
- [ ] Labels don't touch anything
- [ ] Looks right in dark mode (toggle `data-theme="dark"` on `<html>`)
