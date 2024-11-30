# STRP Structure

The `STRP` structure in the `.3di` file format represents a collection of strips, which are sequences of indices and vertices used for rendering parts of a 3D model. Each strip contains information about its material, geometry bounds, and rendering properties. There are two types of strips, differing in size and content: `Strp48` and `Strp68`.

## Structure Overview

### STRP Header

The `STRP` section begins with a header that specifies the number of strips and the size of each strip.

| Offset (Hex) | Size (Bytes) | Field Name       | Data Type | Description                                |
|--------------|--------------|------------------|-----------|--------------------------------------------|
| `0x00`       | 4            | `NumberOfStrips` | Int32     | Total number of strips in the collection   |
| `0x04`       | 4            | `StripSize`      | Int32     | Size of each strip in bytes (`48` or `68`) |
| **Total**    | **8 bytes**  |                  |           |                                            |

### Strip Structures

Following the header, there is an array of strips. Each strip can be either `Strp48` or `Strp68`, depending on the `StripSize` specified in the header.

#### Common Fields (First 48 bytes)

| Offset (Hex) | Size (Bytes) | Field Name          | Data Type   | Description                                                         |
|--------------|--------------|---------------------|-------------|---------------------------------------------------------------------|
| `0x00`       | 4            | `MaterialIndex`     | Int32       | Index of the material to use for this strip                         |
| `0x04`       | 4            | `IndexOffset`       | Int32       | Offset into the index buffer where this strip's indices start       |
| `0x08`       | 2            | `NumberOfIndices`   | Int16       | Number of indices used by this strip                                |
| `0x0A`       | 2            | `NumberOfTriangles` | Int16       | Number of triangles in this strip                                   |
| `0x0C`       | 4            | `StripOrList`       | Int32       | Indicates whether the strip is a strip (`0`) or a list (`1`)        |
| `0x10`       | 4            | `StartVertex`       | Int32       | Index of the first vertex used by this strip                        |
| `0x14`       | 4            | `NumberOfVertices`  | Int32       | Number of vertices used by this strip                               |
| `0x18`       | 4            | `MinX`              | Float32     | Minimum X coordinate of the strip's bounding box                    |
| `0x1C`       | 4            | `MinY`              | Float32     | Minimum Y coordinate of the strip's bounding box                    |
| `0x20`       | 4            | `MinZ`              | Float32     | Minimum Z coordinate of the strip's bounding box                    |
| `0x24`       | 4            | `MaxX`              | Float32     | Maximum X coordinate of the strip's bounding box                    |
| `0x28`       | 4            | `MaxY`              | Float32     | Maximum Y coordinate of the strip's bounding box                    |
| `0x2C`       | 4            | `MaxZ`              | Float32     | Maximum Z coordinate of the strip's bounding box                    |
| **Total**    | **48 bytes** |                     |             |                                                                     |

#### Additional Fields for Strp68 (20 bytes)

If `StripSize` is `68`, the strip is a `Strp68` and includes additional fields related to bone influences for skinned meshes.

| Offset (Hex) | Size (Bytes) | Field Name        | Data Type   | Description                                    |
|--------------|--------------|-------------------|-------------|------------------------------------------------|
| `0x30`       | 16           | `BoneTable`       | Byte[16]    | Array mapping local bone indices to actual bone indices |
| `0x40`       | 4            | `BoneTableLength` | Int32       | Length of the bone table (should be `16`)      |
| **Total**    | **20 bytes** |                   |             |                                                |

#### Total Size

- **Strp48**: 48 bytes (common fields only)
- **Strp68**: 68 bytes (common fields + bone data)

## Field Details

### Common Fields

- **`MaterialIndex`**
  - **Offset**: `0x00`
  - **Size**: 4 bytes
  - **Type**: Int32
  - **Description**: Index of the material used by this strip. This index refers to the material list defined elsewhere in the `.3di` file.

- **`IndexOffset`**
  - **Offset**: `0x04`
  - **Size**: 4 bytes
  - **Type**: Int32
  - **Description**: Offset into the index buffer where the indices for this strip begin.

- **`NumberOfIndices`**
  - **Offset**: `0x08`
  - **Size**: 2 bytes
  - **Type**: Int16
  - **Description**: Number of indices used by this strip.

- **`NumberOfTriangles`**
  - **Offset**: `0x0A`
  - **Size**: 2 bytes
  - **Type**: Int16
  - **Description**: Number of triangles formed by this strip.

- **`StripOrList`**
  - **Offset**: `0x0C`
  - **Size**: 4 bytes
  - **Type**: Int32
  - **Description**: Indicates whether the indices should be interpreted as a triangle strip (`0`) or a triangle list (`1`).

- **`StartVertex`**
  - **Offset**: `0x10`
  - **Size**: 4 bytes
  - **Type**: Int32
  - **Description**: Index of the first vertex used by this strip.

- **`NumberOfVertices`**
  - **Offset**: `0x14`
  - **Size**: 4 bytes
  - **Type**: Int32
  - **Description**: Number of vertices used by this strip.

- **`MinX`, `MinY`, `MinZ`**
  - **Offsets**: `0x18`, `0x1C`, `0x20`
  - **Sizes**: 4 bytes each
  - **Type**: Float32
  - **Description**: Minimum coordinates of the strip's axis-aligned bounding box.

- **`MaxX`, `MaxY`, `MaxZ`**
  - **Offsets**: `0x24`, `0x28`, `0x2C`
  - **Sizes**: 4 bytes each
  - **Type**: Float32
  - **Description**: Maximum coordinates of the strip's axis-aligned bounding box.

### Additional Fields for Strp68

- **`BoneTable`**
  - **Offset**: `0x30`
  - **Size**: 16 bytes
  - **Type**: Byte[16]
  - **Description**: A mapping from local bone indices (used in the vertices) to actual bone indices in the skeleton. This is used for skinned meshes to correctly apply bone transformations.

- **`BoneTableLength`**
  - **Offset**: `0x40`
  - **Size**: 4 bytes
  - **Type**: Int32
  - **Description**: Length of the bone table. Typically `16`.