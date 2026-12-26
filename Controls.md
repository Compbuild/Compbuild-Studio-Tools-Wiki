# Controls

All keys are rebindable in **Options → Controls → Studio Tools** (the mod has
its own dedicated category, separate from the vanilla binds). Defaults:

| Key | Action |
| --- | ------ |
| **Home** | Open/close the docked editor (**Esc** also closes) |
| **End** | Open/close the **[[Macro Editor]]** |
| **B** | Set a selection corner from the block you're looking at |
| **G** | Delete the selection (clear to air) |
| **C** | Copy the selection to the clipboard |
| **V** | Paste at the block you're looking at |
| **R** | Rotate the clipboard 90° clockwise |
| **F** | Flip (mirror) the clipboard |
| **Ctrl + Z** | Undo |
| **Ctrl + Y** | Redo |
| **H** (Path tool) | Preview style: Tinted, Textured, Outline |

**Fill** and **Replace** are **unbound by default** (R/F now rotate/flip the
clipboard) — they're on the **Edit** menu and **ACTIONS** panel, and you can
bind them to any key in Options → Controls.

**B, G, C, V, R and F act in the world only while Live Edit is on** (tap
**Alt** to step into the Studio Tools slot beside your hotbar). During ordinary
play they do nothing, so the vanilla keys they share — **F** swap offhand,
**C** save hotbar — keep working as usual, and while Live Edit is on the Studio
Tools action wins the key so you never trigger both. **Ctrl + Z / Ctrl + Y**
work everywhere. Undo history is kept **per dimension** and cleared when you
leave the world, so an undo never touches a different world.

**R** opens [[Quick Tools]] during ordinary play. While Live Edit is on it rotates
the clipboard instead.

### Typing names and searches

Text boxes (schematic name, new folder, Text tool, palette name, material
search) type exactly what your keyboard layout produces — capitals,
punctuation, accents and non-Latin scripts all work. **Ctrl + V** pastes,
**Ctrl + Backspace** deletes a word, **Delete** or **Ctrl + A** clears the
box, **Enter** confirms and **Esc** cancels. The Text tool only accepts
characters its block font can draw, so nothing you type silently disappears.

## Live Edit

Edits a selection or a display while you walk around, without opening the editor.

| Input | Action |
| --- | --- |
| Tap **Alt** | Live Edit on or off |
| **Scroll** | Moves a confirmed selection the way you look, or makes one that isn't confirmed yet larger or smaller |
| **Alt + scroll** | Choose an action from the list: Set, Walls, Replace, Delete, Stack, Copy, Paste, … |
| Hold **Shift**, then press **Alt** | Do it |
| Scroll up past the first hotbar slot, then once more | Switch between *Edit* and *Display entity* |

![Live Edit: the list of actions beside the hotbar, and a selected cottage](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/live-edit.webp)

## Inside the editor

**Ctrl + C / X / V / Z / Y** copy, cut, paste, undo and redo. **Delete**
deletes the selection (in Path/Geometry it removes the picked points). Your Studio Tools
bindings work here too — **G** deletes, **R** rotates and **F** flips the
clipboard, plus Fill/Replace if bound — and the key that opens the editor also
closes it. The **Edit** menu lists each action with the key as you've bound it.

## Moving things (editor open)

The same for path points, geometry points, selections (Select tool) and planted
clipboards:

| Input | Action |
| ----- | ------ |
| **Click**, move, **click** | Pick up, carry along the ground, drop (dragging works too) |
| **Click an arrow** | Move along that direction only |
| **Wheel** while moving | Up / down |
| **Shift** while moving | Straight line |
| **Esc** or **right-click** | Put it back |
| **Arrow keys**, **Page Up / Down** | Nudge by one block; with **Shift**, by eight |
| **Shift + click** a point | Pick several points |
| **Double-click** a point | Pick up all the points |

![The handles on a selected cottage: arrows for each direction, a ring to turn it and a check mark](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/move-handles.webp)

## Navigation (editor open)

| Input | Action |
| ----- | ------ |
| **Move mouse** | Look around (free camera) |
| **Esc** | Flying → cursor; **Esc again** closes the editor |
| **Tap Left-Alt** | Toggle look ↔ cursor |
| **W / A / S / D** | Move / strafe |
| **Space / Left-Shift** | Up / down |
| **Left-Ctrl** | Three times as fast while held |
| **Mouse wheel** while flying | **Flying speed**, with every tool (0.1× to 32×) |
| **Mouse wheel** standing still | Flying speed, or brush/path size in those tools |
| **Middle-click** | **Eyedropper** — adopt the block under the cursor (exact states) |

**Flying speed:** hold a movement key and scroll. 1× is Minecraft's normal flying
speed, 2× is where you start, and 32× crosses a map in seconds. High speeds take a
moment to build up, so a tap still moves you only a little. The speed is remembered.

**Through blocks:** in Creative mode the camera flies through walls and hills. Close
the editor inside one and you come out at the nearest place with room. In Survival,
and on servers that don't allow it, the camera slides along them instead.

There's no crosshair — the **block you're aiming at is outlined**; that's your
pointer. To click a tool or panel, release the cursor with **Esc** or **Left-Alt**.

**Chat in the editor:** new messages show at the bottom left and fade as usual.
Press **T** to scroll back or type, or **/** for a command (or whatever keys you
use for chat). **Enter** sends and **Esc** cancels; both bring you back to the
editor as you left it. Turn the messages off under **Settings → Chat**. Edit
feedback shows as a short **toast in the status bar** rather than in chat, so the
log stays clean.

## Cursor-mode clicks

| Input | Action |
| ----- | ------ |
| **Click** | Use the active tool at the outlined block |
| **Two clicks** | Make a selection box |
| **Hold and draw** (Lasso) | Select what you draw around |
| **Ctrl + click** (Selection) | Add to the selection |
| **Ctrl + right-click** (Selection) | Take away from the selection |
| **Click a display** (Display) | Pick it, then pull its arrows, rings or knobs |
| **Click a carried ghost** | **Plant** it — arrows move, ring rotates, check places |
| **Right-click a ghost** | Pick a planted ghost back up; again drops the clipboard |
| **Ctrl + wheel** (carrying a clipboard) | Lift/sink the ghost (place below surface) |

## Screen shortcuts (editor focused)

| Shortcut | Action |
| -------- | ------ |
| **Ctrl + C** | Copy the selection |
| **Ctrl + X** | Cut (copy, then clear) |
| **Ctrl + V** | Paste at the hovered block |
| **Ctrl + Z / Ctrl + Y** | Undo / redo |
| **Ctrl + D** | Duplicate the picked display |

To go many steps at once, click an edit in the **History** card.

The clipboard card's **Air**, **Entities** and **Contents** switches choose what comes
along: see [Tools](Tools#what-a-copy-takes-along).

## Wheel modifiers by tool

These apply while you stand still. While you fly, the wheel sets the flying speed.

| Tool | Wheel | Shift + wheel | Ctrl + wheel |
| ---- | ----- | ------------- | ------------ |
| Sculpt | Radius | Strength | — |
| Paint | Radius | — | Depth |
| Scatter | Size (radius) | — | — |
| Path | Width | Height | Slack |
| Path, repeating the clipboard | Flying speed | Flying speed | Flying speed |
| Biome | Radius | — | — |
| Array | Number of copies | — | — |

> **Tip:** the **Help → Controls** overlay in-game shows this same cheat-sheet
> on one card (Esc or click closes it).

![The Controls sheet inside the editor](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/controls.webp)
