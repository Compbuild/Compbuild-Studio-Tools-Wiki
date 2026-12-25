# FAQ

### Which Minecraft version does it need?

**26.3 (Java Edition)** on **Fabric**, with Fabric API and Java 25. Other
versions aren't supported.

### Can I keep my things from the 1.21.11 version?

Yes. Settings, presets, palettes, pinned copies and schematics carry over, and so do
blocks you kept from updating with [[Quick Tools|Quick-Tools]]. Make a backup of your
world before you open it in a newer Minecraft: that step can't be undone.

### Does it work in singleplayer?

Yes, out of the box. Multiplayer needs the **Paper plugin** — see
[[Multiplayer (Paper)]].

### If my mod is newer than the plugin (or vice-versa), does it still work?

It depends on the **protocol version**, not the release version. Both jars are
built from the same shared protocol code, which carries a `PROTOCOL_VERSION`
(currently **1**).

- **Same protocol version → it just works**, even if the display versions
  differ. Most updates (new tools, UI, fixes) don't change the wire format, so
  the protocol stays 1 and mixed nearby versions interoperate. You don't have to
  update both in lockstep. New server features do need both sides: displays, seeing
  other builders and the shared library work once the mod **and** the plugin are 5.0
  or newer.
- **Different protocol version → cleanly refused, not broken.** A newer mod
  against an older plugin gets an explicit handshake refusal in chat
  (*"Protocol mismatch (client v2, server v1) — update the mod or the
  plugin."*) and nothing is applied. It **fails safe**.

Check **Settings → the "Server:" row** to see the current link state. Update
both when release notes mention a protocol bump.

### Do other players need the mod to see my edits?

No. The server applies edits with authority and vanilla broadcasts the changes,
so everyone sees them. Only the **editor** needs the client mod (and the
`compbuild.edit` permission).

### Can others see what I'm building before I place it?

On a server with the plugin, others who may edit see a box around your selection or
paste, with your name. Switch off **Settings → Share what I do** to hide it. Players
without the mod never see it.

### Is it safe on a server with regions/claims?

With **WorldGuard** installed it respects region build permissions (blocks you
can't build are skipped and counted). Without a protection plugin, the
`compbuild.edit` permission is the only gate — grant it accordingly. See
[[Multiplayer (Paper)]].

### It says "networking failed to start" / "no plugin detected". What now?

Almost always a **stale client jar** or a plugin that didn't load. Follow the
**Troubleshooting the handshake** steps in [[Multiplayer (Paper)]] — the
in-game messages name the exact failing step.

### A Quick Tool is on, but nothing happens. Why?

Hold the pointer over the tool in the panel (**R**), it says so there. The usual
reasons:

- You aren't in Creative mode. The tools rest until you are.
- The server has no Compbuild plugin, an older one, or you lack the permission
  `compbuild.quick`. See [[Quick Tools]].
- Its icon beside the hotbar is dimmed: it waits for another tool, such as
  *Swap*.

### Can I edit with Air?

Yes — **Air** is the first entry in the material picker. Painting, filling, or
building with Air **erases**. See [[Materials, Palettes & Presets]].

### Are my settings saved?

Yes. Every tool's knobs, palettes, the material and recents, named palettes, and
presets are saved to `config/compbuildtools-settings.json` and restored next
launch. Saved views and pinned copies are kept in files next to it.

### Is Studio Tools free?

Yes.

Studio Tools is free to use for personal and commercial Minecraft projects,
including public servers, commissions, content creation, and professional
builds.

There are no commercial licensing fees required to use Studio Tools.

See the repository's LICENSE file for details about permitted use and
redistribution.

### How do I report a bug?

Open an issue on the [repository](https://github.com/c0mputerrr/compbuildtools).
Include your Minecraft/mod versions, whether it's singleplayer or a Paper
server, and any relevant chat/console lines (on a server, the "Server:" text at
the right end of the top bar helps too).
