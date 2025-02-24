# player.dat
Player data is saved in the form of `player.dat` files which reside inside the `player/` folder.
These files are usually [gzip](https://www.rfc-editor.org/rfc/rfc1952) compressed, NBT-formatted files that contain all information about the player whose username is equal to the files filename.

Interesting of note is that a players inventory is not saved onto disk in the same order as its sent to clients. For whatever reason, on the server-side, the hotbar is last in the Inventory, while in the NBT file its first.

A way to convert between these differences is with the following code taken from [PixNBT](https://github.com/OfficialPixelBrush/pixnbt).
```cpp
int8_t NbtConvertToSlot(int8_t slot) {
    // Hotbar slots in NBT
    if (slot >= 36 && slot <= 44) {
        return slot - 36;
    }
    // Hotbar slots in GUI
    if (slot >= 0 && slot <= 8) {
        return slot + 36;
    }
    // Preserve main inventory slots (9-35)
    return slot;
}
```


# Regions