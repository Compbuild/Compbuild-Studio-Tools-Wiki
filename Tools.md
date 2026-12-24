# Tools

The left **rail** holds every tool. The active tool's settings appear in the
**right panel**, with a **?** button (a short description of the tool) and, for
Sculpt/Paint/Biome, three **preset slots** — see
[[Materials, Palettes & Presets]].

Numbers are **sliders**: click or drag anywhere along one, or use **−** and **＋**.
Every control **explains itself on hover**.

---

## Select (pointer)

The neutral pointer. Aim and click to box-select (first click a corner, second
completes the box). A carried clipboard can be **planted** and placed here too.
Clicking away from the selection clears it.

## Selection

Two clicks make a box. Drag its **arrows** to move, its **edges** to resize,
and the gold **ring** to rotate 90°. The right panel shows its size and volume,
with **Confirm selection** and **Clear selection** pinned at the bottom and more
under **Rotate, flip, nudge**.

### More than a box

The buttons at the top of the settings choose how you select:

| Way | How |
| --- | --- |
| **Box** | Two clicks, corner to corner. |
| **Connected** | One click selects everything connected to that block: click a roof and you have the whole roof. |
| **Lasso** | Hold the mouse button and draw around the blocks. |

- **Match** (Connected) decides what counts as connected: **Same** kind of block,
  **Similar** (planks with their stairs, slabs and fences) or **Any** block that
  touches. **Reach** is how far from your click it looks.
- **Depth** (Lasso) is how many blocks behind the ones you see are taken too.

**Add and take away.** Hold **Ctrl** and click to add to the selection, **Ctrl** and
right-click to take away, in all three ways. Or press **Add** or **Remove** in the
panel, so that every click does it.

Fill, Replace, Delete, Copy, Cut, Move, Walls, Stack, Gradient and Noise fill change
only what is selected, whatever its shape.

## Sculpt (terrain)

Raises, lowers, and reshapes terrain under the brush. Pick a **Type** from the
grid (icons + hover text), set **Radius** and **Intensity**, then click or
**hold** on the ground. Sculpting is **terrain-based**: raised ground reuses
each column's own surface block (grass stays grass, sand stays sand), so the
picked material never changes a sculpt result.

**Types (12):** Raise · Lower · Smooth · Flatten · Noise · Erode · **Extrude**
(pull the footprint straight up, hard-edged) · **Cliff** (terrace toward the
nearest step — low ground **builds up**, high ground **shaves down**, so it
shapes plateaus rather than only carving) · **Roughen** (light scattered
pitting) · **Distort** (rolling world-anchored waves) · **Shatter** (break into
sunken slabs along Voronoi seams) · **Slope** (see below).

### Slope

Grades a **finite, tilted rectangular surface** — ideal for roads, highways,
railways, embankments, retaining walls, canals, mountain passes and runways.
Best used in **cursor mode** (the tool follows the mouse cursor):

1. **Left-click** to set the **origin**.
2. **Move the cursor** forward/back (and aim at higher/lower ground) to set the
   **direction** and **steepness** — a translucent tilted plane previews it.
3. **Hold right-click** to lock the angle and start sizing. While held:
   - move **forward / back** to set the **length**,
   - move **left / right** to stretch the **width** — the angle stays exactly
     the same, so it behaves like stretching one rectangular plane rather than
     drawing separate ramps.
4. **Release right-click** to commit the whole surface as one undoable edit.
5. **Left-click again** to start a new slope.

The right panel shows the live **angle**, **height difference (Δh)**,
**run** and **Euclidean distance**, plus a **Width** slider and a **Reset**
button. Very large slopes are batched into a single efficient edit.

**Falloff** is a curve picker: **Flat**, **Smooth** (rounded dome), **Linear**,
**Plateau** (flat top then drop), **Spike**, **Round** (spherical cap). **Edge**
= **Natural** (organically wobbled rim, never a perfect circle) or **Exact**.
**Stroke** = **Flow** (hold-and-drag continuous) or **Tap** (one apply/click).

