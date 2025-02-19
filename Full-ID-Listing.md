Many websites over the years have claimed to have a full Minecraft ID List. While, in practice, this is true, none that commonly crop up on Google have documented all 16 Metadata values.

The following table aims to cover all blocks and how they appear/act on a Notchian Beta 1.7.3 client.

The `P` section is used to signify if this Block can, in any way (except for glitches), be created in the world by the player.

The `W` section is the same, though it covers if the vanilla world generator can generate the specified block.
(The `W` section will definitely need to be revised in the future, as its based on my own intuition, and not any real data.)

A block without further notes is assumed to be:
- non-solid
- not biome colored
- has no direction

Entries marked with `❓` currently have an unknown purpose, if any.

# Blocks
*Note: The name refers to the Inventory name given by a Notchian Beta 1.7.3 Client.*

*Note #2: The texture refers to the name of the associated Block in a modern version of Minecraft, since that's more useful than simply repeating the name.*

| ID     | Name               | Appearance              | Solid | Notes                                                            | P   | W   |
| ------ | ------------------ | ----------------------- | ----- | ---------------------------------------------------------------- | --- | --- |
| 0      | Air                | (Invisible)             |       | This is air.                                                     | ❌   |     |
| 1      | Stone              | Stone                   | ✅     |                                                                  |     |     |
| 2      | Grass              | Grass                   | ✅     | biome colored                                                    |     |     |
| 3      | Dirt               | Dirt                    | ✅     |                                                                  |     |     |
| 4      | Cobblestone        | Cobblestone             | ✅     |                                                                  |     |     |
| 5      | Wooden Planks      | Wooden Planks           | ✅     |                                                                  |     | ❌   |
| 6:0    | Sapling            | Oak Sapling             |       |                                                                  |     | ❌   |
| 6:1    | "                  | Spruce Sapling          |       |                                                                  |     | ❌   |
| 6:2    | "                  | Birch Sapling           |       |                                                                  |     | ❌   |
| 6:3    | "                  | Oak Sapling             |       | shows up as an oak sapling as well                               | ❌   | ❌   |
| 6:4+   | "                  | (Repeats)               |       | Repeats the appearance of 6:0-6:3, upper 2-bits are used for age | ❌   | ❌   |
| 7      | Bedrock            | Bedrock                 | ✅     |                                                                  | ❌   |     |
| 8:0+   | Water              | Flowing Water           |       | liquid, variable height                                          | ❌   | ❌   |
| 9:0+   | "                  | Still Water             |       | liquid, variable height                                          | ❌   |     |
| 10:0+  | Lava               | Flowing Water           |       | liquid, variable height                                          | ❌   | ❌   |
| 11:0+  | "                  | Still Water             |       | liquid, variable height                                          | ❌   |     |
| 12     | Sand               | Sand                    | ✅     |                                                                  |     |     |
| 13     | Gravel             | Gravel                  | ✅     |                                                                  |     |     |
| 14     | Gold Ore           | Gold Ore                | ✅     |                                                                  |     |     |
| 15     | Iron Ore           | Iron Ore                | ✅     |                                                                  |     |     |
| 16     | Coal Ore           | Coal Ore                | ✅     |                                                                  |     |     |
| 17:0   | Wood               | Oak Log                 | ✅     |                                                                  |     |     |
| 17:1   | "                  | Spruce Log              | ✅     |                                                                  |     |     |
| 17:2   | "                  | Birch Log               | ✅     |                                                                  |     |     |
| 17:3+  | "                  | Oak Log (\*)            | ✅     | shows up as oak log                                              | ❌   | ❌   |
| 18:0   | Leaves             | Oak Leaves              | ✅     | biome colored                                                    |     |     |
| 18:1   | "                  | Spruce Leaves           | ✅     |                                                                  |     |     |
| 18:2   | "                  | Birch Leaves            | ✅     |                                                                  |     |     |
| 18:3   | "                  | Oak Leaves              | ✅     | spruce-leaves colored                                            |     |     |
| 18:4+  | "                  | (Repeats)               | ✅     | Repeats the appeareance of 18:0-18:3                             | ❌   | ❌   |
| 19     | Sponge             | Sponge                  | ✅     |                                                                  | ❌   | ❌   |
| 20     | Glass              | Glass                   | ✅     |                                                                  |     | ❌   |
| 21     | Lapis Lazuli Ore   | Lapis Lazuli Ore        | ✅     |                                                                  |     |     |
| 22     | Lapis Lazuli Block | Lapis Lazuli Block      | ✅     |                                                                  |     | ❌   |
| 23:0   | Dispenser          | Dispenser               | ✅     | no direction                                                     | ❌   | ❌   |
| 23:1   | "                  | "                       | ✅     | no direction                                                     | ❌   | ❌   |
| 23:2   | "                  | "                       | ✅     | -Z                                                               |     | ❌   |
| 23:4   | "                  | "                       | ✅     | +Z                                                               |     | ❌   |
| 23:5   | "                  | "                       | ✅     | -X                                                               |     | ❌   |
| 23:6   | "                  | "                       | ✅     | +X                                                               |     | ❌   |
| 23:7+  | "                  | "                       | ✅     | no direction                                                     | ❌   | ❌   |
| 24     | Sandstone          | Sandstone               | ✅     |                                                                  |     |     |
| 25     | Note Block         | Note Block              | ✅     |                                                                  |     | ❌   |
| 26:0   | Bed                | Bed                     | ✅     | foot, -Z                                                         |     | ❌   |
| 26:1   | "                  | "                       | ✅     | foot, +X                                                         |     | ❌   |
| 26:2   | "                  | "                       | ✅     | foot, +Z                                                         |     | ❌   |
| 26:3   | "                  | "                       | ✅     | foot, -X                                                         |     | ❌   |
| 26:4+  | "                  | " (\*)                  | ✅     | Repeats the appeareance of 26:0-26:3                             |     | ❌   |
| 26:8   | "                  | "                       | ✅     | head, -Z                                                         | ❓   | ❌   |
| 26:9   | "                  | "                       | ✅     | head, +X                                                         | ❓   | ❌   |
| 26:10  | "                  | "                       | ✅     | head, +Z                                                         | ❓   | ❌   |
| 26:11  | "                  | "                       | ✅     | head, -X                                                         | ❓   | ❌   |
| 26:12+ | "                  | " (\*)                  | ✅     | Repeats the appeareance of 26:8-26:11                            | ❓   | ❌   |
| 27:0   | Powered Rail       | Powered Rail            |       | Z-aligned                                                        |     | ❌   |
| 27:1   | "                  | "                       |       | X-aligned                                                        |     | ❌   |
| 27:2   | "                  | "                       |       | going up towards +X                                              |     | ❌   |
| 27:3   | "                  | "                       |       | going up towards -X                                              |     | ❌   |
| 27:4   | "                  | "                       |       | going up towards -Z                                              |     | ❌   |
| 27:5   | "                  | "                       |       | going up towards +Z                                              |     | ❌   |
| 27:6   | "                  | "                       |       | Z-aligned                                                        | ❓   | ❌   |
| 27:7   | "                  | "                       |       | X-aligned                                                        | ❓   | ❌   |
| 27:8+  | "                  | " (Powered)             |       | Repeats 27:0-27:7 but powered                                    |     | ❌   |
| 28:0+  | Detector Rail      | Detector Rail           |       | Same as 27:0-27:7 but Detector Rail                              |     | ❌   |
| 29:0   | Sticky Piston      | Sticky Piston           | ✅     | retracted, -Y                                                    |     | ❌   |
| 29:1   | "                  | "                       | ✅     | retracted, +Y                                                    |     | ❌   |
| 29:2   | "                  | "                       | ✅     | retracted, -Z                                                    |     | ❌   |
| 29:3   | "                  | "                       | ✅     | retracted, +Z                                                    |     | ❌   |
| 29:4   | "                  | "                       | ✅     | retracted, -X                                                    |     | ❌   |
| 29:5   | "                  | "                       | ✅     | retracted, +X                                                    |     | ❌   |
| 29:6   | "                  | "                       | ✅     | 6-faced                                                          | ❌   | ❌   |
| 29:7   | "                  | "                       | ✅     | 6-faced                                                          | ❌   | ❌   |
| 29:8   | "                  | "                       | ✅     | base, -Y                                                         |     | ❌   |
| 29:9   | "                  | "                       | ✅     | base, +Y                                                         |     | ❌   |
| 29:10  | "                  | "                       | ✅     | base, -Z                                                         |     | ❌   |
| 29:11  | "                  | "                       | ✅     | base, +Z                                                         |     | ❌   |
| 29:12  | "                  | "                       | ✅     | base, -X                                                         |     | ❌   |
| 29:13  | "                  | "                       | ✅     | base, +X                                                         |     | ❌   |
| 29:14  | "                  | "                       | ✅     | 6-faced                                                          | ❌   | ❌   |
| 29:15  | "                  | "                       | ✅     | 6-faced                                                          | ❌   | ❌   |
| 30     | Cobweb             | Cobweb                  |       |                                                                  |     | ❌   |
| 31:0   |                    | Dead Bush               |       | Technically known as "Shrub"                                     | ❌   | ❌   |
| 31:1   |                    | Grass                   |       | biome colored                                                    |     |     |
| 31:2   |                    | Fern                    |       | biome colored                                                    |     |     |
| 31:3+  |                    | Grass                   |       | biome colored                                                    | ❓   | ❌   |
| 32     |                    | Dead Bush               |       |                                                                  |     |     |
| 33:0+  | Piston             | Piston                  | ✅     | Same as 29:0-29:15 but Piston                                    |     | ❌   |
| 34:0   |                    | Piston Head             | ✅     | -Y                                                               |     | ❌   |
| 34:1   |                    | "                       | ✅     | +Y                                                               |     | ❌   |
| 34:2   |                    | "                       | ✅     | -Z                                                               |     | ❌   |
| 34:3   |                    | "                       | ✅     | +Z                                                               |     | ❌   |
| 34:4   |                    | "                       | ✅     | -X                                                               |     | ❌   |
| 34:5   |                    | "                       | ✅     | +X                                                               |     | ❌   |
| 34:6   |                    | (Invisible)             |       | sometimes shows Piston Head (X+) hitbox                          | ❌   | ❌   |
| 34:7   |                    | (Invisible)             |       | sometimes shows Piston Head (X+) hitbox                          | ❌   | ❌   |
| 34:8+  |                    | Sticky Piston Head      | ✅     | Same as 34:0-34:7 but Sticky Piston                              |     | ❌   |
| 35:0   | Wool               | White Wool              | ✅     |                                                                  |     | ❌   |
| 35:1   | "                  | Orange Wool             | ✅     |                                                                  |     | ❌   |
| 35:2   | "                  | Magenta Wool            | ✅     |                                                                  |     | ❌   |
| 35:3   | "                  | Light Blue Wool         | ✅     |                                                                  |     | ❌   |
| 35:4   | "                  | Yellow Wool             | ✅     |                                                                  |     | ❌   |
| 35:5   | "                  | Lime Wool               | ✅     |                                                                  |     | ❌   |
| 35:6   | "                  | Pink Wool               | ✅     |                                                                  |     | ❌   |
| 35:7   | "                  | Gray Wool               | ✅     |                                                                  |     | ❌   |
| 35:8   | "                  | Light Gray Wool         | ✅     |                                                                  |     | ❌   |
| 35:9   | "                  | Cyan Wool               | ✅     |                                                                  |     | ❌   |
| 35:10  | "                  | Purple Wool             | ✅     |                                                                  |     | ❌   |
| 35:11  | "                  | Blue Wool               | ✅     |                                                                  |     | ❌   |
| 35:12  | "                  | Brown Wool              | ✅     |                                                                  |     | ❌   |
| 35:13  | "                  | Green Wool              | ✅     |                                                                  |     | ❌   |
| 35:14  | "                  | Red Wool                | ✅     |                                                                  |     | ❌   |
| 35:15  | "                  | Black Wool              | ✅     |                                                                  |     | ❌   |
| 36     |                    | (Invisible)             |       |                                                                  | ❌   | ❌   |
| 37     | Flower             | Dandelion               |       |                                                                  |     |     |
| 38     | Rose               | Rose                    |       |                                                                  |     |     |
| 39     | Mushroom           | Brown Mushroom          |       |                                                                  |     |     |
| 40     | "                  | Red Mushroom            |       |                                                                  |     |     |
| 41     | Block of Gold      | Gold Block              | ✅     |                                                                  |     | ❌   |
| 42     | Block of Iron      | Iron Block              | ✅     |                                                                  |     | ❌   |
| 43:0   |                    | Stone Slab              | ✅     |                                                                  |     | ❌   |
| 43:1   |                    | Sandstone               | ✅     |                                                                  |     | ❌   |
| 43:2   |                    | Wooden Planks           | ✅     |                                                                  |     | ❌   |
| 43:3   |                    | Cobblestone             | ✅     |                                                                  |     | ❌   |
| 43:4+  |                    | Stone Slab (\*)         | ✅     | 6-faced                                                          | ❌   | ❌   |
| 44:0   | Stone Slab         | Stone Slab              | ✅     | slab                                                             |     | ❌   |
| 44:1   | Sandstone Slab     | Sandstone               | ✅     | slab                                                             |     | ❌   |
| 44:2   | Wooden Slab        | Wooden Planks           | ✅     | slab                                                             |     | ❌   |
| 44:3   | Stone Slab         | Cobblestone             | ✅     | slab                                                             |     | ❌   |
| 44:4+  |                    | Stone Slab (\*)         | ✅     | slab, 6-faced                                                    | ❌   | ❌   |
| 45     | Bricks             | Bricks                  | ✅     |                                                                  |     | ❌   |
| 46     | TNT                | TNT                     | ✅     |                                                                  |     | ❌   |
| 47     | Bookshelf          | Bookshelf               | ✅     |                                                                  |     | ❌   |
| 48     | Moss Stone         | Moss Stone              | ✅     |                                                                  |     |     |
| 49     | Obsidian           | Obsidian                | ✅     |                                                                  |     | ❌   |
| 50:0   | Torch              | Torch                   |       | +Y                                                               |     | ❌   |
| 50:1   | "                  | "                       |       | +X                                                               |     | ❌   |
| 50:2   | "                  | "                       |       | -X                                                               |     | ❌   |
| 50:3   | "                  | "                       |       | +Z                                                               |     | ❌   |
| 50:4   | "                  | "                       |       | -Z                                                               |     | ❌   |
| 50:5+  | "                  | "                       |       | +Y                                                               | ❌   | ❌   |
| 51     | Fire               | Fire                    |       |                                                                  | ❌   | ❌   |
| 52     | Monster Spawner    | Monster Spawner         | ✅     | has a pig inside                                                 | ❌   |     |
| 53:0   | Wooden Stairs      | Wooden Stairs           | ✅     | -X                                                               |     | ❌   |
| 53:1   | "                  | "                       | ✅     | +X                                                               |     | ❌   |
| 53:2   | "                  | "                       | ✅     | -Z                                                               |     | ❌   |
| 53:3   | "                  | "                       | ✅     | +Z                                                               |     | ❌   |
| 53:4+  | "                  | (Invisible)             |       |                                                                  | ❌   | ❌   |
| 54     | Chest              | Chest                   | ✅     | +Z                                                               |     |     |
| 55:0+  | Redstone Dust      | Redstone Dust           |       | meta determines power level                                      |     | ❌   |
| 56     | Diamond Ore        | Diamond Ore             | ✅     |                                                                  |     |     |
| 57     | Diamond Block      | Diamond Block           | ✅     |                                                                  |     | ❌   |
| 58     | Crafting Table     | Crafting Table          | ✅     |                                                                  |     | ❌   |
| 59:0   | Crops              | Wheat (Level 0)         |       |                                                                  |     | ❌   |
| 59:1   | "                  | Wheat (Level 1)         |       |                                                                  |     | ❌   |
| 59:2   | "                  | Wheat (Level 2)         |       |                                                                  |     | ❌   |
| 59:3   | "                  | Wheat (Level 3)         |       |                                                                  |     | ❌   |
| 59:4   | "                  | Wheat (Level 4)         |       |                                                                  |     | ❌   |
| 59:5   | "                  | Wheat (Level 5)         |       |                                                                  |     | ❌   |
| 59:6   | "                  | Wheat (Level 6)         |       |                                                                  |     | ❌   |
| 59:7   | "                  | Wheat (Level 7)         |       |                                                                  |     | ❌   |
| 59:8   | "                  | Lever (\*)              |       | (unintended)                                                     | ❌   | ❌   |
| 59:9   | "                  | Wooden Door (\*)        |       | (unintended)                                                     | ❌   | ❌   |
| 59:10  | "                  | Iron Door (\*)          |       | (unintended)                                                     | ❌   | ❌   |
| 59:11  | "                  | Redstone Torch (\*)     |       | (unintended)                                                     | ❌   | ❌   |
| 59:12  | "                  | Missing (\*)            |       | (unintended)                                                     | ❌   | ❌   |
| 59:13  | "                  | Missing (\*)            |       | (unintended)                                                     | ❌   | ❌   |
| 59:14  | "                  | Pumpkin Top (\*)        |       | (unintended)                                                     | ❌   | ❌   |
| 59:15  | "                  | Netherrack (\*)         |       | (unintended)                                                     | ❌   | ❌   |
| 60:0   | Farmland           | Farmland                | ✅     |                                                                  |     | ❌   |
| 60:1   | "                  | Wet Farmland            | ✅     |                                                                  |     | ❌   |
| 60:2+  | "                  | Wet Farmland            | ✅     |                                                                  | ❌   | ❌   |
| 61:0   | Furnace            | Furnace                 | ✅     |                                                                  | ❌   | ❌   |
| 61:1   | "                  | "                       | ✅     |                                                                  | ❌   | ❌   |
| 61:2   | "                  | "                       | ✅     | Z-                                                               |     | ❌   |
| 61:3   | "                  | "                       | ✅     | Z+                                                               |     | ❌   |
| 61:4   | "                  | "                       | ✅     | X-                                                               |     | ❌   |
| 61:5   | "                  | "                       | ✅     | X+                                                               |     | ❌   |
| 61:6+  | "                  | "                       | ✅     |                                                                  | ❌   | ❌   |
| 62     | Furnace            | Furnace (Lit)           | ✅     | Same as 61:0-61:15 but Lit                                       |     | ❌   |
| 63:0   | Sign               | Sign                    |       | 0° (from -Z)                                                     |     | ❌   |
| 63:1   | "                  | "                       |       | 11.25° (from -Z)                                                 |     | ❌   |
| 63:2   | "                  | "                       |       | 22.5° (from -Z)                                                  |     | ❌   |
| 63:3   | "                  | "                       |       | 33.75° (from -Z)                                                 |     | ❌   |
| 63:4   | "                  | "                       |       | 0° (from +X)                                                     |     | ❌   |
| 63:5   | "                  | "                       |       | 11.25° (from +X)                                                 |     | ❌   |
| 63:6   | "                  | "                       |       | 22.5° (from +X)                                                  |     | ❌   |
| 63:7   | "                  | "                       |       | 33.75° (from +X)                                                 |     | ❌   |
| 63:8   | "                  | "                       |       | 0° (from +Z)                                                     |     | ❌   |
| 63:9   | "                  | "                       |       | 11.25° (from +Z)                                                 |     | ❌   |
| 63:10  | "                  | "                       |       | 22.5° (from +Z)                                                  |     | ❌   |
| 63:11  | "                  | "                       |       | 33.75° (from +Z)                                                 |     | ❌   |
| 63:12  | "                  | "                       |       | 0° (from -X)                                                     |     | ❌   |
| 63:13  | "                  | "                       |       | 11.25° (from -X)                                                 |     | ❌   |
| 63:14  | "                  | "                       |       | 22.5° (from -X)                                                  |     | ❌   |
| 63:15  | "                  | "                       |       | 33.75° (from -X)                                                 |     | ❌   |
| 64:0   | Wooden Door        | Wooden Door             | ✅     | open, bottom, -X                                                 |     | ❌   |
| 64:1   | "                  | "                       |       | open, bottom, +Z                                                 |     | ❌   |
| 64:2   | "                  | "                       |       | open, bottom, +X                                                 |     | ❌   |
| 64:3   | "                  | "                       |       | open, bottom, -Z                                                 |     | ❌   |
| 64:4   | "                  | "                       |       | closed, bottom, -X                                               |     | ❌   |
| 64:5   | "                  | "                       |       | closed, bottom, +Z                                               |     | ❌   |
| 64:6   | "                  | "                       |       | closed, bottom, +X                                               |     | ❌   |
| 64:7   | "                  | "                       |       | closed, bottom, -Z                                               |     | ❌   |
| 64:8   | "                  | "                       |       | open, top, -X                                                    |     | ❌   |
| 64:9   | "                  | "                       |       | open, top, +Z                                                    |     | ❌   |
| 64:10  | "                  | "                       |       | open, top, +X                                                    |     | ❌   |
| 64:11  | "                  | "                       |       | open, top, -Z                                                    |     | ❌   |
| 64:12  | "                  | "                       |       | closed, top, -X                                                  |     | ❌   |
| 64:13  | "                  | "                       |       | closed, top, +Z                                                  |     | ❌   |
| 64:14  | "                  | "                       |       | closed, top, +X                                                  |     | ❌   |
| 64:15  | "                  | "                       |       | closed, top, -Z                                                  |     | ❌   |
| 65:0   | Ladder             | (Invisible)(\*)         |       | interactable, -Z                                                 | ❌   | ❌   |
| 65:1   | "                  | (Invisible)(\*)         |       | interactable, -Z                                                 | ❌   | ❌   |
| 65:2   | "                  | Ladder                  | ✅     | -Z                                                               |     | ❌   |
| 65:3   | "                  | "                       | ✅     | +Z                                                               |     | ❌   |
| 65:4   | "                  | "                       | ✅     | +X                                                               |     | ❌   |
| 65:5   | "                  | "                       | ✅     | -X                                                               |     | ❌   |
| 65:6+  | "                  | (Invisible)(\*)         | ✅     | interactable, -X                                                 | ❌   | ❌   |
| 66:0   | Rail               | Rail                    |       | Z-aligned                                                        |     | ❌   |
| 66:1   | "                  | "                       |       | X-aligned                                                        |     | ❌   |
| 66:2   | "                  | "                       |       | going up towards +X                                              |     | ❌   |
| 66:3   | "                  | "                       |       | going up towards -X                                              |     | ❌   |
| 66:4   | "                  | "                       |       | going up towards -Z                                              |     | ❌   |
| 66:5   | "                  | "                       |       | going up towards +Z                                              |     | ❌   |
| 66:6   | "                  | "                       |       | Z-aligned                                                        | ❓   | ❌   |
| 66:7   | "                  | "                       |       | X-aligned                                                        | ❓   | ❌   |
| 66:8   | "                  | Rail Turn               |       | +X to +Z                                                         |     | ❌   |
| 66:9   | "                  | "                       |       | -X to +Z                                                         |     | ❌   |
| 66:10  | "                  | "                       |       | -X to -Z                                                         |     | ❌   |
| 66:11  | "                  | "                       |       | -X to -Z                                                         |     | ❌   |
| 66:12+ | "                  | "                       |       | +X to +Z                                                         | ❓   | ❌   |
| 67:0   | Stone Stairs       | Stone Stairs            | ✅     | -X                                                               |     | ❌   |
| 67:1   | "                  | "                       | ✅     | +X                                                               |     | ❌   |
| 67:2   | "                  | "                       | ✅     | -Z                                                               |     | ❌   |
| 67:3   | "                  | "                       | ✅     | +Z                                                               |     | ❌   |
| 67:4+  | "                  | (Invisible)             |       |                                                                  | ❌   | ❌   |
| 68:0   | Sign               | Sign (Wall)             |       | +Z, hitbox is full block                                         | ❌   | ❌   |
| 68:1   | "                  | "                       |       | +Z, hitbox is full block                                         | ❌   | ❌   |
| 68:2   | "                  | "                       |       | -Z                                                               |     | ❌   |
| 68:3   | "                  | "                       |       | +Z                                                               |     | ❌   |
| 68:4   | "                  | "                       |       | -X                                                               |     | ❌   |
| 68:5   | "                  | "                       |       | +X                                                               |     | ❌   |
| 68:6+  | "                  | "                       |       | +Z, hitbox is full block                                         | ❌   | ❌   |
| 69:0   | Lever              | Lever (\*)              |       | (unintended)                                                     | ❌   | ❌   |
| 69:1   | "                  | "                       |       | -X                                                               |     | ❌   |
| 69:2   | "                  | "                       |       | +X                                                               |     | ❌   |
| 69:3   | "                  | "                       |       | -Z                                                               |     | ❌   |
| 69:4   | "                  | "                       |       | +Z                                                               |     | ❌   |
| 69:5   | "                  | "                       |       | +Y, Z-aligned                                                    |     | ❌   |
| 69:6   | "                  | "                       |       | +Y, X-aligned                                                    |     | ❌   |
| 69:7   | "                  | " (\*)                  |       | (unintended)                                                     | ❌   | ❌   |
| 69:8+  | "                  | " (*)                   |       | Same as 69:0-69:7                                                | ❓   | ❌   |
| 70:0   | Pressure Plate     | Stone                   |       | pressure plate                                                   |     | ❌   |
| 70:1   | "                  | "                       |       | pressure plate, pressed down                                     |     | ❌   |
| 70:2+  | "                  | "                       |       | pressure plate                                                   | ❌   | ❌   |
| 71:0+  | Iron Door          | Iron Door               |       | Same as 64:0-64:15 but Iron Door                                 |     | ❌   |
| 72:0   | Pressure Plate     | Wooden Planks           |       | pressure plate                                                   |     | ❌   |
| 72:1   | "                  | "                       |       | pressure plate, pressed down                                     |     | ❌   |
| 72:2+  | "                  | "                       |       | pressure plate                                                   | ❌   | ❌   |
| 73     | Redstone Ore       | Redstone Ore            | ✅     |                                                                  | ❌   |     |
| 74     | "                  | Redstone Ore (Lit)      | ✅     |                                                                  | ❌   |     |
| 75:0+  | Redstone Torch     | Redstone Torch          |       | Same as 50:0-50:15 but Redstone Torch                            |     | ❌   |
| 76:0+  | "                  | Redstone Torch (Lit)    |       | Same as 50:0-50:15 but Redstone Torch                            |     | ❌   |
| 77:0   | Button             | Stone Button            |       | centered hitbox                                                  | ❌   | ❌   |
| 77:1   | "                  | "                       |       | interactable, +X                                                 |     | ❌   |
| 77:2   | "                  | "                       |       | interactable, -X                                                 |     | ❌   |
| 77:3   | "                  | "                       |       | interactable, +Z                                                 |     | ❌   |
| 77:4   | "                  | "                       |       | interactable, -Z                                                 |     | ❌   |
| 77:5   | "                  | "                       |       | centered hitbox                                                  | ❌   | ❌   |
| 77:6   | "                  | "                       |       | centered hitbox                                                  | ❌   | ❌   |
| 77:7   | "                  | "                       |       | centered hitbox                                                  | ❌   | ❌   |
| 77:8   | "                  | "                       |       | centered hitbox                                                  | ❌   | ❌   |
| 77:9   | "                  | "                       |       | interactable, pressed, +X                                        |     | ❌   |
| 77:10  | "                  | "                       |       | interactable, pressed, -X                                        |     | ❌   |
| 77:11  | "                  | "                       |       | interactable, pressed, +Z                                        |     | ❌   |
| 77:12  | "                  | "                       |       | interactable, pressed, -Z                                        |     | ❌   |
| 77:13  | "                  | "                       |       | -Z                                                               | ❌   | ❌   |
| 77:14  | "                  | "                       |       | -Z                                                               | ❌   | ❌   |
| 77:15  | "                  | "                       |       | -Z                                                               | ❌   | ❌   |
| 78:0   | Snow               | Snow Layer              |       | 2 Pixels tall                                                    |     |     |
| 78:1   | "                  | "                       |       | 4 Pixels tall                                                    |     | ❌   |
| 78:2   | "                  | "                       |       | 6 Pixels tall                                                    |     | ❌   |
| 78:3   | "                  | "                       |       | 8 Pixels tall                                                    |     | ❌   |
| 78:4   | "                  | "                       |       | 10 Pixels tall                                                   |     | ❌   |
| 78:5   | "                  | "                       |       | 12 Pixels tall                                                   |     | ❌   |
| 78:6   | "                  | "                       |       | 14 Pixels tall                                                   |     | ❌   |
| 78:7   | "                  | "                       |       | 16 Pixels tall                                                   |     | ❌   |
| 78:8+  | "                  | (Repeats)               |       | Repeats the appeareance of 78:0-78:7                             |     | ❌   |
| 79     | Ice                | Ice                     | ✅     |                                                                  |     |     |
| 80     | Snow               | Snow                    | ✅     |                                                                  |     | ❌   |
| 81     | Cactus             | Cactus                  | ✅     |                                                                  |     |     |
| 82     | Clay               | Clay                    | ✅     |                                                                  |     |     |
| 83     | Sugar Cane         | Sugar Cane              |       |                                                                  |     |     |
| 84     | Jukebox            | Jukebox                 | ✅     |                                                                  |     | ❌   |
| 85     | Fence              | Fence                   | ✅     |                                                                  |     | ❌   |
| 86:0   | Pumpkin            | Pumpkin                 | ✅     | +Z                                                               |     |     |
| 86:1   | "                  | "                       | ✅     | -X                                                               |     |     |
| 86:2   | "                  | "                       | ✅     | -Z                                                               |     |     |
| 86:3   | "                  | "                       | ✅     | +X                                                               |     |     |
| 86:4+  | "                  | "                       | ✅     | 4-faced                                                          | ❌   | ❌   |
| 87     | Netherrack         | Netherrack              | ✅     |                                                                  |     |     |
| 88     | Soul Sand          | Soul Sand               | ✅     |                                                                  |     |     |
| 89     | Glowstone          | Glowstone               | ✅     |                                                                  |     |     |
| 90     | Portal             | Nether Portal           |       |                                                                  |     | ❌   |
| 91:0+  | Jack 'o' Lantern   | Pumpkin (Lit)           | ✅     | Same as 80:0-80:15 but Pumpkin (Lit)                             |     |     |
| 92:0   | Cake               | Cake                    | ✅     | 14 Pixels wide towards -X                                        |     | ❌   |
| 92:1   | "                  | "                       | ✅     | 12 Pixels wide towards -X                                        |     | ❌   |
| 92:2   | "                  | "                       | ✅     | 10 Pixels wide towards -X                                        |     | ❌   |
| 92:3   | "                  | "                       | ✅     | 8 Pixels wide towards -X                                         |     | ❌   |
| 92:4   | "                  | "                       | ✅     | 6 Pixels wide towards -X                                         |     | ❌   |
| 92:5   | "                  | "                       | ✅     | 4 Pixels wide towards -X                                         |     | ❌   |
| 92:6   | "                  | "                       | ✅     | 2 Pixels wide towards -X                                         |     | ❌   |
| 92:7   | "                  | "                       | ✅     | 0 Pixels wide towards -X                                         | ❌   | ❌   |
| 92:8   | "                  | "                       | ✅     | -2 Pixels wide towards -X                                        | ❌   | ❌   |
| 92:9   | "                  | "                       | ✅     | -4 Pixels wide towards -X                                        | ❌   | ❌   |
| 92:10  | "                  | "                       | ✅     | -6 Pixels wide towards -X                                        | ❌   | ❌   |
| 92:11  | "                  | "                       | ✅     | -8 Pixels wide towards -X                                        | ❌   | ❌   |
| 92:12  | "                  | "                       |       | -10 Pixels wide towards -X                                       | ❌   | ❌   |
| 92:13  | "                  | "                       |       | -12 Pixels wide towards -X                                       | ❌   | ❌   |
| 92:14  | "                  | "                       |       | -14Pixels wide towards -X                                        | ❌   | ❌   |
| 92:15  | "                  | "                       |       | -16 Pixels wide towards -X                                       | ❌   | ❌   |
| 93:0   |                    | Redstone Repeater       | ✅     | -Z                                                               |     | ❌   |
| 93:1   |                    | "                       | ✅     | +X                                                               |     | ❌   |
| 93:2   |                    | "                       | ✅     | +Z                                                               |     | ❌   |
| 93:3   |                    | "                       | ✅     | -X                                                               |     | ❌   |
| 93:4+  |                    | (Repeats)               | ✅     | Repeats 93:0-93:3                                                | ❓   | ❌   |
| 94:0+  |                    | Redstone Repeater (Lit) | ✅     | Same as 93:0-93:15                                               |     | ❌   |
| 95     | Locked Chest       | Chest                   | ✅     |                                                                  | ❌   | ❌   |
| 96:0   | Trapdoor           | Trapdoor                | ✅     | closed, +Z                                                       |     | ❌   |
| 96:1   | "                  | "                       | ✅     | closed, -Z                                                       |     | ❌   |
| 96:2   | "                  | "                       | ✅     | closed, +X                                                       |     | ❌   |
| 96:3   | "                  | "                       | ✅     | closed, -X                                                       |     | ❌   |
| 96:4   | "                  | "                       | ✅     | open, +Z                                                         |     | ❌   |
| 96:5   | "                  | "                       | ✅     | open, -Z                                                         |     | ❌   |
| 96:6   | "                  | "                       | ✅     | open, +X                                                         |     | ❌   |
| 96:7   | "                  | "                       | ✅     | open, -X                                                         |     | ❌   |
| 96:8+  | "                  | (Repeated)              | ✅     | Repeats 96:0-96:7                                                | ❓   | ❌   |

## Style Guide
- The sign for a direction comes **before** the direction (e.g. +X, -Y)
- If a name is repeated along a column continously, `"` is used to prevent repeated names.