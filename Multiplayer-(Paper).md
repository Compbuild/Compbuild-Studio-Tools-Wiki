# Multiplayer (Paper)

Compbuild Studio Tools edits multiplayer worlds through a **server companion
plugin** for Paper. The client mod computes each edit from what you can
see; the plugin **validates** it (permission + size), **applies** it with full
server authority in per-tick batches, and keeps your **undo/redo history on the
server**. Everyone nearby sees the result immediately — other players don't need
anything installed.

## Setup

1. Get both jars (built together; see [[Installation]]):
   - `compbuild-studio-tools-<version>.jar` — the **client mod** (players).
   - `compbuild-studio-tools-paper-<version>.jar` — the **plugin** (server).
2. Put the **plugin** jar in the server's `plugins/` folder and restart.
3. Grant editors the **`compbuild.edit`** permission (default: **op**). Any
   permissions plugin works:
   `/lp user <name> permission set compbuild.edit true`
4. Join with the **client mod** installed. Chat shows
   **"Server link active (plugin vX): edits apply through the server…"** — the
   handshake succeeded, and every tool now works.

Without the plugin (or the permission), world-editing tools decline with a
message saying why. **Copy and schematic export still work anywhere** — they
only read your view of the world.

## How it works

- On join the client greets the plugin on the `compbuild:edit1` channel; the
  plugin replies with your permission and the server's edit-size limit.
- Every tool computes its change list exactly as in singleplayer, then ships
  compact palette-compressed chunks instead of applying locally. The server
  re-reads each block's previous state as it applies, so its undo history is
  exact.
- Large edits apply spread across ticks (`blocks-per-tick`) so the server never
  stalls; you get a progress overlay and an honest changed-block count.
- **Ctrl+Z / Ctrl+Y** and clicks in the history list send undo/redo requests; the server replays *your*
  per-player history.

## Region protection (WorldGuard)

With **WorldGuard** installed and `respect-regions` on (default), edits honour
region build permissions: a player who can't build in a region (and lacks
WorldGuard bypass — ops and `worldguard.region.bypass.*` do) has the protected
blocks **skipped and counted** (`"…128 blocks skipped (protected regions)."`).
This makes the plugin safe to grant on servers that use regions.

- No WorldGuard → nothing to enforce; the permission node is the gate.
- WorldGuard + `respect-regions: false` → protection ignored (trusted editors
  only).
- Undo/redo of your own edits is **not** re-gated, so a later region change
  can't strand your undo.

## Configuration (`plugins/CompbuildStudioTools/config.yml`)

| Key | Default | Meaning |
| --- | ------- | ------- |
| `max-blocks-per-edit` | 1000000 | Hard per-edit ceiling; larger edits are rejected before any change. |
| `blocks-per-tick` | 6000 | Apply rate; lower = smoother TPS/client FPS during edits (slower to finish), higher = faster but burstier. |
| `history-max-entries` | 100 | Per-player undo depth. |
| `history-max-mb` | 256 | Per-player history memory cap. |
| `edit-timeout-ticks` | 600 | Discard half-uploaded edits after this long. |
| `respect-regions` | true | Honour WorldGuard region build permissions. |
| `camera-through-blocks` | true | Let the editor's camera fly through blocks and at full speed, for players in Creative with `compbuild.edit` while their editor is open. Off: it slides along walls. Other plugins still see and can refuse every move. |

### What copying takes along

| Key under `copying` | Default | Meaning |
| --- | ------- | ------- |
| `block-contents` | true | Chest contents, sign text, banners and so on. This also copies items. |
| `max-entities` | 500 | The most entities in one copy (up to 10000). 0 turns copying entities off. |

WorldGuard is asked where a copy is made and again where it is pasted. Command
blocks, structure blocks and jigsaws arrive empty for players who may not use
command blocks.

### Building together

| Key | Default | Meaning |
| --- | ------- | ------- |
| `edit-displays` | true | Moving, turning, resizing, making and deleting block and item displays, with `compbuild.edit`. |
| `jump-to-views` | true | Lets players in Creative or Spectator mode with `compbuild.edit` jump to views they saved, or to another builder. This moves them there at once. |
| `show-builders` | true | Shows builders the boxes that others are selecting or pasting, with their names. |
| `shared-library.enabled` | true | Schematics and palettes that everyone shares. |
| `shared-library.max-file-kb` | 2048 | The largest file (1 to 32768). |
| `shared-library.max-total-mb` | 256 | How much all of them may take together. |

**Other builders.** Only players with `compbuild.edit` see and are seen, only in the same
world, and only while their editor is open or Live Edit is on. Players that another
plugin hides stay hidden. Anyone can switch it off for themselves under Settings.
Clicking a name in the **Views** menu takes you there.

