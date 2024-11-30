# VERT Structure

The `VERT` structure in the `.3di` file format represents the vertex data of a 3D model. It contains information about each vertex, including position, normals, texture coordinates, and optional data such as bone weights for skinned meshes and tangents for advanced lighting effects.

## Structure Overview

The `VERT` section begins with a header that specifies the number of vertices, the size of each vertex, and a flag that indicates the type of vertex data included. Following the header is an array of vertices, where each vertex's structure depends on the flags set.

### Data Layout

| Offset (Hex) | Size (Bytes) | Field Name      | Data Type | Description                                            |
|--------------|--------------|-----------------|-----------|--------------------------------------------------------|
| `0x00`       | 4            | `NumVerts`      | Int32     | Number of vertices                                     |
| `0x04`       | 4            | `VertSizeOf`    | Int32     | Size of each vertex in bytes                           |
| `0x08`       | 4            | `Flag`          | Int32     | Flags indicating vertex attributes (skinned, tangents) |
| **Total**    | **12 bytes** |                 |           |                                                        |

### Vertex Flags

The `Flag` field determines the structure of each vertex:

- **Skinned Mesh Indicator**: Bit `0x40` (64 in decimal)
  - If set, vertices include bone weights and influences.
- **Tangents Included**: Bit `0x14` (20 in decimal)
  - If set, vertices include tangent and bitangent vectors.

### Vertex Structures

Based on the flags, vertices can have one of the following structures:

1. **Simple Vertex**
   - For static meshes without tangents.
   - **Size**: 40 bytes

2. **Simple Skinned Vertex**
   - For skinned meshes without tangents.
   - **Size**: 56 bytes

3. **Advanced Vertex**
   - For static meshes with tangents.
   - **Size**: 64 bytes

4. **Advanced Skinned Vertex**
   - For skinned meshes with tangents.
   - **Size**: 80 bytes

#### Simple Vertex (40 bytes)

| Offset (Hex) | Size (Bytes) | Field Name          | Data Type    | Description                |
|--------------|--------------|---------------------|--------------|----------------------------|
| `0x00`       | 12           | `Position`          | 3 × Float32  | XYZ position of the vertex |
| `0x0C`       | 12           | `Normal`            | 3 × Float32  | Normal vector              |
| `0x18`       | 8            | `TextureCoordinate0`| 2 × Float32  | Primary texture coordinates|
| `0x20`       | 8            | `TextureCoordinate1`| 2 × Float32  | Secondary texture coordinates|
| **Total**    | **40 bytes** |                     |              |                            |

#### Simple Skinned Vertex (56 bytes)

| Offset (Hex) | Size (Bytes) | Field Name          | Data Type         | Description                     |
|--------------|--------------|---------------------|-------------------|---------------------------------|
| `0x00`       | 12           | `Position`          | 3 × Float32       | XYZ position of the vertex      |
| `0x0C`       | 12           | `BoneWeights`       | 3 × Float32       | Weights for bone influences     |
| `0x18`       | 4            | `BoneInfluences`    | 4 × UInt8         | Indices of influencing bones    |
| `0x1C`       | 12           | `Normal`            | 3 × Float32       | Normal vector                   |
| `0x28`       | 8            | `TextureCoordinate0`| 2 × Float32       | Primary texture coordinates     |
| `0x30`       | 8            | `TextureCoordinate1`| 2 × Float32       | Secondary texture coordinates   |
| **Total**    | **56 bytes** |                     |                   |                                 |

#### Advanced Vertex (64 bytes)

| Offset (Hex) | Size (Bytes) | Field Name          | Data Type    | Description                |
|--------------|--------------|---------------------|--------------|----------------------------|
| `0x00`       | 12           | `Position`          | 3 × Float32  | XYZ position of the vertex |
| `0x0C`       | 12           | `Normal`            | 3 × Float32  | Normal vector              |
| `0x18`       | 8            | `TextureCoordinate0`| 2 × Float32  | Primary texture coordinates|
| `0x20`       | 8            | `TextureCoordinate1`| 2 × Float32  | Secondary texture coordinates|
| `0x28`       | 12           | `Tangent`           | 3 × Float32  | Tangent vector             |
| `0x34`       | 12           | `Bitangent`         | 3 × Float32  | Bitangent vector           |
| **Total**    | **64 bytes** |                     |              |                            |

