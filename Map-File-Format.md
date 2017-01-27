This page aims to document the format of `.map` files, as used by Terraria. It is based on reverse engineering the closed-source software; this Wiki page aims to offer protection from accidentially recreating the original source code. By documenting the file format ahead of time here, one shouldn't have to refer to the original source while writing project code.

The relevant functions in Terraria for saving and loading map files are `Terraria.Map.WorldMap.Save()` and `Terraria.Map.WorldMap.Load()`.

---

### Header (version 1.3.4.4)

Type | Description
-----|-------------
DWORD|File format version `0xBC`
`char[7]`|Magic `"relogic"`
`uint8`|Magic `0x01` (map file)
`uint32`|Revision
`uint64`|Is favorite?
string|World name
`int32`|World ID
`int32`|Height
`int32`|Width
`int16`|Number of [tiles](http://terraria.gamepedia.com/Tile_IDs) `467`
`int16`|Number of [walls](http://terraria.gamepedia.com/Wall_IDs) `231`
`int16`|Number of liquids `3`
`int16`|Number of sky shades? `256`
`int16`|Number of dirt types? `256`
`int16`|Number of rock types? `256`
bit array|\<Tile ID count> bits (least significant first) indicating if there are multiple options for a tile ID. Zero-padded to BYTE alignment.
bit array|\<Wall ID count> bits (least significant first) indicating if there are multiple options for a wall ID. Zero-padded to BYTE alignment.
`int8[]`|For each tile ID with multiple options, in sequence, the number of options is recorded.
`int8[]`|For each wall ID with multiple options, in sequence, the number of options is recorded.

### Data (Zlib DEFLATE-compressed data)
Actual map data is encoded as a stream of variable-size structures, and has an implementation of RLE in order to reduce file size.

First, a single byte is read; this byte acts as a set of flags for the structure's data:
* Bit 0: Color exists for this structure (color is `0` if it doesn't exist)
* Bits 1..3: Tile classification:

 Bits | Classification
------|----------------
`000b`| Unknown
`001b`| Tile
`010b`| Wall
`011b`| Water
`100b`| Lava
`101b`| Honey
`110b`| Sky or Hell
`111b`| Dirt or Rock

* Bit 4: Tile type field is WORD-sized (BYTE otherwise, assuming existance)
* Bit 5: Tile light level was saved (assume 255 otherwise, unless Unknown tile type)
* Bit 6: RLE size exists as a BYTE
* Bit 7: RLE size exists as a WORD

Then, if it exists, the color ID for the tile is read. It is a BYTE, but left-shifted by one (the low bit doesn't appear to be utilized at this time).

Then, if the map tile classification is either a tile, wall, dirt, or rock, a BYTE or WORD (depending on flags) is read to better specify the map tile type.

Then, if the light level is saved, it is read (as a BYTE).

Then, if a RLE count is saved, it is read (BYTE or WORD).

Finally, if RLE was used, the light level was saved, and the tile isn't Unknown, a number of extra BYTEs are read, corresponding to the light level for each RLE-duplicated tile, in order.


Map data is read from left to right, top to bottom.