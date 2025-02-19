Many websites over the years have claimed to have a full Minecraft ID List. While, in practice, this is true, none that commonly crop up on Google have documented all 16 Metadata values.

The following table aims to cover all blocks and how they appear/act on a Notchian Beta 1.7.3 client.

The `P` section is used to signify if this Block can, in any way (except for glitches), be created in the world by the player.

The `W` section is the same, though it covers if the vanilla world generator can generate the specified block.
(The `W` section will definitely need to be revised in the future, as its based on my own intuition, and not any real data.)

A block without further notes is assumed to be:
- non-solid
- not biome colored
- has no direction

| ID     | Appearance          | Notes                                         | P   | W   |
| ------ | ------------------- | --------------------------------------------- | --- | --- |
| 0      | (Invisible)         | This is air.                                  | ❌   |     |
| 1      | Stone               | solid                                         |     |     |
| 2      | Grass               | solid, biome colored                          |     |     |
| 3      | Dirt                | solid                                         |     |     |
| 4      | Cobblestone         | solid                                         |     |     |
| 5      | Wooden Planks       | solid                                         |     | ❌   |
| 6:0    | Oak Sapling         | non-solid                                     |     | ❌   |
| 6:1    | Spruce Sapling      | non-solid                                     |     | ❌   |
| 6:2    | Birch Sapling       | non-solid                                     |     | ❌   |
| 6:3    | Oak Sapling         | non-solid, shows up as an oak sapling as well | ❌   | ❌   |
| 6:4+   | (Repeats)           | Repeats the appeareance of 6:0-6:3            | ❌   | ❌   |
| 7      | Bedrock             | solid                                         | ❌   |     |
| 8:0    | Flowing Water       | liquid, full height                           | ❌   | ❌   |
| 9:0    | Still Water         | liquid, full height                           | ❌   |     |
| 10:0   | Flowing Water       | liquid, full height                           | ❌   | ❌   |
| 11:0   | Still Water         | liquid, full height                           | ❌   |     |
| 12     | Sand                | solid                                         |     |     |
| 13     | Gravel              | solid                                         |     |     |
| 14     | Gold Ore            | solid                                         |     |     |
| 15     | Iron Ore            | solid                                         |     |     |
| 16     | Coal Ore            | solid                                         |     |     |
| 17:0   | Oak Log             | solid                                         |     |     |
| 17:1   | Spruce Log          | solid                                         |     |     |
| 17:2   | Birch Log           | solid                                         |     |     |
| 17:3+  | Oak Log (\*)        | solid, shows up as oak log                    | ❌   | ❌   |
| 18:0   | Oak Leaves          | solid, biome colored                          |     |     |
| 18:1   | Spruce Leaves       | solid                                         |     |     |
| 18:2   | Birch Leaves        | solid                                         |     |     |
| 18:3   | Oak Leaves          | solid, spruce-leaves colored                  |     |     |
| 18:4+  | (Repeats)           | Repeats the appeareance of 18:0-18:3          | ❌   | ❌   |
| 19     | Sponge              | solid                                         | ❌   | ❌   |
| 20     | Glass               | solid                                         |     | ❌   |
| 21     | Lapis Lazuli Ore    | solid                                         |     |     |
| 22     | Lapis Lazuli Block  | solid                                         |     | ❌   |
| 23:0   | Dispenser           | solid, no direction                           | ❌   | ❌   |
| 23:1   | "                   | solid, no direction                           | ❌   | ❌   |
| 23:2   | "                   | solid, -Z                                     |     | ❌   |
| 23:4   | "                   | solid, +Z                                     |     | ❌   |
| 23:5   | "                   | solid, -X                                     |     | ❌   |
| 23:6   | "                   | solid, +X                                     |     | ❌   |
| 23:7+  | "                   | solid, no direction                           | ❌   | ❌   |
| 24     | Sandstone           | solid                                         |     |     |
| 25     | Note Block          | solid                                         |     | ❌   |
| 26:0   | Bed                 | solid, foot, -Z                               |     | ❌   |
| 26:1   | "                   | solid, foot, +X                               |     | ❌   |
| 26:2   | "                   | solid, foot, +Z                               |     | ❌   |
| 26:3   | "                   | solid, foot, -X                               |     | ❌   |
| 26:4+  | " (\*)              | Repeats the appeareance of 26:0-26:3          |     | ❌   |
| 26:8   | "                   | solid, head, -Z                               | ❓   | ❌   |
| 26:9   | "                   | solid, head, +X                               | ❓   | ❌   |
| 26:10  | "                   | solid, head, +Z                               | ❓   | ❌   |
| 26:11  | "                   | solid, head, -X                               | ❓   | ❌   |
| 26:12+ | " (\*)              | Repeats the appeareance of 26:8-26:11         | ❓   | ❌   |
| 27:0   | Powered Rail        | Z-aligned                                     |     | ❌   |
| 27:1   | "                   | X-aligned                                     |     | ❌   |
| 27:2   | "                   | going up towards +X                           |     | ❌   |
| 27:3   | "                   | going up towards -X                           |     | ❌   |
| 27:4   | "                   | going up towards -Z                           |     | ❌   |
| 27:5   | "                   | going up towards +Z                           |     | ❌   |
| 27:6   | "                   | Z-aligned                                     | ❓   | ❌   |
| 27:7   | "                   | X-aligned                                     | ❓   | ❌   |
| 27:8+  | " (Powered)         | Repeats 27:0-27:7 but powered                 |     | ❌   |
| 28:0+  | Detector Rail       | Same as 27:0-27:7 but Detector Rail           |     | ❌   |
| 29:0   | Sticky Piston       | solid, retracted, -Y                          |     | ❌   |
| 29:1   | "                   | solid, retracted, +Y                          |     | ❌   |
| 29:2   | "                   | solid, retracted, -Z                          |     | ❌   |
| 29:3   | "                   | solid, retracted, +Z                          |     | ❌   |
| 29:4   | "                   | solid, retracted, -X                          |     | ❌   |
| 29:5   | "                   | solid, retracted, +X                          |     | ❌   |
| 29:6   | "                   | solid, 6-faced                                | ❌   | ❌   |
| 29:7   | "                   | solid, 6-faced                                | ❌   | ❌   |
| 29:8   | "                   | solid, base, -Y                               |     | ❌   |
| 29:9   | "                   | solid, base, +Y                               |     | ❌   |
| 29:10  | "                   | solid, base, -Z                               |     | ❌   |
| 29:11  | "                   | solid, base, +Z                               |     | ❌   |
| 29:12  | "                   | solid, base, -X                               |     | ❌   |
| 29:13  | "                   | solid, base, +X                               |     | ❌   |
| 29:14  | "                   | solid, 6-faced                                | ❌   | ❌   |
| 29:15  | "                   | solid, 6-faced                                | ❌   | ❌   |
| 30     | Cobweb              |                                               |     | ❌   |
| 31:0   | Dead Bush           | Technically known as "Shrub"                  | ❌   | ❌   |
| 31:1   | Grass               | biome colored                                 |     |     |
| 31:2   | Fern                | biome colored                                 |     |     |
| 31:3+  | Grass               | biome colored                                 |     | ❌   |
| 32     | Dead Bush           |                                               |     |     |
| 33:0+  | Piston              | Same as 29:0-29:15 but Piston                 |     | ❌   |
| 34:0   | Piston Head         | -Y                                            |     | ❌   |
| 34:1   | "                   | +Y                                            |     | ❌   |
| 34:2   | "                   | -Z                                            |     | ❌   |
| 34:3   | "                   | +Z                                            |     | ❌   |
| 34:4   | "                   | -X                                            |     | ❌   |
| 34:5   | "                   | +X                                            |     | ❌   |
| 34:6   | (Invisible)         | sometimes shows Piston Head (X+) hitbox       | ❌   | ❌   |
| 34:7   | (Invisible)         | sometimes shows Piston Head (X+) hitbox       | ❌   | ❌   |
| 34:8+  | Sticky Piston Head  | Same as 34:0-34:7 but Sticky Piston           |     | ❌   |
| 35:0   | White Wool          | solid                                         |     | ❌   |
| 35:1   | Orange Wool         | solid                                         |     | ❌   |
| 35:2   | Magenta Wool        | solid                                         |     | ❌   |
| 35:3   | Light Blue Wool     | solid                                         |     | ❌   |
| 35:4   | Yellow Wool         | solid                                         |     | ❌   |
| 35:5   | Lime Wool           | solid                                         |     | ❌   |
| 35:6   | Pink Wool           | solid                                         |     | ❌   |
| 35:7   | Gray Wool           | solid                                         |     | ❌   |
| 35:8   | Light Gray Wool     | solid                                         |     | ❌   |
| 35:9   | Cyan Wool           | solid                                         |     | ❌   |
| 35:10  | Purple Wool         | solid                                         |     | ❌   |
| 35:11  | Blue Wool           | solid                                         |     | ❌   |
| 35:12  | Brown Wool          | solid                                         |     | ❌   |
| 35:13  | Green Wool          | solid                                         |     | ❌   |
| 35:14  | Red Wool            | solid                                         |     | ❌   |
| 35:15  | Black Wool          | solid                                         |     | ❌   |
| 36     | (Invisible)         |                                               | ❌   | ❌   |
| 37     | Dandelion           |                                               |     |     |
| 38     | Poppy               |                                               |     |     |
| 39     | Brown Mushroom      |                                               |     |     |
| 40     | Red Mushroom        |                                               |     |     |
| 41     | Gold Block          | solid                                         |     | ❌   |
| 42     | Iron Block          | solid                                         |     | ❌   |
| 43:0   | Stone Slab          | solid                                         |     | ❌   |
| 43:1   | Sandstone           | solid                                         |     | ❌   |
| 43:2   | Wooden Planks       | solid                                         |     | ❌   |
| 43:3   | Cobblestone         | solid                                         |     | ❌   |
| 43:4+  | Stone Slab (\*)     | solid, 6-faced                                | ❌   | ❌   |
| 44:0   | Stone Slab          | solid, slab                                   |     | ❌   |
| 44:1   | Sandstone           | solid, slab                                   |     | ❌   |
| 44:2   | Wooden Planks       | solid, slab                                   |     | ❌   |
| 44:3   | Cobblestone         | solid, slab                                   |     | ❌   |
| 44:4+  | Stone Slab (\*)     | solid, slab, 6-faced                          | ❌   | ❌   |
| 45     | Bricks              | solid                                         |     | ❌   |
| 46     | TNT                 | solid                                         |     | ❌   |
| 47     | Bookshelf           | solid                                         |     | ❌   |
| 48     | Moss Stone          | solid                                         |     |     |
| 49     | Obsidian            | solid                                         |     | ❌   |
| 50:0   | Torch               | +Y                                            |     | ❌   |
| 50:1   | "                   | +X                                            |     | ❌   |
| 50:2   | "                   | -X                                            |     | ❌   |
| 50:3   | "                   | +Z                                            |     | ❌   |
| 50:4   | "                   | -Z                                            |     | ❌   |
| 50:5+  | "                   | +Y                                            | ❌   | ❌   |
| 51     | Fire                |                                               | ❌   | ❌   |
| 52     | Monster Spawner     | solid, has a pig inside                       | ❌   |     |
| 53:0   | Wooden Stairs       | solid, -X                                     |     | ❌   |
| 53:1   | "                   | solid, +X                                     |     | ❌   |
| 53:2   | "                   | solid, -Z                                     |     | ❌   |
| 53:3   | "                   | solid, +Z                                     |     | ❌   |
| 53:4+  | (Invisible)         |                                               | ❌   | ❌   |
| 54     | Chest               | solid, +Z                                     |     |     |
| 55:0+  | Redstone Dust       | meta determines power level                   |     | ❌   |
| 56     | Diamond Ore         | solid                                         |     |     |
| 57     | Diamond Block       | solid                                         |     | ❌   |
| 58     | Crafting Table      | solid                                         |     | ❌   |
| 59:0   | Wheat (Level 0)     |                                               |     | ❌   |
| 59:1   | Wheat (Level 1)     |                                               |     | ❌   |
| 59:2   | Wheat (Level 2)     |                                               |     | ❌   |
| 59:3   | Wheat (Level 3)     |                                               |     | ❌   |
| 59:4   | Wheat (Level 4)     |                                               |     | ❌   |
| 59:5   | Wheat (Level 5)     |                                               |     | ❌   |
| 59:6   | Wheat (Level 6)     |                                               |     | ❌   |
| 59:7   | Wheat (Level 7)     |                                               |     | ❌   |
| 59:8   | Lever (\*)          | (unintended)                                  | ❌   | ❌   |
| 59:9   | Wooden Door (\*)    | (unintended)                                  | ❌   | ❌   |
| 59:10  | Iron Door (\*)      | (unintended)                                  | ❌   | ❌   |
| 59:11  | Redstone Torch (\*) | (unintended)                                  | ❌   | ❌   |
| 59:12  | Missing (\*)        | (unintended)                                  | ❌   | ❌   |
| 59:13  | Missing (\*)        | (unintended)                                  | ❌   | ❌   |
| 59:14  | Pumpkin Top (\*)    | (unintended)                                  | ❌   | ❌   |
| 59:15  | Netherrack (\*)     | (unintended)                                  | ❌   | ❌   |
| 60:0   | Farmland            | solid                                         |     | ❌   |
| 60:1   | Wet Farmland        | solid                                         |     | ❌   |
| 60:2+  | Wet Farmland        | solid                                         | ❌   | ❌   |
| ...    | ...                 | ...                                           | ... | ... |
## Style Guide
The sign for a direction comes **before** the direction.