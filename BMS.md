# NovaLogic `.BMS` File Format (Work in Progress)

> **Note**: The following information is based on partial reverse engineering of the `.BMS` file structure. The data layout is **still a work in progress** and may contain **incomplete or speculative** details. Use this documentation with caution.

---

## High-Level Layout

A typical `.BMS` file appears to follow this structure:

1. **Header** (variable-length strings and several known fields)
2. **Weapon Loadout Data** (length defined in Header)
3. **Markers** (each item is `ItemType.Marker`)
4. **Decorations** (each item is `ItemType.Building`)
5. **Items** (each item is `ItemType.Item`)
6. **Organics** (each item is `ItemType.Organic`)
7. **0x4400 Byte Block** (purpose unknown)
8. **32 Records of 20 Bytes Each** (purpose unknown)
9. **Bounding Boxes** (count unknown until read)
10. **Events** (each 24 bytes)
11. **Triggers** (each 32 bytes)
12. **Actions** (each 32 bytes)

---

## 1. Header

The **Header** begins with a 4-byte ASCII magic (e.g., `"BMS "`), and is followed by multiple **fixed-length string** fields plus several **uint** or **ushort** fields.

| Field                                    | Size        | Description                                                                      |
|:-----------------------------------------|:-----------:|:---------------------------------------------------------------------------------|
| **Magic**                                | 4 bytes     | ASCII: usually `"BMS "` (checked via `StartsWith("BMS")`).                       |
| **MissionName**                          | 16 bytes    | String (fixed-length).                                                           |
| **Unk1**                                 | 16 bytes    | String (fixed-length).                                                           |
| **Author**                               | 16 bytes    | String (fixed-length).                                                           |
| **Unk2**                                 | 16 bytes    | String (fixed-length).                                                           |
| **Terrain**                              | 16 bytes    | String (fixed-length). Specifies the terrain.                                    |
| **Unk3**                                 | 32 bytes    | String (fixed-length). Purpose not yet known.                                    |
| **DefaultStr**                           | 16 bytes    | String (fixed-length).                                                           |
| **Unk4**                                 | 32 bytes    | String (fixed-length).                                                           |
| **NumItems**                             | 4 bytes     | `uint32` count of "Items" (ItemType.Item).                                       |
| **NumBuildings**                         | 4 bytes     | `uint32` count of "Decorations" (ItemType.Building).                             |
| **NumMarkers**                           | 4 bytes     | `uint32` count of "Markers" (ItemType.Marker).                                   |
| **NumPeople**                            | 4 bytes     | `uint32` count of "Organics" (ItemType.Organic).                                 |
| **UnkNumOfSomethingProbably**            | 4 bytes     | `uint32` - usage unknown.                                                        |
| **Unk5**                                 | 36 bytes    | String (fixed-length).                                                           |
| **SomeString**                           | 16 bytes    | String (fixed-length).                                                           |
| **Unk6**                                 | 44 bytes    | String (fixed-length).                                                           |
| **TerrainTile**                          | 16 bytes    | String (fixed-length). Possibly references a terrain tile or tile set.           |
| **Unk7**                                 | 282 bytes   | String (fixed-length).                                                           |
| **WeaponLoadoutChunkLen**               | 2 bytes     | `ushort`, length of the first part of the loadout block.                         |
| **Unk8**                                 | 2 bytes     | `ushort`, purpose unknown.                                                       |
| **MoreWeaponChunkLen**                   | 2 bytes     | `ushort`, additional length for the loadout block.                               |
| **Unk9**                                 | 32 bytes    | String (fixed-length). Purpose unknown.                                          |

### Loadout Data

- **Size**: `WeaponLoadoutChunkLen + MoreWeaponChunkLen`  
- **Contents**: Not fully understood. Possibly weapon or gear data used by the game.

---

## 2. Markers

- **Count**: `NumMarkers` from the header.
- **Structure**: Each entry is parsed as an `Item` (with `ItemType.Marker`).

**Item** fields for Markers are the same as for other item types (documented below).

---

## 3. Decorations (Buildings)

- **Count**: `NumBuildings` from the header.
- **Structure**: Each entry is parsed as an `Item` (with `ItemType.Building`).

---

## 4. Items

- **Count**: `NumItems` from the header.
- **Structure**: Each entry is parsed as an `Item` (with `ItemType.Item`).

---

## 5. Organics (People)

- **Count**: `NumPeople` from the header.
- **Structure**: Each entry is parsed as an `Item` (with `ItemType.Organic`).

---

## 6. 0x4400-Byte Block

After all items (markers, buildings, items, organics) are read, the parser reads a **block of `0x4400` (17,920) bytes**.  
Usage is **unknown**.

---

## 7. 32 Records of 20 Bytes Each

- A fixed count of **32** records.
- Each record is **20 bytes** in size.
- Purpose unknown. 

---

## 8. Bounding Boxes

