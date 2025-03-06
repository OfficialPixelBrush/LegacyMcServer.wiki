As of 0.1.7, all Terrain Generation is completely Lua driven, allowing for fully customizable world generation.

# Getting Started
## Preliminary Info
By default, a player will spawn over the highest sky-visible block above (0,0,0).

## GenerateChunk
The one function any world generation script MUST provide is `GenerateChunk(cx,cz)`. Through this you can access the requested Chunks' position.

Each block on the Lua side is represented as a table of two numbers.
```lua
type = 17 -- BLOCK_LOG
meta = 1  -- This makes it a spruce log
block = {type,meta}
```

The entire chunk is represented as a linear table to blocks, with a total size that can be determined by multiplying the passed Chunk size constants.

Since these are one less of what they actually are to make working with them in `for`-loops easier, this is the correct calculation.
```lua
chunkSize = (CHUNK_WIDTH_X+1) * (CHUNK_HEIGHT+1) * (CHUNK_WIDTH_Z+1)
```

`GenerateChunk` must return this table, and all blocks must be filled. The array is always assumed to be exactly equal to `chunkSize`.

# Functions
BetrockServer exposes the following functions to use with World Generation.

| Function                                      | Description                                                                                                                            |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| between(value, a,b,)                          | Checks if the passed `value` is between `a` and `b`.                                                                                   |
| spatialPrng(x,y,z)                            | Generates a random number based on the seed and the given coordinate.                                                                  |
| getNoiseWorley(x,y,z,threshold,scaleX,scaleY,scaleZ) | Generates Worley noise for the given coordinate, with a few additional parameters. (Recommended Values: 60, 0.1)                       |
| getNoisePerlin2D(x,y,octaves) | Generates 2D Perlin noise for the given coordinates, with a few additional parameters. (4 Octaves looks quite good.)                       |
| getNoisePerlin3D(x,y,z,octaves) | Generates 3D Perlin noise for the given coordinates, with a few additional parameters.                       |
| getNaturalGrass(x,y,z, blocksSinceSkyVisible) | Provides an easy way to generate a natural looking top-layer of grass by checking how many blocks it's been since the sky was visible. |

# Examples
Inside the [scripts/terrain/](https://github.com/OfficialPixelBrush/BetrockServer/tree/main/src/scripts/terrain) folder are some examples on how to go about generating terrain. These include:
* [perlin.lua (a perlin-noise generator)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/perlin.lua)
* [skylands.lua (based on perlin.lua)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/skylands.lua)
* [sine.lua (a basic sine-wave world to show off the default lua math library)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/sine.lua)
* [superflat.lua (based on minecrafts superflat worlds, 1 bedrock, 2 dirt, 1 grass)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/superflat.lua)
* [worley.lua (self-written worley-noise based generator)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/worley.lua)
* [mica.lua (based on worley.lua)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/mica.lua)
* [cliffs.lua (based on worley.lua)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/cliffs.lua)
* [stress.lua](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/stress.lua)

