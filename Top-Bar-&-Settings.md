# Top Bar & Settings

The top bar has five menus, plus the tool rail and status bar. The **Quick Tools**
button at its right end closes the editor and opens [[Quick Tools]]. **Macro Editor**
beside it opens the view of the [[whole world|Macro-Editor]].

## File

- **Import schematic…** — the thumbnail browser ([[Schematics]]).
- **Save clipboard…** — export the clipboard as `.schem`.
- **Open schematics folder** — open `<game>/schematics` in your OS file browser.

## Edit

The full edit set, grouped with its shortcuts:

- **Undo** / **Redo**
- **Cut** / **Copy** / **Paste**
- **Fill** / **Replace** / **Delete** — each shows the key you have bound to it
  (nothing when unbound). **Delete** always deletes the selection while the
  editor is open.
- **Clear selection** / **Drop clipboard**

![The File and Edit menus](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/menus.webp)

## Views

- **Save this view…** — remembers where you are and which way you look. Click its name
  to jump back. Every world and server has its own list.
- **Go to a builder** — on a server with the plugin, everyone who is building in this
  world. Click a name to go there.

![The Views menu with three saved views](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/views.webp)

## Settings

Editor-wide view preferences:

- **Look speed** — mouse sensitivity while flying.
- **Flying speed** — the same speed the mouse wheel sets while you fly.
- **UI scale** — panel density / crispness (1–4).
- **Gizmos** — on or off. Off hides the in-world selection/brush overlays for a
  clean screenshot. *Stroking still applies edits while hidden.*
- **Ghost preview** — on or off. Off hides the clipboard/path build previews.
- **Chat** — on or off. New chat messages show at the bottom left. Your chat key
  still opens chat when this is off.
- **Show other builders** — the boxes others are working on, with their names.
- **Share what I do** — lets the others see yours. Both show only on a server with the
  plugin.
- **Language** — the editor's interface language. **Auto** follows
  Minecraft's own language setting; the other choices pin one. Saved as soon
  as you change it. See [[Languages]].
- **Restore view defaults** — reset the above.

![The Settings menu](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/settings.webp)

On a multiplayer server the right end of the bar shows the link status:
`linked — plugin vX`, `refused — …` or `no reply …`. See [[Multiplayer (Paper)]].

> Closing the editor hides **all** in-world editor visuals (selection, clipboard
> ghost, path/geometry/slope/gradient previews). Nothing is deleted — reopening
> restores them.

## Help

- **Controls** — every key and click on one sheet (Esc or a click outside closes).
- **What does this tool do?** — explains the active tool in the right panel.
- Name, version, and the beta notice.

## The right panel & the tool rail

The **right panel** shows the block you place, the active tool's settings, what
you can do with the selection, symmetry, your last copies, your palettes and your
last edits. Click an edit under **History** to go back to it, or forward again. The tool's main
button (**Build path**, **Apply gradient**, **Confirm selection**) stays pinned at
the bottom. The **?** next to the tool's name explains it, and Sculpt, Paint and
Biome have three **preset slots** ([[Materials, Palettes & Presets]]). Click a
card's title to fold it away. The **Inspect** tab shows what's under the cursor,
in the selection and in the clipboard.

![The History card: click an edit to go back to it](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/history.webp)

The **rail** keeps every tool visible at any resolution. **Drag its title** to
move it; **drag its right edge** for icons only, icons with names, or large icons.

**Drag the left edge of the right panel** to make it wider or narrower.

The **status bar** says what the mouse wheel and main keys do with the active
tool, and reports what just happened. **Look around** hands the mouse back to the
camera, as Alt does.
