# Quick Tools

Small helpers for building by hand. You stay in the normal game: no editor, no
selection, just your hotbar and mouse. Press **R** to open the panel, or the
**Quick Tools** button at the top right of the editor. **Manual Editor** in the
panel takes you back.

Quick Tools work in **Creative mode**, in your own worlds and on servers with the
Compbuild plugin. On other servers *Rapid Place*, *Rapid Break*, *Flight* and
*Smart Pick* still work, because they only do what a player could do by hand. Flight
stops at four times the normal speed there.

## The panel

- **Click** a tool to switch it on or off. Several can be on at once.
- **Right-click** a tool, or click its arrow, for its settings. Pointing at a tool
  is enough to read what it does.
- The **mouse wheel** over a tool changes its speed or distance.
- **Tap R** and the panel stays open. **Hold R** and it closes when you let go.
- **Turn all off** switches everything off. Press it again to get the same tools
  back.
- **Shortcut** at the bottom of the settings gives a tool a key of its own. You
  can also set these under **Options → Controls → Studio Tools: Quick Tools**.

The icons beside your hotbar show what is on. A dimmed icon means that tool is
waiting for another one. Your tools and settings are remembered.

![The Quick Tools panel: sixteen tools on the left, the settings of one on the right](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/quick-tools.webp)

## The tools

### Building

| Tool | What it does |
| --- | --- |
| **Rapid Place** | Hold right-click to place quickly. Sweep across a surface to cover it. |
| **Rapid Break** | Hold left-click to remove blocks quickly. Sweeping only takes the layer you started on; rest on one spot to dig deeper. |
| **Air Place** | Place a block in empty air. |
| **Free Place** | Place blocks where they normally can't go, such as a torch on leaves. They stay there. |
| **Surface** | Keep what you build on one flat plane or in one straight line. *Auto* follows the side of the block you click, or the way you drag. |
| **Mirror** | Repeats everything you build and break on the other side, across X, Y, Z or all of them. Stairs, doors and signs are turned the right way round. |
| **Precision** | Point at an edge of a block's face to choose which way the new block looks. |
| **Lock State** | The next blocks keep the shape and direction of the last one. |
| **Randomize** | Each block comes from a mix: your hotbar, or blocks you choose with a share for each. |
| **Freeze Updates** | Blocks you place stay exactly as they are. Sand doesn't fall, fences don't connect, flowers don't pop off. *Let blocks update again* undoes this around you. |

![Mirror: what you place is repeated on the other side of the orange plane](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/quick-mirror.webp)

![Surface: the plane that keeps a row of blocks flat against a wall](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/quick-surface.webp)

![Precision: pointing at the lower edge of a face makes the piston look down](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/quick-precision.webp)

### Right-click

Only one of these can be on at a time, since they all use right-click.

| Tool | What it does |
| --- | --- |
| **Swap** | Right-click a block to replace it with the one in your hand. Stairs stay stairs that face the same way. Chests and the like still open; sneak to swap them. |
| **Rotate** | Right-click to turn a block. With **Ctrl** it flips upside down. |
| **Block States** | Left-click picks what to change, right-click changes it. **Ctrl** goes backwards. |

![Block States: a list of what can be changed about a stair](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/quick-block-states.webp)

### Player

| Tool | What it does |
| --- | --- |
| **Flight** | Fly up to ten times as fast. *Stop at once* ends the drifting. |
| **Extended Reach** | Build and break from up to 64 blocks away. |
| **Smart Pick** | Picking a block (middle-click) also copies its shape, direction and contents. |

## Undo

**Ctrl+Z** and **Ctrl+Y** work while you play. One held click is one step, with
everything it changed: both sides of a mirror, both halves of a door, and
anything that popped off because of it. The panel has undo and redo buttons too.

## When two tools don't fit together

Switching on a tool that can't work beside another one switches the other one
off and says why: the three right-click tools, and *Precision* with *Lock State*,
since both choose which way blocks look. A few tools only wait: with *Swap* on, *Air Place* has nothing
to do, so it rests until you switch *Swap* off.

## On a server

The server checks every block. You need the permission `compbuild.quick`, which
is part of `compbuild.edit`. Protected regions, the world border and the server's
limits on speed and distance all apply. If a block isn't allowed, it is put back
on your screen right away. See [[Multiplayer (Paper)]] for the settings.
