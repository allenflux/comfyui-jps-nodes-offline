# JPS Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Multiply Float Float (JPS)](#node-11) | `Multiply Float Float (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Multiply Int Float (JPS)](#node-12) | `Multiply Int Float (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Multiply Int Int (JPS)](#node-13) | `Multiply Int Int (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Resolution Multiply (JPS)](#node-14) | `Resolution Multiply (JPS)` | 3 / 0 | `INT` |
| [SDXL Recommended Resolution Calc (JPS)](#node-15) | `SDXL Recommended Resolution Calc (JPS)` | 2 / 0 | `INT` |
| [Substract Int Int (JPS)](#node-16) | `Substract Int Int (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Crop Image Pipe (JPS)](#node-17) | `Crop Image Pipe (JPS)` | 1 / 0 | `COMBO` · `INT` |
| [CtrlNet CannyEdge Pipe (JPS)](#node-18) | `CtrlNet CannyEdge Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [CtrlNet MiDaS Pipe (JPS)](#node-19) | `CtrlNet MiDaS Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [CtrlNet OpenPose Pipe (JPS)](#node-20) | `CtrlNet OpenPose Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` · `COMBO` |

<a name="node-11"></a>

### Multiply Float Float (JPS)

Workflow ID `Multiply Float Float (JPS)` · Menu `JPS Nodes/Math`

![Multiply Float Float (JPS) · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `float_a` | `FLOAT` | Float |
| Required | `float_b` | `FLOAT` | Float |
| Output 1 | `int_multiply` | `INT` | Integer |
| Output 2 | `float_multiply` | `FLOAT` | Float |

<a name="node-12"></a>

### Multiply Int Float (JPS)

Workflow ID `Multiply Int Float (JPS)` · Menu `JPS Nodes/Math`

![Multiply Int Float (JPS) · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `int_a` | `INT` | Integer |
| Required | `float_b` | `FLOAT` | Float |
| Output 1 | `int_multiply` | `INT` | Integer |
| Output 2 | `float_multiply` | `FLOAT` | Float |

<a name="node-13"></a>

### Multiply Int Int (JPS)

Workflow ID `Multiply Int Int (JPS)` · Menu `JPS Nodes/Math`

![Multiply Int Int (JPS) · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `int_a` | `INT` | Integer |
| Required | `int_b` | `INT` | Integer |
| Output 1 | `int_multiply` | `INT` | Integer |
| Output 2 | `float_multiply` | `FLOAT` | Float |

<a name="node-14"></a>

### Resolution Multiply (JPS)

Workflow ID `Resolution Multiply (JPS)` · Menu `JPS Nodes/Math`

![Resolution Multiply (JPS) · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 256 to 8192 |
| Required | `height` | `INT` | 256 to 8192 |
| Required | `factor` | `INT` | 1 to 8 |
| Output 1 | `width_resized` | `INT` | Integer |
| Output 2 | `height_resized` | `INT` | Integer |

<a name="node-15"></a>

### SDXL Recommended Resolution Calc (JPS)

Workflow ID `SDXL Recommended Resolution Calc (JPS)` · Menu `JPS Nodes/Math`

![SDXL Recommended Resolution Calc (JPS) · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target_width` | `INT` | 0 to 8192 |
| Required | `target_height` | `INT` | 0 to 8192 |
| Output 1 | `SDXL_width` | `INT` | Integer |
| Output 2 | `SDXL_height` | `INT` | Integer |

<a name="node-16"></a>

### Substract Int Int (JPS)

Workflow ID `Substract Int Int (JPS)` · Menu `JPS Nodes/Math`

![Substract Int Int (JPS) · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `int_a` | `INT` | Integer |
| Required | `int_b` | `INT` | Integer |
| Output 1 | `int_substract` | `INT` | Integer |
| Output 2 | `float_substract` | `FLOAT` | Float |

<a name="node-17"></a>

### Crop Image Pipe (JPS)

Workflow ID `Crop Image Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![Crop Image Pipe (JPS) · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cropimage_settings` | `BASIC_PIPE` | — |
| Output 1 | `source_crop_pos` | `COMBO` | Dropdown |
| Output 2 | `source_crop_offset` | `INT` | Integer |
| Output 3 | `support_crop_pos` | `COMBO` | Dropdown |
| Output 4 | `support_crop_offset` | `INT` | Integer |
| Output 5 | `crop_intpol` | `COMBO` | Dropdown |

<a name="node-18"></a>

### CtrlNet CannyEdge Pipe (JPS)

Workflow ID `CtrlNet CannyEdge Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![CtrlNet CannyEdge Pipe (JPS) · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cannyedge_settings` | `BASIC_PIPE` | — |
| Output 1 | `cannyedge_source` | `INT` | Integer |
| Output 2 | `cannyedge_strength` | `FLOAT` | Float |
| Output 3 | `cannyedge_start` | `FLOAT` | Float |
| Output 4 | `cannyedge_end` | `FLOAT` | Float |
| Output 5 | `cannyedge_low` | `INT` | Integer |
| Output 6 | `cannyedge_high` | `INT` | Integer |

<a name="node-19"></a>

### CtrlNet MiDaS Pipe (JPS)

Workflow ID `CtrlNet MiDaS Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![CtrlNet MiDaS Pipe (JPS) · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `midas_settings` | `BASIC_PIPE` | — |
| Output 1 | `midas_source` | `INT` | Integer |
| Output 2 | `midas_strength` | `FLOAT` | Float |
| Output 3 | `midas_start` | `FLOAT` | Float |
| Output 4 | `midas_end` | `FLOAT` | Float |
| Output 5 | `midas_a` | `FLOAT` | Float |
| Output 6 | `midas_bg` | `FLOAT` | Float |

<a name="node-20"></a>

### CtrlNet OpenPose Pipe (JPS)

Workflow ID `CtrlNet OpenPose Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![CtrlNet OpenPose Pipe (JPS) · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `openpose_settings` | `BASIC_PIPE` | — |
| Output 1 | `openpose_source` | `INT` | Integer |
| Output 2 | `openpose_strength` | `FLOAT` | Float |
| Output 3 | `openpose_start` | `FLOAT` | Float |
| Output 4 | `openpose_end` | `FLOAT` | Float |
| Output 5 | `openpose_body` | `COMBO` | Dropdown |
| Output 6 | `openpose_face` | `COMBO` | Dropdown |
| Output 7 | `openpose_hand` | `COMBO` | Dropdown |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
