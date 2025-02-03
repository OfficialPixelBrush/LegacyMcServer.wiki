As of 0.1.7, all Terrain Generation is completely Lua driven, allowing for fully customizable world generation.
# Getting Started
The one function any world generation script MUST provide is **GenerateBlock**, which expects x,y,z and how many blocks it's been since the sky was visible. Inside the [scripts/terrain/](https://github.com/OfficialPixelBrush/BetrockServer/tree/main/src/scripts/terrain) folder are some examples on how to go about generating terrain. These include:
* [perlin.lua (a very bad perlin-noise generator)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/perlin.lua)
* [sine.lua (a basic sine-wave world to show off the default lua math library)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/sine.lua)
* [superflat.lua (based on minecrafts superflat worlds, 1 bedrock, 2 dirt, 1 grass)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/superflat.lua)
* [worley.lua (self-written worley-noise based generator)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/worley.lua)
* [mica.lua (based on worley.lua)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/mica.lua)
* [cliffs.lua (based on worley.lua)](https://github.com/OfficialPixelBrush/BetrockServer/blob/main/src/scripts/terrain/cliffs.lua)

No matter what, a world must have a layer of bedrock somewhere, preferably at y=0, otherwise the player will spawn at the top of the world.
# Functions
BetrockServer exposes the following functions to use with World Generation.

| Function                                      | Description                                                                                                                            |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| between(value, a,b,)                          | Checks if the passed `value` is between `a` and `b`.                                                                                   |
| spatialPrng(x,y,z)                            | Generates a random number based on the seed and the given coordinate.                                                                  |
| getNoiseWorley(x,y,z,threshold,verticalScale) | Generates Worley noise for the given coordinate, with a few additional parameters. (Recommended Values: 60, 0.1)                       |
| getNaturalGrass(x,y,z, blocksSinceSkyVisible) | Provides an easy way to generate a natural looking top-layer of grass by checking how many blocks it's been since the sky was visible. |
