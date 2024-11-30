# RMDL (Render Model) Structure

The `RMDL` (Render Model) structure defines properties related to rendering a 3D model in the `.3di` file format. It specifies the render function used, the number of objects within the model, and an unknown field that may represent additional flags or data.

## Structure Overview

| Offset (Hex) | Size (Bytes) | Field Name       | Data Type        | Description                                         |
|--------------|--------------|------------------|------------------|-----------------------------------------------------|
| `0x00`       | 4            | `RenderFunction` | String (4 bytes) | Identifier for the render function to be used       |
| `0x04`       | 4            | `Unknown1`       | Int32            | Unknown purpose (possibly flags or additional data) |
| `0x08`       | 4            | `NumObjects`     | Int32            | Number of objects contained within the model        |
| **Total**    | **12 bytes** |                  |                  |                                                     |

## Field Details

### `RenderFunction`

- **Offset**: `0x00`
- **Size**: 4 bytes
- **Type**: Fixed-length string
- **Description**: A 4-character string that identifies the render function or technique to be used for this model. This could correspond to specific rendering behaviors or shaders within the application.

### `Unknown1`

- **Offset**: `0x04`
- **Size**: 4 bytes
- **Type**: 32-bit Integer
- **Description**: The purpose of this field is currently unknown. It may represent flags, versioning information, or other data relevant to rendering. Further analysis is needed to determine its exact role.

### `NumObjects`

- **Offset**: `0x08`
- **Size**: 4 bytes
- **Type**: 32-bit Integer
- **Description**: Specifies the number of objects (e.g., meshes or sub-models) contained within this render model. This value should be greater than zero.