## Paint

Re-skins the terrain **Surface** (a few layers deep) or fills the brush
**Volume** with your material.

- **Mode:** **Single** (one material), **Noise** (a weighted **palette** shaped
  by a pattern), or **Gradient** (radial fade through the palette).
- **Patterns:** Smooth (rolling blobs) · Cells (Voronoi patches) · Cracks (thin
  boundary lines) · Blobs (lava-lamp metaballs) · Static (per-block mix) ·
  Scatter (blobs with dithered edges), with a live preview swatch and a **Size**.

## Paint Brush

Freehand block placing: paints your material wherever you click or drag, using
the current brush shape and radius.

## Scatter

Scatters objects across terrain **inside the brush** — the natural-detail tool
for trees, rocks, foliage and props.

- **Palette:** build a list of objects to scatter from three sources —
  **+ Clipboard copy** (whatever you last copied), **+ Schematic file** (opens
  the browser to add a `.schem`), and **+ Single block** (grass, flowers, …).
  Each object has a **weight** (how often it's picked) and can be toggled off
  by clicking its thumbnail.
- **Brush:** **Density** (sparse / medium / dense), **Size** (radius),
  **Spacing** (minimum gap between placements), **Random turn** (random
  quarter-turns), and **Mirror**.
- **Clump:** single blocks grow into **blobs** — set the clump size and a
  **Round** or **Square** shape — so grass and flowers land in natural patches
  that hug the surface instead of lone blocks.
- **Place on:** an optional **mask** restricting placement to chosen surface
  blocks (e.g. only grass); default is any surface.
- **Live preview:** the panel shows a **genuine simulated dab** — a pad the
  brush's exact radius with the real planner run over it — so density, spacing,
  turning and clumping read true before you paint.

**Paint to place** — each stroke lands as one **undoable** edit (**Ctrl+Z**).

## Gradient

A Photoshop-style dithered fade between **two material swatches** (A → B).
Choose **Linear** or **Radial**, run it along the selection's tallest axis or
**click two blocks** to aim the fade at any angle, then **Apply**.

## Symmetry

The **Symmetry** card repeats what you do on the other sides, with every tool that
places blocks, and pastes too.

- **2-way** mirrors to the other side, **4-way** to all four, and **Circle** repeats
  it around a centre, 2 to 16 times.
- **Move the centre**, then click a block. *On a block* suits builds an odd number of
  blocks wide, *Between* an even number.
- Stairs, doors and signs turn to match. One **Ctrl+Z** takes back all sides.

## Your last copies

The **Copies** card keeps the last ten things you copied, as small pictures. Click
one to carry it again. The **pin** in its corner keeps it, also after you leave the
game (up to 12), and the **✕** forgets it.

## What a copy takes along

Three switches on the clipboard card, also under **Actions** in the right panel:

| Switch | On | Off |
| ------ | -- | --- |
| **Air** | Empty space in the copy clears what is there. Those blocks are outlined in red first. | Only blocks are pasted, around what is there. |
| **Entities** | Armor stands, paintings, item frames, animals and other entities come along. Yellow boxes show them. | They stay behind. |
| **Contents** | What is in chests and on signs and banners comes along. | Chests arrive empty, signs blank. |

All three start switched on and are remembered. Copy, cut, paste and move follow
them, and undo brings everything back. On servers, **Entities** and **Contents** need
the Compbuild plugin. Players, dropped items and arrows are never copied.

## Transform (clipboard)

Shapes the **clipboard** before you place it. Copy something, then:

- **Rotate** to any angle (15° steps or ±90 chips) — block *positions* rotate
  exactly; block *states* snap to the nearest 90° (stairs can't face 37°).
- **Scale** per axis or uniformly (Lock/Free).
- **Mirror**, and **snap** placement to a grid (off/2/4/8/16).

A textured ghost shows the exact result on top of the block you point at; click
to place (and place again — settings stay until **Reset**).

## Array

Places repeated copies of the clipboard in a line: set the count with
**Ctrl+wheel**, then click a block to set the step direction/spacing. Air is
skipped so copies overlay terrain. Chest contents, signs and entities come along if
**Contents** and **Entities** are on.

## Path

Click to drop points; a **live ghost** shows the exact blocks the path will
place. The settings are in the right panel, with **Build path** pinned at its
bottom.

**Types:** **Line** (1-wide) · **Band** (adjustable-width path/wall) · **Drape**
(sags like rope, or arches) · **Smooth** (curve through every point) ·
**Curve** (pulled toward interior points). Choose **Clipboard** instead of
**Block** to repeat what you copied end to end.

**Moving points:** click one, move, click again. **Shift+click** picks several,
a double-click picks up the whole path. See [Controls](Controls).

Wheel = width, Shift+wheel = height, Ctrl+wheel = slack. When repeating the
clipboard, the wheel sets your flying speed. While you fly it does so with every tool.

**Preview colours:** green is new, orange replaces a block, and blocks that
already match are left out. **H** switches Tinted → Textured → Outline.

**After building,** the points and guides stay. Add more and press **Build path**
again to carry on, or press **New path** to start another. **Ctrl+Z** takes back
the blocks first, then the points.

**Repeating a copied piece:** copy a piece of path (**C**), pick Path and choose
**Clipboard**.

1. Hover the end of the existing path. It lights up green when your first point
   will snap to it. Click. The new path starts at that one's height.
2. Click along the route; the path runs through your points. **Guides** shows
   the edges, the direction and a cross-section every few blocks.
3. Finish near another path. The marker there says *Lines up*, or what's off,
   such as *1 too low*. **Line up** fixes both ends.
4. **Build path**. If it runs backwards, change **Facing**; the arrow on the
   clipboard card shows the direction.

With **Contents** and **Entities** on, every piece along the path brings its chests,
signs, armor stands and displays, turned the way the path runs.

## Geometry

Plots exact shapes from a few clicked points — lines, circles, spheres, domes,
cylinders and more, hollow or filled. **Keep existing** places into air only.
Points move like path points and have their own **Ctrl+Z**.

## Display

Moves, turns and resizes **block and item displays**: blocks and items that can stand
anywhere, at any angle and in any size.

1. **Click** a display to pick it. If several ride on each other, each piece is
   picked by itself.
2. Choose **Move**, **Turn** or **Size**, and pull an arrow, a ring or a knob. Pulling a
   knob resizes that side; the other side stays put.
3. Or use **−** and **＋** in the panel, which shows the exact numbers. The **Step**
   list sets how fine.

- **Make one:** press **Block** (the chosen block) or **Item** (what is in your hand),
  then click where it goes.
- **Line up with blocks** moves it to whole blocks, **Set upright** takes every turn
  away, and **Full size** makes it as large as a normal block.
- **Ctrl+D** duplicates, **Delete** deletes, the **arrow keys** and **Page Up / Down**
  move it one step. Each is one **Ctrl+Z**.
- **In Live Edit**, choose the *Display entity* mode. **Alt+scroll** picks Move, Turn,
  Tilt, Size or Stretch, and the wheel does it to the display you picked.

Text displays can be moved and turned, but their text can't be changed here. On a
server, displays need plugin 5.0 or newer.

## Measure

Click two blocks. The panel shows the distance between them, how much higher one is,
the slope, and how many blocks are in the box around them. **Select** turns that box
into a selection.

## Biome

Paints **biomes** with the same noise patterns as Paint: build a weighted biome
palette (**+ Biome** opens the chooser), pick Pattern/Size/Radius/Shape, and
click. Applied via vanilla `/fillbiome` (so you need permission for that
command — cheats on in singleplayer, operator on a server); each stroke snapshots what it replaced,
so **Ctrl+Z paints the old biomes back** while the Biome tool is active.

---

Every geometry edit is a single **undoable** operation backed by the same
tested engine. See **[[Controls]]** for keys and **[[Multiplayer (Paper)]]**
for how tools behave on a server.
