This page will cover how a Notchian Client and Server act when facing certain scenarios. These should be emulated in BetrockServer as closely as possible, unless not doing so improves the gameplay experience.

In these following explanations, or at least where more convenient, the Server will be referred to as **S**, while the Client will be referred to as **C**.

To make reading the raw packets a bit easier, I used a self-written utility called [BetaPacketPlainTextifier](https://github.com/OfficialPixelBrush/BetaPacketPlainTextifier).

# Joining a Server
Upon joining a Server, the Client and Server talk quite a bit until you see anything.

| Sender | Packet             | Comment                                                                                           |
| ------ | ------------------ | ------------------------------------------------------------------------------------------------- |
| -      | -                  | **Start of Packet #1**                                                                            |
| C      | Handshake          |                                                                                                   |
| -      | -                  | **Start of Packet #2**                                                                            |
| S      | Handshake          |                                                                                                   |
| -      | -                  | **Start of Packet #3**                                                                            |
| C      | LoginRequest       |                                                                                                   |
| -      | -                  | **Start of Packet #4**                                                                            |
| S      | LoginRequest       | After this point, the Server has accepted the client and will start sending actual data.          |
| S      | SpawnPosition      |                                                                                                   |
| S      | TimeUpdate         | 25112 Ticks                                                                                       |
| S      | PreChunk(s)        | The Server sends multiple Pre-Chunk packets. All Set to 1 (load).                                 |
| S      | PlayerPositionLook | After this point the Client can see the world.                                                    |
| S      | TimeUpdate         | The server seems to send the same number of ticks again, at least in the capture I'm referencing. |
| S      | WindowItems        |                                                                                                   |
| S      | SetSlot            | A window of 255 with Slot -1 and Item Id -1 is sent.                                              |
| -      | -                  | **Start of Packet #5**                                                                            |
| C      | PlayerPositionLook | The client acknowledges its start position                                                        |
| -      | -                  | **Start of Packet #6**                                                                            |
| S      | TimeUpdate         | It is still 25112 Ticks.                                                                          |
| -      | -                  | **Start of Packet #7**                                                                            |
| S      | UpdateHealth       |                                                                                                   |
| S      | Chunk              | Sends the first bit of Chunk Data                                                                 |
| -      | -                  | **Start of Packet #8**                                                                            |
| C      | PlayerPositionLook |                                                                                                   |
| -      | -                  | **Start of Packet #9**                                                                            |
| C      | Player             |                                                                                                   |
| -      | -                  | **Start of Packet #10**                                                                           |
| S      | Chunk              |                                                                                                   |

_Note: For these examples, any packets without data are ignored. If you're cross-referencing this in something like Wireshark, only packets that are labelled with **PSH** are regarded._

_Note #2: The server.properties file had been configured to minimize the amount of data sent after joining to reduce the amount of superfluous data. Examples include entities being spawned, those entities moving or excessive chunk data._
```
#Minecraft server properties
#Sun Jan 19 21:11:59 CET 2025
level-name=world
view-distance=3
white-list=false
server-ip=
pvp=true
level-seed=
spawn-animals=false
server-port=25565
allow-nether=false
spawn-monsters=false
max-players=1
online-mode=false
allow-flight=false
```

## Observations
- S does not optimally pack data (The health could be sent alongside all other data at the very start.)
- ~~S only sends one chunk per Packet.~~
	- Upon further investigation the Server does occasionally send multiple chunks.
- PreChunks are batched.
- The sent server time does not appear to change frequently, and is sent quite often.
- The server and client seem to roughly communicate on a per-tick timescale of one packet every 1/20th of a second.

# Sending Chunk Data
## Observations
- Chunks can apparently be split if their bounds are too large. (e.g. a chunks compressed size is listed as 3080, but the remaining size of the packet is not enough to hold all this data, so it's simply resumed at the start of the next packet.)

**Example**

![image](https://github.com/user-attachments/assets/20dda8a6-d3a9-47e1-aed8-81fc2a84f8da)

# A new player joins
After all the login stuff that's well documented by various sources. What does a new player joining the game look like to other clients?

## An existing player is sent to the new Client
|-|-|**Start of Packet #170** [Size: 783]|
|---|---|---|
| SERVER | LoginRequest (0x01) | EID=7; Unknown=""; Seed=4700869286537174060; Dimension=0; |
| SERVER | SpawnPosition (0x06) | x=0; y=64; z=0; |
| SERVER | TimeUpdate (0x04) | Time=240402; |
| SERVER | NamedEntitySpawn (0x14) | EID=6; Username="PixelBrushArt"; x=656; y=2272; z=-290; Yaw=79; Pitch=16; Held Item=17; |
| SERVER | EntityEquipment (0x05) | EID=6; Slot=0; Item=17; Damage=0; |
| SERVER | EntityEquipment (0x05) | EID=6; Slot=1; Item=-1; Damage=0; |
| SERVER | EntityEquipment (0x05) | EID=6; Slot=2; Item=-1; Damage=0; |
| SERVER | EntityEquipment (0x05) | EID=6; Slot=3; Item=-1; Damage=0; |
| SERVER | EntityEquipment (0x05) | EID=6; Slot=4; Item=-1; Damage=0; |

It's interesting that the held item is sent twice, despite already being sent with NamedEntitySpawn.

## A new client shows up on the existing client
| -      | -                       | **Start of Packet #174** [Size: 4856]                                                                   |
| ------ | ----------------------- | ------------------------------------------------------------------------------------------------------- |
| SERVER | ChatMessage (0x03)      | Message="§eCamera joined the game.";                                                                    |
| SERVER | Chunk (0x33)            | x=-16; y=0; x=-64; sizeX=15; sizeY=127; sizeZ=15; Compressed Size=2216; Compressed Data=(Not included); |
| SERVER | NamedEntitySpawn (0x14) | EID=7; Username="Camera"; x=272; y=2355; z=272; Yaw=0; Pitch=0; Held Item=0;                            |
| SERVER | Chunk (0x33)            | x=0; y=0; x=-64; sizeX=15; sizeY=127; sizeZ=15; Compressed Size=2461; Compressed Data=(Not included);   |
| SERVER | EntityEquipment (0x05)  | EID=7; Slot=0; Item=-1; Damage=0;                                                                       |
| SERVER | EntityEquipment (0x05)  | EID=7; Slot=1; Item=-1; Damage=0;                                                                       |
| SERVER | EntityEquipment (0x05)  | EID=7; Slot=2; Item=-1; Damage=0;                                                                       |
| SERVER | EntityEquipment (0x05)  | EID=7; Slot=3; Item=-1; Damage=0;                                                                       |
| SERVER | EntityEquipment (0x05)  | EID=7; Slot=4; Item=-1; Damage=0;                                                                       |

# Chunk sending behavior
It appears that PreChunks are sent all at once, unlike chunks, which are sent one at a time every once in a while.
|-|-|**Start of Packet #821** [Size: 148]|
|-|-|-|
| SERVER | PreChunk (0x32) | x=-3; z=-4; Mode=0; |
| SERVER | PreChunk (0x32) | x=-3; z=-3; Mode=0; |
| SERVER | PreChunk (0x32) | x=-3; z=-2; Mode=0; |
| SERVER | PreChunk (0x32) | x=-3; z=-1; Mode=0; |
| SERVER | PreChunk (0x32) | x=-3; z=0; Mode=0; |
| SERVER | PreChunk (0x32) | x=-3; z=1; Mode=0; |
| SERVER | PreChunk (0x32) | x=-3; z=2; Mode=0; |
| SERVER | PreChunk (0x32) | x=4; z=-4; Mode=1; |
| SERVER | PreChunk (0x32) | x=4; z=-3; Mode=1; |
| SERVER | PreChunk (0x32) | x=4; z=-2; Mode=1; |
| SERVER | PreChunk (0x32) | x=4; z=-1; Mode=1; |
| SERVER | PreChunk (0x32) | x=4; z=0; Mode=1; |
| SERVER | PreChunk (0x32) | x=4; z=1; Mode=1; |
| SERVER | PreChunk (0x32) | x=4; z=2; Mode=1; |

# Crouching
## Initial assumptions
Going off of the wiki.vg article, crouching seems relatively straightforward. One'd assume that when an EntityAction tells the Server that the player is crouching, and then... well. There are a few trains of thought to follow along here. Lets go through each of them as I did too.
## Assumption #1: Send back an EntityAction
Since EntityAction already comes with the entity it's relevant for, surely forwarding it to the other clients is the answer here. Right? Nope. Turns out the Client can't handle EntityAction packets and disconnects if it receives one.

## Assumption #2: Send an Animation Packet
The next obvious choice. The wiki.vg page seems to explicitly mention animations 104 and 105 for crouching and uncrouching respectively. However, unfortunately, the client seems to not do anything with these values.

## Enough guessing, lets dig in
Using Wireshark captured two players on a small Server just spamming crouch. I then decoded the resulting file in [BetaPacketPlainTextifier](https://github.com/OfficialPixelBrush/BetaPacketPlainTextifier). After some digging, I discovered the following.
| Sender | Packet                | Data                                                                                       |
| ------ | --------------------- | ------------------------------------------------------------------------------------------ |
| -      | -                     | **Start of Packet #282** [Size: 40]                                                        |
| 43872  | EntityAction (0x13)   | EID=6; Action=2;                                                                           |
| 43872  | PlayerPosition (0x0B) | x=13.305773629900703; y=72.0; stance=73.58800000324845; z=-14.062330071969075; OnGround=1; |
| -      | -                     | **Start of Packet #283** [Size: 2]                                                         |
| 43888  | Player (0x0A)         | OnGround=1;                                                                                |
| -      | -                     | **Start of Packet #285** [Size: 8]                                                         |
| SERVER | EntityMetadata (0x28) | EID=6; Byte=2;                                                                             |

## Observations
The Server sends an EntityMetadata Packet. I thought those were only for mobs or similar. Turns out that this packet is also for transmitting the current status of players.

Additionally, it turns out the sent Byte acts as a Bitmask, as per this table.
| Bit | Responsibility |
| --- | -------------- |
| 0   | Crouching      |
| 1   | On Fire        |
| 2   | Sitting        |
All Bits after the first 3 seem to not be used for anything.