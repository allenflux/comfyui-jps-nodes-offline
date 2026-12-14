# ComfyUI\_JPS-Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CLIPTextEncode SDXL Plus (JPS)](#node-1) | `CLIPTextEncode SDXL Plus (JPS)` | 6 / 0 | `CONDITIONING` |
| [Lora Loader (JPS)](#node-2) | `Lora Loader (JPS)` | 6 / 0 | `MODEL` · `CLIP` |
| [Save Images Plus (JPS)](#node-3) | `Save Images Plus (JPS)` | 2 / 0 | `INT` |
| [Crop Image Square (JPS)](#node-4) | `Crop Image Square (JPS)` | 8 / 0 | `IMAGE` |
| [Crop Image TargetSize (JPS)](#node-5) | `Crop Image TargetSize (JPS)` | 7 / 0 | `IMAGE` |
| [Get Image Size (JPS)](#node-6) | `Get Image Size (JPS)` | 1 / 0 | `INT` |
| [Prepare Image (JPS)](#node-7) | `Prepare Image (JPS)` | 9 / 0 | `IMAGE` |
| [Prepare Image Plus (JPS)](#node-8) | `Prepare Image Plus (JPS)` | 17 / 0 | `IMAGE` |
| [Prepare Image Tiled IPA (JPS)](#node-9) | `Prepare Image Tiled IPA (JPS)` | 10 / 0 | `IMAGE` |
| [Largest Int (JPS)](#node-10) | `Largest Int (JPS)` | 2 / 0 | `INT` |

<a name="node-1"></a>

### CLIPTextEncode SDXL Plus (JPS)

工作流标识 `CLIPTextEncode SDXL Plus (JPS)`　·　菜单 `JPS Nodes/Conditioning`

```mermaid
flowchart LR
    N["CLIPTextEncode SDXL Plus (JPS)"]
    A["width · INT<br/>height · INT<br/>res_factor · INT<br/>text_pos · STRING<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["cond_pos · CONDITIONING<br/>cond_neg · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 0 ～ 12288 |
| 必填 | `height` | `INT` | 0 ～ 12288 |
| 必填 | `res_factor` | `INT` | 1 ～ 8 |
| 必填 | `text_pos` | `STRING` | 文本 |
| 必填 | `text_neg` | `STRING` | 文本 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 输出 1 | `cond_pos` | `CONDITIONING` | 条件数据 |
| 输出 2 | `cond_neg` | `CONDITIONING` | 条件数据 |

<a name="node-2"></a>

### Lora Loader (JPS)

工作流标识 `Lora Loader (JPS)`　·　菜单 `JPS Nodes/IO`

```mermaid
flowchart LR
    N["Lora Loader (JPS)"]
    A["model · MODEL<br/>clip · CLIP<br/>switch · COMBO<br/>lora_name · COMBO<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["MODEL<br/>CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `switch` | `COMBO` | 下拉选项 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-3"></a>

### Save Images Plus (JPS)

工作流标识 `Save Images Plus (JPS)`　·　菜单 `JPS Nodes/IO`

```mermaid
flowchart LR
    N["Save Images Plus (JPS)"]
    A["images · IMAGE<br/>filename_prefix · STRING"] -->|必填| N
    N -->|输出| Z["dummy_out · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 输出 1 | `dummy_out` | `INT` | 整数 |

可作为工作流执行终点。

<a name="node-4"></a>

### Crop Image Square (JPS)

工作流标识 `Crop Image Square (JPS)`　·　菜单 `JPS Nodes/Image`

```mermaid
flowchart LR
    N["Crop Image Square (JPS)"]
    A["image · IMAGE<br/>crop_position · COMBO<br/>offset_x · INT<br/>offset_y · INT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `crop_position` | `COMBO` | 下拉选项 |
| 必填 | `offset_x` | `INT` | -4096 ～ 4096 |
| 必填 | `offset_y` | `INT` | -4096 ～ 4096 |
| 必填 | `zoom` | `FLOAT` | 1 ～ 5 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `target_rez` | `INT` | 整数 |
| 必填 | `sharpening` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-5"></a>

### Crop Image TargetSize (JPS)

工作流标识 `Crop Image TargetSize (JPS)`　·　菜单 `JPS Nodes/Image`

```mermaid
flowchart LR
    N["Crop Image TargetSize (JPS)"]
    A["image · IMAGE<br/>target_w · INT<br/>target_h · INT<br/>crop_position · COMBO<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `target_w` | `INT` | 整数 |
| 必填 | `target_h` | `INT` | 整数 |
| 必填 | `crop_position` | `COMBO` | 下拉选项 |
| 必填 | `offset` | `INT` | -2048 ～ 2048 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `sharpening` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-6"></a>

### Get Image Size (JPS)

工作流标识 `Get Image Size (JPS)`　·　菜单 `JPS Nodes/Image`

```mermaid
flowchart LR
    N["Get Image Size (JPS)"]
    A["image · IMAGE"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-7"></a>

### Prepare Image (JPS)

工作流标识 `Prepare Image (JPS)`　·　菜单 `JPS Nodes/Image`

```mermaid
flowchart LR
    N["Prepare Image (JPS)"]
    A["image · IMAGE<br/>target_w · INT<br/>target_h · INT<br/>crop_w_percent · INT<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `target_w` | `INT` | 整数 |
| 必填 | `target_h` | `INT` | 整数 |
| 必填 | `crop_w_percent` | `INT` | 10 ～ 100 |
| 必填 | `crop_h_percent` | `INT` | 10 ～ 100 |
| 必填 | `offset_w` | `INT` | -4096 ～ 4096 |
| 必填 | `offset_h` | `INT` | -4096 ～ 4096 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `sharpening` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Prepare Image Plus (JPS)

工作流标识 `Prepare Image Plus (JPS)`　·　菜单 `JPS Nodes/Image`

```mermaid
flowchart LR
    N["Prepare Image Plus (JPS)"]
    A["image · IMAGE<br/>target_w · INT<br/>target_h · INT<br/>offset_w · INT<br/>另有 13 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `target_w` | `INT` | 整数 |
| 必填 | `target_h` | `INT` | 整数 |
| 必填 | `offset_w` | `INT` | -99 ～ 99 |
| 必填 | `offset_h` | `INT` | -99 ～ 99 |
| 必填 | `crop_left` | `INT` | 0 ～ 90 |
| 必填 | `crop_right` | `INT` | 0 ～ 90 |
| 必填 | `crop_top` | `INT` | 0 ～ 90 |
| 必填 | `crop_bottom` | `INT` | 0 ～ 90 |
| 必填 | `padding_left` | `INT` | 0 ～ 500 |
| 必填 | `padding_right` | `INT` | 0 ～ 500 |
| 必填 | `padding_top` | `INT` | 0 ～ 500 |
| 必填 | `padding_bottom` | `INT` | 0 ～ 500 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `sharpening` | `FLOAT` | 0 ～ 1 |
| 必填 | `resize_type` | `COMBO` | 下拉选项 |
| 必填 | `flip` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-9"></a>

### Prepare Image Tiled IPA (JPS)

工作流标识 `Prepare Image Tiled IPA (JPS)`　·　菜单 `JPS Nodes/Image`

```mermaid
flowchart LR
    N["Prepare Image Tiled IPA (JPS)"]
    A["image · IMAGE<br/>target_w · INT<br/>target_h · INT<br/>zoom · INT<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `target_w` | `INT` | 整数 |
| 必填 | `target_h` | `INT` | 整数 |
| 必填 | `zoom` | `INT` | 1 ～ 500 |
| 必填 | `offset_w` | `INT` | -4096 ～ 4096 |
| 必填 | `offset_h` | `INT` | -4096 ～ 4096 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `sharpening` | `FLOAT` | 0 ～ 1 |
| 必填 | `tile_short` | `INT` | 1 ～ 5 |
| 必填 | `prepare_type` | `INT` | 1 ～ 9 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-10"></a>

### Largest Int (JPS)

工作流标识 `Largest Int (JPS)`　·　菜单 `JPS Nodes/Math`

```mermaid
flowchart LR
    N["Largest Int (JPS)"]
    A["int_a · INT<br/>int_b · INT"] -->|必填| N
    N -->|输出| Z["larger_int · INT<br/>smaller_int · INT<br/>is_a_larger · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `int_a` | `INT` | 整数 |
| 必填 | `int_b` | `INT` | 整数 |
| 输出 1 | `larger_int` | `INT` | 整数 |
| 输出 2 | `smaller_int` | `INT` | 整数 |
| 输出 3 | `is_a_larger` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
