# NovaLogic `.til` File Format

This document describes the file structure for `.til` files. Each `.til` file contains a header followed by a series of tile entries.

---

## File Header

| Offset (bytes) | Field       | Size (bytes) | Description                                                                      |
|---------------:|------------:|-------------:|:---------------------------------------------------------------------------------|
| 0              | Signature   | 4            | Must be the ASCII string `"0lit"`.                                               |
| 4              | TileCount   | 4 (int32)    | Number of tile entries in the file.                                              |
| 8              | TotalSize   | 4 (int32)    | Total size of the file data (value usage may vary, but it is read and stored).   |
| 12             | UsageFlags  | 4 (int32)    | Probably always 0                                                                |

---

## Tile Entries

Following the 16-byte header, the file contains `TileCount` tile entries in sequence. Each tile entry is structured as follows:

| Field      | Size (bytes) | Type  | Description                                                 |
|-----------:|-------------:|:-----:|:------------------------------------------------------------|
| X          | 4            | Fixed | The X coordinate, stored as a fixed-point number, read as a `double`.  |
| Y          | 4            | Fixed | The Y coordinate, stored as a fixed-point number, read as a `double`.  |
| TileIndex  | 4 (int32)    | Int32 | The tile index used to reference a particular tile graphic. |

---

## Structure

1. **Read Header**
   - Read 4 bytes for the signature (`"0lit"`).
   - Read 4 bytes for the tile count (int32).
   - Read 4 bytes for the total size (int32).
   - Read 4 bytes for usage flags (int32) — probably always `0`.

2. **Read Tiles**
   - For each tile (repeated `TileCount` times):
     1. Read X as a fixed-point number.
     2. Read Y as a fixed-point number.
     3. Read the tile index as int32.

3. **Store or Process**  
   - Each tile is stored (in this code) as a `MapTile` (with `float X`, `float Y`, and `int TileIndex`).