- The code then reads a **4-byte integer** (count).
- Each bounding box is **36 bytes** in size.
- The parser repeats reading 36-byte blocks `count` times.  
- Purpose unknown. Possibly used for environment collision or item bounding data.

---

## 9. Events, Triggers, Actions

Following the bounding boxes, the file has three **4-byte integers**:

1. **Events Count**  
2. **Triggers Count**  
3. **Actions Count**

Then, the parser reads:
- **Events**: Each event is **24 bytes**.  
- **Triggers**: Each trigger is **32 bytes**.  
- **Actions**: Each action is **32 bytes**.

### Event (24 bytes)
All 24 bytes are stored in a raw format (purpose unknown).

### Trigger (32 bytes)
All 32 bytes are stored in a raw format.

### ActionRecord (32 bytes)
All 32 bytes are stored in a raw format.

---

## Item Structure (60+ bytes)

Every `Item` record (Markers, Buildings, Items, Organics) is read with the following fields (some are guesses about usage):

| Field               | Size (bytes) | Type    | Description                                                                     |
|:--------------------|:------------:|:-------:|:--------------------------------------------------------------------------------|
| **Id**             | 2            | Int16   | Possibly an ID or index.                                                        |
| **Unk**            | 2            | Int16   | Unknown.                                                                        |
| **Unk1**           | 2            | Int16   | Unknown.                                                                        |
| **Unk2**           | 2            | Int16   | Unknown.                                                                        |
| **Id2**            | 2            | Int16   | Possibly a secondary ID.                                                        |
| **Unk3**           | 2            | Int16   | Unknown.                                                                        |
| **Unk4**           | 4            | Int32   | Unknown.                                                                        |
| **X**              | 8 (2x Int16) | Double  | Position in X, read via `ReadFixedPoint` (16 bits for integer, 16 bits fraction). |
| **Y**              | 8 (2x Int16) | Double  | Position in Y, likewise.                                                        |
| **Z**              | 8 (2x Int16) | Double  | Position in Z, likewise.                                                        |
| **WpDistance**     | 2            | Int16   | Unknown. Possibly "waypoint distance" or similar.                               |
| **Unk5**           | 2            | Int16   | Unknown.                                                                        |
| **WAccuracy1**     | 2            | Int16   | Possibly some "weapon accuracy" setting.                                        |
| **Unk6**           | 2            | Int16   | Unknown.                                                                        |
| **WAccuracy2**     | 2            | Int16   | Another "weapon accuracy" field.                                                |
| **Unk7**           | 2            | Int16   | Unknown.                                                                        |
| **MaxAttackDistance** | 2         | Int16   | Unknown.                                                                        |
| **Unk8**           | 2            | Int16   | Unknown.                                                                        |
| **EDistances**     | 2            | Int16   | Unknown. Possibly "engagement distance"?                                        |
| **Unk9**           | 2            | Int16   | Unknown.                                                                        |
| **Unk10**          | 4            | Int32   | Unknown.                                                                        |
| **MaybePerception2**  | 2         | Int16   | Possibly a "perception" setting.                                               |
| **MaybePerfectionist2** | 2       | Int16   | Unknown, naming guessed from code.                                             |
| **Yaw**            | 2            | Int16   | Possibly rotation around Y-axis (heading).                                      |
| **Pitch**          | 2            | Int16   | Possibly rotation around X-axis.                                               |
| **Roll**           | 2            | Int16   | Possibly rotation around Z-axis.                                               |
| **Unk12**          | 2            | Int16   | Unknown.                                                                        |
| **CrouchTimer**    | 2            | Int16   | Possibly a timer for crouching (AI?).                                          |
| **ShootTimer**     | 2            | Int16   | Possibly a timer for shooting (AI?).                                           |
| **Unk13**          | 2            | Int16   | Unknown.                                                                        |
| **Attention**      | 2            | Int16   | Unknown. Possibly an AI awareness setting.                                     |
| **Unk15**          | 4            | Int32   | Unknown.                                                                        |
| **Unk16**          | 4            | Int32   | Unknown.                                                                        |
| **Obliqueness**    | 2            | Int16   | Unknown.                                                                        |
| **Unk18**          | 2            | Int16   | Unknown.                                                                        |
| **Unk19**          | 4            | Int32   | Unknown.                                                                        |
| **Unk20**          | 4            | Int32   | Unknown.                                                                        |
| **AdvanceTimer**   | 2            | Int16   | Another timing parameter (AI?).                                                |
| **Unk21**          | 2            | Int16   | Unknown.                                                                        |
| **Unk22**          | 4            | Int32   | Unknown.                                                                        |
| **Unk23**          | 4            | Int32   | Unknown.                                                                        |
| **Name1**          | 8 bytes      | String  | Possibly object type or reference.                                             |
| **Name2**          | 8 bytes      | String  | Possibly object type or reference.                                             |
| **GenString**      | 4 bytes      | String  | Another short string.                                                          |
| **Pad**            | 48 bytes     | Byte[]  | Padding or unknown additional data.                                            |
