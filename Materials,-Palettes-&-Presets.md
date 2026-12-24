# Materials, Palettes & Presets

The top of the **right panel** shows the block your tools place, with your recent
ones in a row below it.

## The block picker

Click the block (or a gradient colour, or **Pick** in the tool rail) to open the
picker. **Type to search**, click a block to choose it, or click outside, **✕** or
**Esc** to close. The mouse wheel scrolls.

- **Air is the first entry** (a dashed square). Painting, filling, or
  building with **Air erases** — a brush-shaped delete, a fill-as-clear, a
  geometry-as-carve.
- **Middle-click** any block in the world to **eyedrop** it as the material,
  exact block states included.
- Blocks with **states** (which way stairs face, a log's axis…) show a list for
  each one under the material.

![Searching for stairs in the block picker](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/picker-search.webp)

## Recent materials

The row under the material holds your last ones — picked, eyedropped, or swapped —
newest first, with the active one outlined. Click any to use it again.

## Named palettes

The **Palettes** card saves **named material sets** — "sandstone set", "nether
reds", etc.

- **Save palette** stores the blocks of your **Paint** mix, or (if that's empty)
  your recent materials, under a name.
- Click a palette to **see its blocks**; click a block to use it.
- The **brush** loads the whole palette into the **Paint tool** (swap your entire
  noise mix in one click). **✕** deletes it.
- Palettes persist across restarts. There is room for 48.
- On a server with the plugin, open a palette and press **Share with the team**. What
  others share is listed under **From the team**; **＋** adds it to your own.

![The Palettes card with three saved palettes](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/palettes.webp)

![A palette that someone shared, under From the team](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/team-palettes.webp)

## Per-tool presets

**Sculpt**, **Paint**, and **Biome** each have **three preset slots** at the top
of their settings:

- Click an **empty** slot to save the current setup.
- Click a **filled** slot to load it.
- Click the **disk**, then a number, to **save over** a filled slot.

A preset captures that tool's knobs (radius, strength, shape, falloff, mode,
palette, etc.).

## Persistence

Everything above — every tool's knobs, the paint/biome palettes, the active
material and recents, your **named palettes**, and all presets — is written to
**`config/compbuildtools-settings.json`** when the editor closes and restored
next launch. A missing or corrupt file just means defaults; it never blocks
startup.
