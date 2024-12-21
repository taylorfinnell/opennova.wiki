# NovaLogic `.CPT` File Format (Work in Progress)

> **Note**: This is a **work in progress** summary of the `.CPT` file structure as inferred from partial reverse engineering. Not all details are confirmed.

---

## High-Level Layout

A `.CPT` file appears to include:
1. **File Header** (fixed size, 0xA0 bytes)
2. **One or More Chunks** of various types (recognized names include `POLY`, `CDEP`, `DPTH`).  

The file is processed chunk by chunk until an apparent end marker (`0x00 0x00 0x00 0x00`) is reached.

---

## 1. File Header

The header is **0xA0 (160) bytes** in total.  
Its content is not fully understood—only that the code reads these 160 bytes at the beginning.  

Potentially, the header might store metadata or placeholders related to terrain or geometry.

---

## 2. Chunks

After the header, multiple named chunks follow. Some known chunk types:

1. **`POLY`**  
   - Contains one or more **quad tree nodes**, each with geometry data (vertices and triangle strips).
   - The code in question processes about **341** nodes (the exact count may be hardcoded or derived from the data).
2. **`CDEP`**  
   - A **depth map** chunk for certain games (e.g., Joint Operations, Delta Force Xtreme).
   - Typically has a **4096 x 256** dimension, read in specialized ways.
3. **`DPTH`**  
   - Another **depth map** chunk used by other NovaLogic games (e.g., Black Hawk Down).
   - Typically has a **1024 x 1024** dimension, or at least the code reading it expects to process 0x200000 (2,097,152) bytes for a 1024×1024 short array.

Each chunk begins with a **4-byte ASCII magic** (e.g., `POLY`, `CDEP`, `DPTH`). Unrecognized chunk names are skipped or logged.

Following the chunk name, each chunk has its own internal structure specific to that type.

### End-of-File Chunk
When a **4-byte sequence of zeroes** (`0x00 0x00 0x00 0x00`) is encountered, parsing stops. This likely indicates no more chunks are present.

---

## Chunk Details

### `POLY` Chunk

Inside a `POLY` chunk, the data typically represents **quad tree nodes**. Each node consists of:

1. **Node Header**  
   - Includes:
     - `sectorX` and `sectorY` (10 bits each)
     - `numVertices` (16 bits)
     - `vertBitSize` (4 bits)
     - `numStrips` (7 bits)
     - `isFlagged` (1 bit)
     - `stripChunkSize` (8 bits)
   - These values define how the node’s geometry data is laid out.

2. **Vertices**  
   - Count: `numVertices`.
   - Each vertex:
     - Two **bit-packed** coordinates (`x` and `y`) within `vertBitSize`.
     - A **Z** value derived from a depth map (e.g., `DepthMap[idx] / 256.0f`).

3. **Strips**  
   - Count: `numStrips`.
   - Each strip includes:
     - Some bit lengths (`numBits`, `stripVertCount`, a `flagged` bit).
     - A loop that reads indices in small chunks, based on `stripChunkSize`.
     - The final result is a list of indices forming a **triangle strip** or similar polygon mesh.

### `CDEP` Chunk

- Appears in certain games’ `.CPT` files for **depth map** data.  
- Expected dimensions: **4096 x 256**.  
- Internally, the bit stream is read in blocks (e.g., a 16-bit for width, 16-bit for height, etc.), then uses small bit fields to reconstruct the final `DepthMap` array of `short` values.

### `DPTH` Chunk

- Another style of **depth map** chunk used by different NovaLogic titles.  
- The parser reads **0x200000 (2 MB)** of data (1024×1024 shorts = 1,048,576 × 2 bytes).  
- Each 16-bit value presumably corresponds to a height/depth. A subsequent process may sum or transform these values before storing them into the final depth map array.

---

## Example of Depth Map Data

Regardless of the chunk name (`CDEP` or `DPTH`), the end result is a two-dimensional array (`DepthMap`) of 16-bit values.  
This data is later used to compute vertex Z-coordinates in the `POLY` chunk(s).

---

## Summary

1. **Header (0xA0 bytes)** – Preliminary data, usage unclear.
2. **Chunks** – Each has a 4-byte ASCII identifier:
   - **`POLY`** – Contains quad tree node geometry: 
     - Node header + vertices + triangle strips.
     - Ties into a depth map for `Z` coordinates.
   - **`CDEP`** – Depth map chunk (e.g., 4096×256).
   - **`DPTH`** – Depth map chunk (1024×1024).
   - Unknown chunk names are either skipped or not handled by current code.
3. **End Marker** – A 4-byte zero block signals no more chunks.

Because `.CPT` is partially reverse-engineered, many exact purposes and relationships remain speculative. Future analysis may refine understanding of the header data, chunk layouts, and any additional chunk types.
