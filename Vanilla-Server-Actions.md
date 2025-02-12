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
