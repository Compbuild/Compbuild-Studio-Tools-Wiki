# Macro Editor

Shape whole landscapes, forests, roads and towns from above, in the world you play in.
Raise a mountain, run a river past your village, plant a forest around it, then put it
all into the world with one click. If you don't like it, take it back.

Press **End**, or click **Macro Editor** at the top right of the editor. It works in your
own worlds, and on servers with the Compbuild plugin if you are allowed to use it.

> **Make a backup first.** Everything can be taken back, but this changes a lot of
> blocks at once, and it is still a beta.

![The Macro Editor: tools and their settings on the left, the land in the middle with a new river, layers on the right](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/macro-editor.webp)

## How it works

1. **You see your world.** All of it that was ever generated, with its buildings, trees
   and water. Looking around never generates new land.
2. **You design.** Everything you do goes onto layers. The world stays as it is, and
   other players see nothing. Undo as much as you like.
3. **You build.** Click **Build**, read what will change, and click again. The blocks go
   in a little at a time. You can keep looking around, or stop it.
4. **You can take it back** under **Builds** on the right, even days later. Whatever
   somebody has changed there in the meantime stays.

Your design is saved by itself, for every world and dimension.

![Before building, it counts the blocks and shows what stays protected](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/macro-build.webp)

## Your first hill, in a minute

1. Press **End**. Hold the **right button** to look around, scroll to get closer.
2. Choose **Sculpt** and drag across the land. **Ctrl** lowers, **Shift** smooths.
3. Choose **Materials**, pick *Natural slopes* and paint: rock on the steep parts, grass
   on the rest.
4. Choose **Plants**, pick a forest and paint that too.
5. Press **C** to compare with the world as it is. Drag the line across.
6. Click **Build**.

## Getting around

| Do this | To |
| --- | --- |
| Hold right-click | Look around |
| Hold the middle button, or **Space** | Move the view |
| Wheel | Get closer or further, towards the mouse |
| Your movement keys | Fly |
| **V** | Look from above, and back |
| **F** | Go to the selection, or where the mouse is |
| **P** | Go back to where you stand |
| **C** | Compare with the world |
| **G**, **L** | Grid, height lines |
| **Tab** | Hide the panels |
| **F1** | See all keys |

The **Map** tab shows the whole world: click to go there. **View** has coordinates, other
dimensions, saved places, and *Quality and speed* if it doesn't run smoothly.

![A whole world seen from far away: snow, mountains, forests and rivers](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/macro-world.webp)

## Tools

The number keys choose them. Hold **Ctrl** for the opposite, and **Alt** and click to take
what is already there: a height, a material, a tree. **Ctrl** and the wheel change the size.

### Move

Click **anything that stands there**: a tree, a house, a street lamp, whoever built it.
Drag it somewhere else, turn it with **R**, replace it or take it away. The ground closes
behind it. Houses take their chests and signs along.

**Look through the view** lists everything in sight by kind. Turn all the oaks into birches, or
clear every dead tree, in two clicks. **Keep** puts a thing into your library.

![Move: a house in the forest is picked, and everything that stands here is listed by kind](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/macro-things.webp)

> It goes by shape and blocks, so sometimes it is wrong. Look at the outline before you
> build. Item frames, paintings and armor stands don't come along.

### Sculpt

Raise, lower, smooth, flatten, terraces, roughen, sharpen, fill hollows, slide, rain,
cliffs, plateaus, valleys, coasts and blending. *Old land* brings the ground back as it
is in the world. *Even slope* makes a ramp between two points.

### Landforms

Set down a mountain, a crater, a canyon and more with one click, or use a picture of your
own: white is high, black is low. **Heightmap** turns a whole picture into land, 8 or 16
bits. *Design → Export heights* does the reverse.

### Materials, biomes, water

- **Materials** know where they are: stone on slopes, snow on top, sand at the water.
  Change any of them, or make your own and keep it for other designs.
- **Biomes** are painted, or assigned by height and slope. Their edges follow Minecraft's
  4-block steps.
- **Water**: press in a hollow and drag up to fill it. Rivers go from click to click and
  always run downhill. If a lake would run over, you are told instead.

![Materials: natural slopes painted onto a new mountain](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/macro-materials.webp)

### Plants and objects

Paint forests, meadows and rocks that keep off roads and buildings. **Objects** sets down
single ones or scatters them. Drop `.schem` files onto the window, or use what you copied
in the editor.

### Roads

Click point after point. Roads cut into hills, bridge valleys, go through mountains, meet
at crossings and bring pavements and lamps. There are also railways, walls, dikes and
hedges. Click the pencil to change the cross-section.

![Roads: a street that crosses a valley on a bridge, drawn before it is built](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/macro-roads.webp)

![The same street and its bridge in the game, after building](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/macro-built.webp)

### Zones and plots

Mark what an area is for, divide the land along a road into plots, and put a building on
every plot, facing the road.

### Select, Protect, Measure

- With a **selection**, tools stay inside it, and *Change the land* works on all of it.
- **Protect** shows in blue what will be kept. What was built by hand is recognised by
  itself, but not always completely: **look before you build**, and mark what is missing.
- **Measure** gives distances, areas and height profiles.

## Only where

Every brush can be told where to work: only on steep ground, only above a height, only in
one biome, away from buildings, in random patches. Combine as many as you like.

## Layers

Hide, lock, group, copy or weaken a layer at any time. Click one to see its settings.
Roads and trees sit on the land as it is now: raise it later, and they come along.

## On servers

You need `compbuild.macro` to look and plan, and `compbuild.macro.build` to build. If the
top bar says **Look only**, point at it to read why. Regions where you may not build stay
as they are. See [[Multiplayer (Paper)]] for limits and settings.

On a server without the plugin you can look at the land around you and plan, but not
build.

## Good to know

- **Big things take a moment.** A million blocks take around ten seconds in your own
  world, longer on a busy server.
- **Files** go into `config/compbuildtools/macro/`: `objects`, `brushes` and `heightmaps`.
- **Didn't look right?** *Builds → Take it back* also opens the design again, so you can
  change it and build once more. If you have started another one, it is under
  *Earlier versions*.
