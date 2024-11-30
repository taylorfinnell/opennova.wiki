# INDX Structure

The `INDX` structure represents an index buffer in the `.3di` file format. It contains information about the indices used to define the order in which vertices are rendered to form the faces of a 3D model.

## Structure Overview

| Offset (Hex) | Size (Bytes)    | Field Name      | Data Type         | Description                                                     |
|--------------|-----------------|-----------------|-------------------|-----------------------------------------------------------------|
| `0x00`       | 4               | `NumberOfIndices` | Int32             | The total number of indices in the index buffer                 |
| `0x04`       | 4               | `IndexSize`     | Int32             | Size of each index entry in bytes (expected to be 2 bytes)      |
| `0x08`       | `NumberOfIndices` × `IndexSize` | `Indices`       | Array of UInt16 | The list of indices defining the mesh's faces                   |
| **Total**    | `8 + (NumberOfIndices × IndexSize)` bytes |                 |                   |                                                                 |

## Field Details

### `NumberOfIndices`

- **Offset**: `0x00`
- **Size**: 4 bytes
- **Type**: 32-bit Integer
- **Description**: Specifies the total number of indices present in the index buffer. This determines how many index entries will be read in the subsequent data.

### `IndexSize`

- **Offset**: `0x04`
- **Size**: 4 bytes
- **Type**: 32-bit Integer
- **Description**: Indicates the size of each index in bytes. For this format, it is expected to be `2`, corresponding to a 16-bit unsigned integer (`UInt16`). If the value differs, it may indicate an unexpected format or version.

### `Indices`

- **Offset**: `0x08`
- **Size**: `NumberOfIndices` × `IndexSize` bytes
- **Type**: Array of UInt16
- **Description**: The list of indices that define the order in which vertices are connected to form the faces of the 3D model. Each index references a vertex in the vertex buffer.
