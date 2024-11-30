# GHDR (Global Header) Structure

The `GHDR` (Global Header) structure defines general properties of a 3D model in the `.3di` file format. It includes metadata such as the model's name, mesh type, level of detail information, and the maximum distance for the highest level of detail (LOD).

## Structure Overview

| Offset (Hex) | Size (Bytes) | Field Name       | Data Type         | Description                                                      |
|--------------|--------------|------------------|-------------------|------------------------------------------------------------------|
| `0x00`       | 16           | `ModelName`      | String (16 bytes) | Name of the model (null-terminated, padded with zeros if needed) |
| `0x10`       | 4            | `MeshType`       | Int32 (Enum)      | Type of mesh (`0`: INVALID, `1`: BASIC, `2`: SKINNED)            |
| `0x14`       | 4            | `NumLODs`        | Int32             | Number of Levels of Detail (LODs) available                      |
| `0x18`       | 4            | `MaxLodDistance` | Fixed-Point Int32 | Maximum LOD distance (divide by 65,536 to get float value)       |
| **Total**    | **28 bytes** |                  |                   |                                                                  |

## Field Details

### `ModelName`

- **Offset**: `0x00`
- **Size**: 16 bytes
- **Type**: Fixed-length string
- **Description**: The name of the model, stored as a 16-byte string. It is null-terminated and padded with null characters (`'\0'`) if shorter than 16 bytes. When reading, trim any trailing null characters.

### `MeshType`

- **Offset**: `0x10`
- **Size**: 4 bytes
- **Type**: 32-bit Integer (Enum)
- **Description**: Specifies the type of mesh. Possible values are:
  - `0`: `INVALID`
  - `1`: `BASIC`
  - `2`: `SKINNED`