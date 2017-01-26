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
`int16`|Number of liquids? `3`
`int16`|Number of sky shades? `256`
`int16`|Number of dirt shades? `256`
`int16`|Number of rock shades? `256`
bit array|\<Tile ID count> bits (least significant first) indicating if there are multiple options for a tile ID. Zero-padded to BYTE alignment.
bit array|\<Wall ID count> bits (least significant first) indicating if there are multiple options for a wall ID. Zero-padded to BYTE alignment.
`int8[]`|For each tile ID with multiple options, in sequence, the number of options is recorded.
`int8[]`|For each wall ID with multiple options, in sequence, the number of options is recorded.

### Data (Zlib DEFLATE-compressed data)
TODO