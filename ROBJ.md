# ROBJ Structure

The `ROBJ` (Render Objects) structure in the `.3di` file format represents a collection of subobjects (nodes) that make up a 3D model's scene graph hierarchy. Each subobject, represented by the `SubObj` class, contains spatial and rendering information, including positions, parent relationships, and bounding volumes.

## Structure Overview

### ROBJ Header

The `ROBJ` section begins with a header specifying the number of subobjects and the size of each subobject entry.

| Offset (Hex) | Size (Bytes) | Field Name           | Data Type | Description                                            |
|--------------|--------------|----------------------|-----------|--------------------------------------------------------|
| `0x00`       | 4            | `NumberOfSubObjects` | Int32     | Total number of subobjects (nodes) in the model        |
| `0x04`       | 4            | `SubObjectByteSize`  | Int32     | Byte size of each subobject entry (expected to be 52)  |
| **Total**    | **8 bytes**  |                      |           |                                                        |

### SubObj Structure

Following the `ROBJ` header is an array of subobjects (`SubObj`), each of which has the following structure:

| Offset (Hex) | Size (Bytes) | Field Name             | Data Type   | Description                                                     |
|--------------|--------------|------------------------|-------------|-----------------------------------------------------------------|
| `0x00`       | 4            | `NumStrips`            | Int32       | Number of regular strips associated with this subobject         |
| `0x04`       | 4            | `NumAlphaStrips`       | Int32       | Number of alpha (special) strips associated with this subobject |
| `0x08`       | 4            | `ParentSubObject`      | Int32       | Index of the parent subobject in the scene graph hierarchy      |
| `0x0C`       | 12           | `RelativeLocation`     | Vector3     | Position relative to the parent subobject                       |
| `0x18`       | 12           | `AbsoluteLocation`     | Vector3     | Absolute position in the scene                                  |
| `0x24`       | 12           | `BoundingSphereCenter` | Vector3     | Center of the bounding sphere                                   |
| `0x30`       | 4            | `BoundingSphereRadius` | Float32     | Radius of the bounding sphere                                   |
| **Total**    | **52 bytes** |                        |             |                                                                 |

## Field Details

### ROBJ Header Fields

- **`NumberOfSubObjects`**
  - **Offset**: `0x00`
  - **Size**: 4 bytes
  - **Type**: 32-bit Integer
  - **Description**: The total number of subobjects (nodes) contained within the model. Each subobject represents a node in the scene graph hierarchy.

- **`SubObjectByteSize`**
  - **Offset**: `0x04`
  - **Size**: 4 bytes
  - **Type**: 32-bit Integer
  - **Description**: The size of each subobject entry in bytes. This value should be `52`, matching the size of the `SubObj` structure.

### SubObj Fields

- **`NumStrips`**
  - **Offset**: `0x00`
  - **Size**: 4 bytes
  - **Type**: 32-bit Integer
  - **Description**: The number of regular strips (e.g., triangle strips) associated with this subobject. For non-skinned models, this represents the actual number of strips used for rendering the subobject. For skinned models, the root node may contain the total number of strips for the entire model, while child nodes typically have this set to zero.

- **`NumAlphaStrips`**
  - **Offset**: `0x04`
  - **Size**: 4 bytes
  - **Type**: 32-bit Integer
  - **Description**: The number of alpha (special) strips associated with this subobject. These strips may require special rendering techniques, such as transparency. Similar to `NumStrips`, for non-skinned models, this is per subobject. For skinned models, the root node may contain the total number of alpha strips, and child nodes typically have this set to zero.

- **`ParentSubObject`**
  - **Offset**: `0x08`
  - **Size**: 4 bytes
  - **Type**: 32-bit Integer
  - **Description**: The index of the parent subobject in the scene graph hierarchy. For the root node, this might be `-1` or the node's own index.

- **`RelativeLocation`**
  - **Offset**: `0x0C`
  - **Size**: 12 bytes
  - **Type**: Vector3 (3 × Float32)
  - **Description**: The position of this subobject relative to its parent node.

- **`AbsoluteLocation`**
  - **Offset**: `0x18`
  - **Size**: 12 bytes
  - **Type**: Vector3 (3 × Float32)
  - **Description**: The absolute position of this subobject in the scene. This is typically pre-calculated for efficiency.

- **`BoundingSphereCenter`**
  - **Offset**: `0x24`
  - **Size**: 12 bytes
  - **Type**: Vector3 (3 × Float32)
  - **Description**: The center of the bounding sphere for this subobject, used for culling and spatial partitioning during rendering.

- **`BoundingSphereRadius`**
  - **Offset**: `0x30`
  - **Size**: 4 bytes
  - **Type**: Float32
  - **Description**: The radius of the bounding sphere for this subobject.