![Another builder's selection, with their name on it](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/builders.webp)

![The Views menu lists the other builders](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/team-views.webp)

**The library** is in `plugins/CompbuildStudioTools/library/`: `schematics/` holds
`.schem` files, `palettes/` text files with one block on each line. You can put files
there by hand; they show up the next time someone opens the library. `index.txt` says
who shared what.

![The team library in the import window](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/team-library.webp)

| Permission | Allows |
| --- | --- |
| `compbuild.library.read` | Seeing and using them. Part of `compbuild.edit`. |
| `compbuild.library.write` | Sharing, and replacing or removing one's own. Part of `compbuild.edit`. |
| `compbuild.library.manage` | Replacing or removing anyone's. Operators have it. |

To let someone use the library without adding to it, set
`compbuild.library.write` to `false` for them.

**Displays** are checked like blocks: the server looks at distance, the world's edge and
WorldGuard, both where a display is and where it goes.

### Quick Tools

Permission: **`compbuild.quick`** (part of `compbuild.edit`, default **op**). Give
only this node to builders who should have the small helpers but not the editor.

| Key under `quick-tools` | Default | Meaning |
| --- | ------- | ------- |
| `enabled` | true | Quick Tools on this server at all. |
| `require-creative` | true | Only in Creative mode. Off means free blocks in any mode. |
| `max-reach` | 32 | Farthest that Extended Reach and Air Place go (5–64). |
| `max-mirror-distance` | 128 | Farthest a mirrored block may be from the player. |
| `max-flight-speed` | 8 | Highest flying speed, in times the normal one (1–10). |
| `blocks-per-second` | 600 | How many blocks one player may change each second. |
| `max-frozen-blocks` | 100000 | How many blocks per world may be frozen. |
| `notify-other-plugins` | true | Fires the normal place and break events, so protection and logging plugins see every block and can refuse it. |
| `disabled-tools` | `[]` | Tools nobody may use, for example `[free-place, reach]`. |

The server decides about every single block: permission, game mode, distance,
speed, world border, loaded chunks, WorldGuard and other plugins. Refused blocks
are put right on the player's screen at once. Frozen blocks are kept in
`plugins/CompbuildStudioTools/frozen/` and survive restarts.

### Macro Editor

Players with **`compbuild.macro`** can look at the server's worlds from above and plan.
Building needs **`compbuild.macro.build`** as well. Both are given to operators by
default, and neither comes with `compbuild.edit`: seeing whole worlds is more than some
servers want to allow.

| Key under `macro-editor` | Default | Meaning |
| --- | ------- | ------- |
| `enabled` | true | The Macro Editor on this server at all. |
| `building` | true | Off lets everyone look and plan, but nobody build. |
| `other-worlds` | true | Look at worlds other than the one the player is in. |
| `hidden-worlds` | `[]` | Worlds that nobody sees, by name or key. |
| `areas` | `{}` | The only part of a world that is shown and may be changed: `world: [west, north, east, south]`. |
| `max-columns` | 1000000 | The largest build, in columns of land (1000 × 1000). 0 is no limit. |
| `max-blocks` | 10000000 | The largest build, in changed blocks. 0 is no limit. |
| `blocks-per-tick`, `ms-per-tick` | 20000, 12 | How much is built each tick, whichever is reached first. Goes down by itself when the server is short of time. |
| `threads` | 2 | Threads that read the world's files. |
| `kb-per-second` | 4096 | The most that is sent to one player. |
| `max-upload-mb` | 64 | The largest design a player may send. |
| `keep-builds`, `keep-mb` | 30, 2048 | How many builds can be undone, and the disk space they may take. |
| `log-builds` | true | Who built and undid what, in the server's log. |

**What the server does itself.** The mod sends the design, never blocks. The server works
the blocks out from its own world and checks permission, size, areas and WorldGuard. Land
in regions where the player may not build stays as it is, and the player is told how
much. Land that was never generated is neither shown nor built on.

**Taking things back.** Everyone can undo their own builds under *Builds*, also after a
restart. With `compbuild.macro.manage` you can do that for everyone, also from the
console:

| Command | |
| --- | --- |
| `/compbuildmacro list` | The last builds with number, player, size and state |
| `/compbuildmacro stop [number]` | Stops one that is running |
| `/compbuildmacro undo [number]` | Puts back what was there. Blocks somebody changed since then stay and are counted |
| `/compbuildmacro redo [number]` | Builds it again |
| `/compbuildmacro resume [number]` | Finishes one that was interrupted, for example by a crash |

Data is kept in `plugins/CompbuildStudioTools/macro/`. Back up your worlds before anyone
builds whole landscapes: undo is made with care, but it is no backup.

## Troubleshooting the handshake

If tools say the plugin isn't detected even though it's installed, walk the
chain — each side leaves a breadcrumb:

1. **Editor → Settings → "Server:" row.** `linked — plugin vX` = success.
   `no reply after N hellos` = greetings went out, nothing came back (continue).
   `disabled …` = the client's networking failed to start (see the client log
   for `Compbuild net`).
2. **Server console at startup** must show
   `Compbuild Studio Tools server companion enabled (protocol v1…)`. If not, the
   plugin didn't load — check for errors above it, and that the **plugin** jar
   (not the client jar) is in `plugins/`.
3. **Server console on join** should show
   `Compbuild handshake from <name>… : permitted`. If it does but the client
   still reports no reply, look for a warning that the player hasn't announced
   the channel.
4. If the handshake line never appears, a **proxy** (Velocity/BungeeCord) may be
   filtering the `compbuild:edit1` and `compbuild:macro1` channels — allow them, or connect directly.
5. Make sure you're on the **current client jar** — a stale jar is the most
   common cause. The decline message and the Settings "Server:" row both change
   wording between versions.

## Honest limitations

- **Contents and entities stay on the server** — a copy made on another server, or
  a `.schem` file, brings only blocks.
- **The Biome tool** uses vanilla `/fillbiome`, so it needs vanilla command
  permission (op) independent of the plugin.
- **History is per-session** — leaving the server clears your server-side undo.
  Each entry remembers its world, so undo replays where the edit happened.
- **Loaded chunks only** — blocks in unloaded chunks or outside the world
  border are skipped and counted in the result (move closer and retry).
- **Exact placement** — on a server, fences/walls/panes at the edge of an
  edit re-connect to the surrounding blocks the next time a neighbour changes
  (singleplayer re-connects them immediately).
- **Fabric multiplayer servers** aren't covered by a companion yet — the
  protocol is platform-neutral, so a Fabric server module could follow.

See also **[[FAQ]]** for mod/plugin version compatibility.
