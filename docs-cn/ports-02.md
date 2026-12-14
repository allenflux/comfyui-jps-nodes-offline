# ComfyUI\_JPS-Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `Multiply Float Float (JPS)`　·　菜单 `JPS Nodes/Math`

```mermaid
flowchart LR
    N["Multiply Float Float (JPS)"]
    A["float_a · FLOAT<br/>float_b · FLOAT"] -->|必填| N
    N -->|输出| Z["int_multiply · INT<br/>float_multiply · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `float_a` | `FLOAT` | 浮点数 |
| 必填 | `float_b` | `FLOAT` | 浮点数 |
| 输出 1 | `int_multiply` | `INT` | 整数 |
| 输出 2 | `float_multiply` | `FLOAT` | 浮点数 |

<a name="node-12"></a>

### Multiply Int Float (JPS)

工作流标识 `Multiply Int Float (JPS)`　·　菜单 `JPS Nodes/Math`

```mermaid
flowchart LR
    N["Multiply Int Float (JPS)"]
    A["int_a · INT<br/>float_b · FLOAT"] -->|必填| N
    N -->|输出| Z["int_multiply · INT<br/>float_multiply · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `int_a` | `INT` | 整数 |
| 必填 | `float_b` | `FLOAT` | 浮点数 |
| 输出 1 | `int_multiply` | `INT` | 整数 |
| 输出 2 | `float_multiply` | `FLOAT` | 浮点数 |

<a name="node-13"></a>

### Multiply Int Int (JPS)

工作流标识 `Multiply Int Int (JPS)`　·　菜单 `JPS Nodes/Math`

```mermaid
flowchart LR
    N["Multiply Int Int (JPS)"]
    A["int_a · INT<br/>int_b · INT"] -->|必填| N
    N -->|输出| Z["int_multiply · INT<br/>float_multiply · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `int_a` | `INT` | 整数 |
| 必填 | `int_b` | `INT` | 整数 |
| 输出 1 | `int_multiply` | `INT` | 整数 |
| 输出 2 | `float_multiply` | `FLOAT` | 浮点数 |

<a name="node-14"></a>

### Resolution Multiply (JPS)

工作流标识 `Resolution Multiply (JPS)`　·　菜单 `JPS Nodes/Math`

```mermaid
flowchart LR
    N["Resolution Multiply (JPS)"]
    A["width · INT<br/>height · INT<br/>factor · INT"] -->|必填| N
    N -->|输出| Z["width_resized · INT<br/>height_resized · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 256 ～ 8192 |
| 必填 | `height` | `INT` | 256 ～ 8192 |
| 必填 | `factor` | `INT` | 1 ～ 8 |
| 输出 1 | `width_resized` | `INT` | 整数 |
| 输出 2 | `height_resized` | `INT` | 整数 |

<a name="node-15"></a>

### SDXL Recommended Resolution Calc (JPS)

工作流标识 `SDXL Recommended Resolution Calc (JPS)`　·　菜单 `JPS Nodes/Math`

```mermaid
flowchart LR
    N["SDXL Recommended Resolution Calc (JPS)"]
    A["target_width · INT<br/>target_height · INT"] -->|必填| N
    N -->|输出| Z["SDXL_width · INT<br/>SDXL_height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target_width` | `INT` | 0 ～ 8192 |
| 必填 | `target_height` | `INT` | 0 ～ 8192 |
| 输出 1 | `SDXL_width` | `INT` | 整数 |
| 输出 2 | `SDXL_height` | `INT` | 整数 |

<a name="node-16"></a>

### Substract Int Int (JPS)

工作流标识 `Substract Int Int (JPS)`　·　菜单 `JPS Nodes/Math`

```mermaid
flowchart LR
    N["Substract Int Int (JPS)"]
    A["int_a · INT<br/>int_b · INT"] -->|必填| N
    N -->|输出| Z["int_substract · INT<br/>float_substract · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `int_a` | `INT` | 整数 |
| 必填 | `int_b` | `INT` | 整数 |
| 输出 1 | `int_substract` | `INT` | 整数 |
| 输出 2 | `float_substract` | `FLOAT` | 浮点数 |

<a name="node-17"></a>

### Crop Image Pipe (JPS)

工作流标识 `Crop Image Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

```mermaid
flowchart LR
    N["Crop Image Pipe (JPS)"]
    A["cropimage_settings · BASIC_PIPE"] -->|必填| N
    N -->|输出| Z["source_crop_pos · COMBO<br/>source_crop_offset · INT<br/>support_crop_pos · COMBO<br/>support_crop_offset · INT<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cropimage_settings` | `BASIC_PIPE` | — |
| 输出 1 | `source_crop_pos` | `COMBO` | 下拉选项 |
| 输出 2 | `source_crop_offset` | `INT` | 整数 |
| 输出 3 | `support_crop_pos` | `COMBO` | 下拉选项 |
| 输出 4 | `support_crop_offset` | `INT` | 整数 |
| 输出 5 | `crop_intpol` | `COMBO` | 下拉选项 |

<a name="node-18"></a>

### CtrlNet CannyEdge Pipe (JPS)

工作流标识 `CtrlNet CannyEdge Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

```mermaid
flowchart LR
    N["CtrlNet CannyEdge Pipe (JPS)"]
    A["cannyedge_settings · BASIC_PIPE"] -->|必填| N
    N -->|输出| Z["cannyedge_source · INT<br/>cannyedge_strength · FLOAT<br/>cannyedge_start · FLOAT<br/>cannyedge_end · FLOAT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cannyedge_settings` | `BASIC_PIPE` | — |
| 输出 1 | `cannyedge_source` | `INT` | 整数 |
| 输出 2 | `cannyedge_strength` | `FLOAT` | 浮点数 |
| 输出 3 | `cannyedge_start` | `FLOAT` | 浮点数 |
| 输出 4 | `cannyedge_end` | `FLOAT` | 浮点数 |
| 输出 5 | `cannyedge_low` | `INT` | 整数 |
| 输出 6 | `cannyedge_high` | `INT` | 整数 |

<a name="node-19"></a>

### CtrlNet MiDaS Pipe (JPS)

工作流标识 `CtrlNet MiDaS Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

```mermaid
flowchart LR
    N["CtrlNet MiDaS Pipe (JPS)"]
    A["midas_settings · BASIC_PIPE"] -->|必填| N
    N -->|输出| Z["midas_source · INT<br/>midas_strength · FLOAT<br/>midas_start · FLOAT<br/>midas_end · FLOAT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `midas_settings` | `BASIC_PIPE` | — |
| 输出 1 | `midas_source` | `INT` | 整数 |
| 输出 2 | `midas_strength` | `FLOAT` | 浮点数 |
| 输出 3 | `midas_start` | `FLOAT` | 浮点数 |
| 输出 4 | `midas_end` | `FLOAT` | 浮点数 |
| 输出 5 | `midas_a` | `FLOAT` | 浮点数 |
| 输出 6 | `midas_bg` | `FLOAT` | 浮点数 |

<a name="node-20"></a>

### CtrlNet OpenPose Pipe (JPS)

工作流标识 `CtrlNet OpenPose Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

```mermaid
flowchart LR
    N["CtrlNet OpenPose Pipe (JPS)"]
    A["openpose_settings · BASIC_PIPE"] -->|必填| N
    N -->|输出| Z["openpose_source · INT<br/>openpose_strength · FLOAT<br/>openpose_start · FLOAT<br/>openpose_end · FLOAT<br/>另有 3 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `openpose_settings` | `BASIC_PIPE` | — |
| 输出 1 | `openpose_source` | `INT` | 整数 |
| 输出 2 | `openpose_strength` | `FLOAT` | 浮点数 |
| 输出 3 | `openpose_start` | `FLOAT` | 浮点数 |
| 输出 4 | `openpose_end` | `FLOAT` | 浮点数 |
| 输出 5 | `openpose_body` | `COMBO` | 下拉选项 |
| 输出 6 | `openpose_face` | `COMBO` | 下拉选项 |
| 输出 7 | `openpose_hand` | `COMBO` | 下拉选项 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
