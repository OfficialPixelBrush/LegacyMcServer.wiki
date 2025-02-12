The Protocol used by BetrockServer tries to be compatible with Notchian (Vanilla) Minecraft Beta 1.7.3 clients. This page will just contain further info for clarity.

For more information, please refer to
- [beta-wiki by mudkipdev](https://github.com/mudkipdev/beta-wiki)
- [wiki.vg (Now part of the Minecraft Wiki)](https://minecraft.wiki/w/Minecraft_Wiki:Projects/wiki.vg_merge/Protocol?oldid=2769758)

# Entity Relative Move (0x1F)
This packet is sent, even if the relevant entity has not moved at all.

Example:
`1f 00 00 06 05 00 00 00`
- EntityID (integer)
- Relative movement as byte-packed x,y,z
