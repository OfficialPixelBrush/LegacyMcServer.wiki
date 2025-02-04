This page is for setting a few base-line definitions, used to standardize language through out this project. A good chunk of this has already been standardized by the larger Minecraft community, so a few terms or norms may be borrowed where appropriate.

# Client VS Player
A lot of people seem to think that a player and a client are the same thing, seeing as they are very closely tied together. However, throughout Betrock there is a very strong distinction between what counts as a player and a client.

The formal definitions are as follows.
## Client
The piece of software run by the user that is responsible for communicating with the server, handling packets, displaying the world to the user and forwarding user input to the server.

## Player
The server-side entity that has things such as
- A position within the world
- An inventory
The player is the object that is interacting with the world the server holds.

While the client is not the player, the clients inputs are showcased through the player.