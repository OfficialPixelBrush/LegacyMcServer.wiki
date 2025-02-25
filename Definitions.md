This page is for setting a few base-line definitions, used to standardize language throughout this project. A good chunk of this has already been standardized by the larger Minecraft community, so a few terms or norms may be borrowed where appropriate.

# Client VS Player
A lot of people seem to think that a player and a client are the same thing, seeing as they are very closely tied together. However, throughout Betrock there is a very strong distinction between what counts as a player and a client.

While the client is not the player, the clients inputs are showcased through the player.

The formal definitions are as follows.
## Client
The piece of software run by the user that is responsible for communicating with the server, handling packets, displaying the world to the user and forwarding user input to the server.

## Player
The server-side entity that has things such as
- A position within the world
- An inventory

The player is the object that is interacting with the world the server holds.

# Space
## Block Space
Limited to signed 32-Bit Integers (`-2,147,483,648` to `2,147,483,647`) along the horizontal axes and a signed 8-Bit Integer (`-128` to `127`) along the vertical axis.
This space defines the grid that the blocks of Minecraft adhere to.

## Player Space
Limited to signed 64-Bit doubles (1.7E +/- 308).
This space defines the positions of players on the server-side and is what causes the jerky movement as one approaches the edge of the world due to a loss of floating-point precision.

## Entity Space
Limited to signed 28.4 fixed-point numbers (`-67,108,864` to `67,108,863.9688`) along all axes. 
This space defines the positions of all entities in the world. The 4 lowest bits are used for in-block precision, meaning that within each block an entity has a decimal precision of 1/32nd of a Block (0.03125 Blocks).

# Entity
A pickup, mob or server-side player as it shows up on the client. Paintings also count as Entities.

# Block
A block is a object with the following properties
- An 8-Bit Block ID, starting with an Id **including** the constraints set by the [Enums](https://github.com/OfficialPixelBrush/BetrockServer/wiki/Enums#block) BLOCK_AIR and BLOCK_TRAPDOOR (0-96)
- An 8-Bit metadata value, also commonly referred to as the damage value.
- A 4-Bit block light level
- A 4-Bit sky light level

# Item
An item is a object with the following properties
- A signed 16-Bit Item ID, starting with an Id **within** the constraints set by the [Enums](https://github.com/OfficialPixelBrush/BetrockServer/wiki/Enums#item) ITEM_MINIMUM and ITEM_MAX (256-359)
- A signed 16-Bit damage value

# Chunk
A 16x128x16 area of Blocks, totaling up to 32768. To iterate over a chunks' blocks, the following Pseudo code can be used.
```python
for x in range(CHUNK_WIDTH):
    for z in range(CHUNK_WIDTH):
        for y in range(CHUNK_HEIGHT):
            (x,y,z coordinate inside the chunk)
```
# Place hierarchy
The hierarchy dictating how the Server is constructed works as follows.
```
Server -> World/Level -> Dimension -> Chunk -> Block
```