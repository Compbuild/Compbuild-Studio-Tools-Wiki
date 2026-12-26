# Compbuild Studio Tools

An original, in-game **CAD-style world editor** for **Minecraft Java 26.3
(Fabric)** — a docked editor with a tool rail, live previews, reversible
history, and a clean monochrome/orange UI. Build fast in singleplayer, or on a
Paper server with the companion plugin.

> **5.2.0-beta, for Minecraft 26.3 — expect bugs, and more tools and fixes are still coming.**

**New in 5.2:** the **[Macro Editor](<Macro-Editor.md>)**, for whole landscapes, forests, roads and towns.

**New in 5.0:** [connected, lasso and combined selections](<Tools.md#more-than-a-box>),
[your last copies](<Tools.md#your-last-copies>), [symmetry](<Tools.md#symmetry>),
[displays](<Tools.md#display>), [measuring](<Tools.md#measure>),
[saved views](<Top-Bar-&-Settings.md#views>), a history you can click, and
[building together](<Multiplayer-(Paper).md#building-together>) on servers.

![The editor above a village: tools on the left, a selected cottage in the world, settings on the right](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/editor.webp)

---

## What it does

- **Selections & block ops** — select a box, everything connected to a block, or what
  you draw around; then fill, delete, replace, copy, cut and paste, all undoable.
- **Clipboard** — takes chest contents, signs and entities along, and keeps your last
  ten copies.
- **Symmetry** — build one side, and the other sides follow.
- **Displays** — move, turn and resize block and item displays by hand.
- **Terrain sculpting** — twelve brush moves (Raise, Smooth, Cliff, …) that
  reuse the terrain's own materials, plus a two-point **Slope** you paint.
- **Painting** — re-skin surfaces or fill volumes with a single material,
  a weighted **noise palette**, or a **gradient**.
- **Scatter** — paint trees, rocks, foliage and props across terrain with a
  weighted palette, density, spacing, clump blobs, masks, and a live preview.
- **Paths** — flat paths, walls, drapes, smooth curves, and clipboard **stamps**
  along clicked points, with a live textured preview.
- **Geometry** — surfaces and solids stretched between points you click.
- **Shape** and **Text** — domes, spheres, cones, pyramids and more at any size, and
  letters made of blocks.
- **Transform** — rotate a clipboard to *any* angle, scale per axis, mirror,
  grid-snap, and place a textured ghost.
- **Biomes** — paint biomes with the same noise patterns, undoably.
- **Schematics** — import/export `.schem` / `.schematic` through a 3-D
  thumbnail browser with in-editor folders, icons, and favorites.
- **Macro Editor** — see your whole world from above and shape it: mountains, rivers,
  forests, roads, plots. Moves and replaces trees and houses that already stand there.
- **Quick Tools** — sixteen small helpers for building by hand: fast placing and
  breaking, mirroring, air and free placement, rotating, swapping, faster flight
  and more. No editor needed.
- **Materials** — searchable picker (Air included), recent materials, and
  **named palettes** you save and reuse.
- **Multiplayer** — a **Paper server plugin** applies edits with authority,
  server-side undo, permissions, and optional **WorldGuard** region respect. See where
  your teammates are building, and share schematics and palettes with them.

---

## Start here

- **[Installation](<Installation.md>)** — get the mod (and, for servers, the plugin) running.
- **[Getting Started](<Getting-Started.md>)** — open the editor and make your first edit.
- **[Controls](<Controls.md>)** — every key and click.
- **[Quick Tools](<Quick-Tools.md>)** — helpers for building by hand, without the editor.
- **[Macro Editor](<Macro-Editor.md>)** — whole landscapes at once.
- **[Tools](<Tools.md>)** — the full tool reference.
- **[Materials, Palettes & Presets](<Materials,-Palettes-&-Presets.md>)** — materials, Air, recents, palettes, presets.
- **[Schematics](<Schematics.md>)** — import/export builds.
- **[Multiplayer (Paper)](<Multiplayer-(Paper).md>)** — server setup, WorldGuard, config, troubleshooting.
- **[Top Bar & Settings](<Top-Bar-&-Settings.md>)** — the File/Edit/Views/Settings/Help menus.
- **[FAQ](<FAQ.md>)** — common questions.

---

## Requirements

| | |
| --- | --- |
| Minecraft | 26.3 (Java Edition) |
| Loader | Fabric Loader ≥ 0.20.1 + Fabric API for 26.3 |
| Java | 25+ (comes with the Minecraft launcher) |
| Server (optional) | Paper 26.3 for multiplayer |