#### Advanced Skinned Vertex (80 bytes)

| Offset (Hex) | Size (Bytes) | Field Name          | Data Type         | Description                     |
|--------------|--------------|---------------------|-------------------|---------------------------------|
| `0x00`       | 12           | `Position`          | 3 × Float32       | XYZ position of the vertex      |
| `0x0C`       | 12           | `BoneWeights`       | 3 × Float32       | Weights for bone influences     |
| `0x18`       | 4            | `BoneInfluences`    | 4 × UInt8         | Indices of influencing bones    |
| `0x1C`       | 12           | `Normal`            | 3 × Float32       | Normal vector                   |
| `0x28`       | 8            | `TextureCoordinate0`| 2 × Float32       | Primary texture coordinates     |
| `0x30`       | 8            | `TextureCoordinate1`| 2 × Float32       | Secondary texture coordinates   |
| `0x38`       | 12           | `Tangent`           | 3 × Float32       | Tangent vector                  |
| `0x44`       | 12           | `Bitangent`         | 3 × Float32       | Bitangent vector                |
| **Total**    | **80 bytes** |                     |                   |                                 |

## Field Details

### Header Fields

- **`NumVerts`**
  - **Offset**: `0x00`
  - **Size**: 4 bytes
  - **Type**: 32-bit Integer
  - **Description**: The total number of vertices in the vertex array.

- **`VertSizeOf`**
  - **Offset**: `0x04`
  - **Size**: 4 bytes
  - **Type**: 32-bit Integer
  - **Description**: The size of each vertex in bytes. This should match the size of the vertex structure determined by the flags.

- **`Flag`**
  - **Offset**: `0x08`
  - **Size**: 4 bytes
  - **Type**: 32-bit Integer (Bitfield)
  - **Description**: A bitfield indicating vertex attributes:
    - **Skinned**: Bit `0x40` (64)
    - **Has Tangents**: Bit `0x14` (20)

### Common Vertex Fields

- **`Position`**
  - **Type**: Vector3 (3 × Float32)
  - **Description**: The XYZ position of the vertex in 3D space.

- **`Normal`**
  - **Type**: Vector3 (3 × Float32)
  - **Description**: The normal vector at the vertex, used for lighting calculations.

- **`TextureCoordinate0`**
  - **Type**: Vector2 (2 × Float32)
  - **Description**: The primary texture coordinates (U, V) for the vertex.

- **`TextureCoordinate1`**
  - **Type**: Vector2 (2 × Float32)
  - **Description**: The secondary texture coordinates, if used.

### Additional Fields for Skinned Vertices

- **`BoneWeights`**
  - **Type**: Vector4 (4 × Float32)
  - **Description**: Weights for up to four bone influences on the vertex. The fourth component is often zero.

- **`BoneInfluences`**
  - **Type**: Vector4 (4 × UInt8)
  - **Description**: Indices of the bones influencing the vertex.

### Additional Fields for Vertices with Tangents

- **`Tangent`**
  - **Type**: Vector3 (3 × Float32)
  - **Description**: The tangent vector at the vertex, used for advanced lighting effects like normal mapping.

- **`Bitangent`**
  - **Type**: Vector3 (3 × Float32)
  - **Description**: The bitangent vector at the vertex, complementing the tangent and normal vectors.

## Deserialization Logic

When deserializing the `VERT` structure:

1. **Read Header**:
   - Read `NumVerts` (4 bytes)
   - Read `VertSizeOf` (4 bytes)
   - Read `Flag` (4 bytes)

2. **Determine Vertex Type**:
   - **Skinned**: If `(Flag & 0x40) != 0`
   - **Has Tangents**: If `(Flag & 0x14) != 0`

3. **Validate Vertex Size**:
   - Ensure that `VertSizeOf` matches the expected size for the determined vertex type.

4. **Read Vertices**:
   - Loop `NumVerts` times.
   - For each vertex, read the fields according to its structure