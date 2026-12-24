# Schematics

The **File** menu (top bar) imports and exports builds through the
`<game>/schematics` folder.

## Import

**File → Import schematic…** opens a **thumbnail browser**:

- Every `.schem` / `.schematic` shows as a small **3-D preview** — real block
  models, rendered once into a cached texture and anti-aliased so they read
  cleanly at thumbnail size (big builds stay solid, never a sparse mesh).
- Click a file for a big preview with size, block count, and any blocks this
  game version can't map (imported as air, counted honestly).
- **Import** loads it onto the clipboard, named after the file, ready to place
  like any copy.

![The thumbnail browser with a few saved builds](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/import.webp)

### Organising in-editor

- **Create folders without leaving the game:** the **+ Folder** toolbar button
  makes and names a folder in the current directory (up to 5 levels deep);
  click a folder to enter, `..` to go up.
- **Folder icons:** each folder shows a small **pencil badge** in its corner —
  click it to pick an icon from a set of drawn pictographs (Vehicles, Trees,
  Vegetation, Houses, Buildings, Roads, Traffic, Construction, Water, Terrain,
  Furniture, Lighting, Rail, Marina, Favorites).
- **Favorites:** the **star** in a cell's corner favorites a schematic *or* a
  folder; the **Favorites** toolbar toggle shows only your favorites across the
  whole tree.

Icons and favorites are saved in `schematics/.compbuild-index.json`, so they
persist between sessions and travel with the folder.

### Shared with the team

On a server with the plugin (5.0 or newer), the **Team** button shows what everyone
has shared there, with pictures. Pick one and press **Import**. To share your own,
pick a file and press **Share with the team**, or switch that on when you save a
clipboard.

![The team library: schematics that others on the server shared](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/team-library.webp)

![Sharing a clipboard with the team while saving it](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/team-share.webp)

Only who shared a file can replace or remove it, and players with
`compbuild.library.manage`. Removing asks you to click twice. See
[Multiplayer](Multiplayer-(Paper)#building-together).

## Export

**File → Save clipboard as .schem…** asks for a **name** and writes a **Sponge
v2 `.schem`** (the widely-supported schematic format). Names can be in any
language. The dialog shows the exact file it will write, and if that name is
already taken it says **Replaces …** and the button turns into **Replace** — no
silent overwrites. Files are written to a temporary file first and swapped in,
so a crash mid-save never leaves a broken schematic behind. The clipboard card
shows the name, and its thumbnail matches what you'd paste — including the
Transform tool's pending rotation/scale.

![Naming a schematic before it is saved](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/save-schematic.webp)

## Formats & fidelity

- **`.schem`** — Sponge v1–3 read, v2 write. The primary format.
- **`.schematic`** — legacy format import, best-effort: common building blocks
  map to their modern names; anything unmappable is **skipped and reported**.
- **Blocks and their states** (facing, waterlogging, stair shape…) are kept.
  **Entities** and **what is in blocks** — chest contents, sign text, banner
  patterns, spawner settings — are **not** saved in the file: those blocks arrive
  empty. Copying and pasting in the world does take them along.

## Open the folder

**File → Open schematics folder** opens `<game>/schematics` in your OS file
browser (or prints the path to chat if it can't), handy for adding files or
folders from outside the game.
