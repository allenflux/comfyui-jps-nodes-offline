# ComfyUI\_JPS-Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Revision Settings Pipe (JPS)](#node-31) | `Revision Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [SDXL Basic Settings Pipe (JPS)](#node-32) | `SDXL Basic Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` … |
| [SDXL Fundamentals MultiPipe (JPS)](#node-33) | `SDXL Fundamentals MultiPipe (JPS)` | 0 / 10 | `VAE` · `MODEL` · `CLIP` … |
| [SDXL Settings Pipe (JPS)](#node-34) | `SDXL Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` … |
| [Crop Image Settings (JPS)](#node-35) | `Crop Image Settings (JPS)` | 5 / 0 | `BASIC_PIPE` |
| [CtrlNet CannyEdge Settings (JPS)](#node-36) | `CtrlNet CannyEdge Settings (JPS)` | 6 / 0 | `BASIC_PIPE` |
| [CtrlNet MiDaS Settings (JPS)](#node-37) | `CtrlNet MiDaS Settings (JPS)` | 6 / 0 | `BASIC_PIPE` |
| [CtrlNet OpenPose Settings (JPS)](#node-38) | `CtrlNet OpenPose Settings (JPS)` | 7 / 0 | `BASIC_PIPE` |
| [CtrlNet ZoeDepth Settings (JPS)](#node-39) | `CtrlNet ZoeDepth Settings (JPS)` | 4 / 0 | `BASIC_PIPE` |
| [Generation TXT IMG Settings (JPS)](#node-40) | `Generation TXT IMG Settings (JPS)` | 2 / 0 | `INT` · `FLOAT` |

<a name="node-31"></a>

### Revision Settings Pipe (JPS)

工作流标识 `Revision Settings Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

```mermaid
flowchart LR
    N["Revision Settings Pipe (JPS)"]
    A["revision_settings · BASIC_PIPE"] -->|必填| N
    N -->|输出| Z["crop_res · INT<br/>crop_intpol · COMBO<br/>rev1_crop · COMBO<br/>rev1_offset · INT<br/>另有 6 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `revision_settings` | `BASIC_PIPE` | — |
| 输出 1 | `crop_res` | `INT` | 整数 |
| 输出 2 | `crop_intpol` | `COMBO` | 下拉选项 |
| 输出 3 | `rev1_crop` | `COMBO` | 下拉选项 |
| 输出 4 | `rev1_offset` | `INT` | 整数 |
| 输出 5 | `rev2_crop` | `COMBO` | 下拉选项 |
| 输出 6 | `rev2_offset` | `INT` | 整数 |
| 输出 7 | `rev1_strength` | `FLOAT` | 浮点数 |
| 输出 8 | `rev2_strength` | `FLOAT` | 浮点数 |
| 输出 9 | `rev1_noiseaug` | `FLOAT` | 浮点数 |
| 输出 10 | `rev2_noiseaug` | `FLOAT` | 浮点数 |

<a name="node-32"></a>

### SDXL Basic Settings Pipe (JPS)

工作流标识 `SDXL Basic Settings Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

```mermaid
flowchart LR
    N["SDXL Basic Settings Pipe (JPS)"]
    A["sdxl_basic_settings · BASIC_PIPE"] -->|必填| N
    N -->|输出| Z["image_res · INT<br/>width · INT<br/>height · INT<br/>sampler_name · COMBO<br/>另有 10 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sdxl_basic_settings` | `BASIC_PIPE` | — |
| 输出 1 | `image_res` | `INT` | 整数 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |
| 输出 4 | `sampler_name` | `COMBO` | 下拉选项 |
| 输出 5 | `scheduler` | `COMBO` | 下拉选项 |
| 输出 6 | `steps_total` | `INT` | 整数 |
| 输出 7 | `step_split` | `INT` | 整数 |
| 输出 8 | `cfg` | `FLOAT` | 浮点数 |
| 输出 9 | `cfg_rescale` | `FLOAT` | 浮点数 |
| 输出 10 | `cfg_refiner` | `FLOAT` | 浮点数 |
| 输出 11 | `ascore_refiner` | `FLOAT` | 浮点数 |
| 输出 12 | `res_factor` | `INT` | 整数 |
| 输出 13 | `clip_skip` | `INT` | 整数 |
| 输出 14 | `filename` | `STRING` | 文本 |

<a name="node-33"></a>

### SDXL Fundamentals MultiPipe (JPS)

工作流标识 `SDXL Fundamentals MultiPipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

```mermaid
flowchart LR
    N["SDXL Fundamentals MultiPipe (JPS)"]
    B["vae · VAE<br/>model_base · MODEL<br/>model_refiner · MODEL<br/>clip_base · CLIP<br/>另有 6 项"] -->|可选| N
    N -->|输出| Z["vae · VAE<br/>model_base · MODEL<br/>model_refiner · MODEL<br/>clip_base · CLIP<br/>另有 6 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `model_base` | `MODEL` | 扩散模型 |
| 可选 | `model_refiner` | `MODEL` | 扩散模型 |
| 可选 | `clip_base` | `CLIP` | 文本编码器 |
| 可选 | `clip_refiner` | `CLIP` | 文本编码器 |
| 可选 | `pos_base` | `CONDITIONING` | 条件数据 |
| 可选 | `neg_base` | `CONDITIONING` | 条件数据 |
| 可选 | `pos_refiner` | `CONDITIONING` | 条件数据 |
| 可选 | `neg_refiner` | `CONDITIONING` | 条件数据 |
| 可选 | `seed` | `INT` | 整数 |
| 输出 1 | `vae` | `VAE` | 图像编解码器 |
| 输出 2 | `model_base` | `MODEL` | 扩散模型 |
| 输出 3 | `model_refiner` | `MODEL` | 扩散模型 |
| 输出 4 | `clip_base` | `CLIP` | 文本编码器 |
| 输出 5 | `clip_refiner` | `CLIP` | 文本编码器 |
| 输出 6 | `pos_base` | `CONDITIONING` | 条件数据 |
| 输出 7 | `neg_base` | `CONDITIONING` | 条件数据 |
| 输出 8 | `pos_refiner` | `CONDITIONING` | 条件数据 |
| 输出 9 | `neg_refiner` | `CONDITIONING` | 条件数据 |
| 输出 10 | `seed` | `INT` | 整数 |

<a name="node-34"></a>

### SDXL Settings Pipe (JPS)

工作流标识 `SDXL Settings Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

```mermaid
flowchart LR
    N["SDXL Settings Pipe (JPS)"]
    A["sdxl_settings · BASIC_PIPE"] -->|必填| N
    N -->|输出| Z["image_res · INT<br/>width · INT<br/>height · INT<br/>res_factor · INT<br/>另有 7 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sdxl_settings` | `BASIC_PIPE` | — |
| 输出 1 | `image_res` | `INT` | 整数 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |
| 输出 4 | `res_factor` | `INT` | 整数 |
| 输出 5 | `sampler_name` | `COMBO` | 下拉选项 |
| 输出 6 | `scheduler` | `COMBO` | 下拉选项 |
| 输出 7 | `steps` | `INT` | 整数 |
| 输出 8 | `cfg` | `FLOAT` | 浮点数 |
| 输出 9 | `cfg_rescale` | `FLOAT` | 浮点数 |
| 输出 10 | `clip_skip` | `INT` | 整数 |
| 输出 11 | `filename` | `STRING` | 文本 |

<a name="node-35"></a>

### Crop Image Settings (JPS)

工作流标识 `Crop Image Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["Crop Image Settings (JPS)"]
    A["source_crop_pos · COMBO<br/>source_crop_offset · INT<br/>support_crop_pos · COMBO<br/>support_crop_offset · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["cropimage_settings · BASIC_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source_crop_pos` | `COMBO` | 下拉选项 |
| 必填 | `source_crop_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `support_crop_pos` | `COMBO` | 下拉选项 |
| 必填 | `support_crop_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `crop_intpol` | `COMBO` | 下拉选项 |
| 输出 1 | `cropimage_settings` | `BASIC_PIPE` | — |

<a name="node-36"></a>

### CtrlNet CannyEdge Settings (JPS)

工作流标识 `CtrlNet CannyEdge Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["CtrlNet CannyEdge Settings (JPS)"]
    A["cannyedge_from · COMBO<br/>cannyedge_strength · FLOAT<br/>cannyedge_start · FLOAT<br/>cannyedge_end · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["cannyedge_settings · BASIC_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cannyedge_from` | `COMBO` | 下拉选项 |
| 必填 | `cannyedge_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `cannyedge_start` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `cannyedge_end` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `cannyedge_low` | `INT` | 0 ～ 255 |
| 必填 | `cannyedge_high` | `INT` | 0 ～ 255 |
| 输出 1 | `cannyedge_settings` | `BASIC_PIPE` | — |

<a name="node-37"></a>

### CtrlNet MiDaS Settings (JPS)

工作流标识 `CtrlNet MiDaS Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["CtrlNet MiDaS Settings (JPS)"]
    A["midas_from · COMBO<br/>midas_strength · FLOAT<br/>midas_start · FLOAT<br/>midas_end · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["midas_settings · BASIC_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `midas_from` | `COMBO` | 下拉选项 |
| 必填 | `midas_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `midas_start` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `midas_end` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `midas_a` | `FLOAT` | 0.0 ～ 15.71 |
| 必填 | `midas_bg` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `midas_settings` | `BASIC_PIPE` | — |

<a name="node-38"></a>

### CtrlNet OpenPose Settings (JPS)

工作流标识 `CtrlNet OpenPose Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["CtrlNet OpenPose Settings (JPS)"]
    A["openpose_from · COMBO<br/>openpose_strength · FLOAT<br/>openpose_start · FLOAT<br/>openpose_end · FLOAT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["openpose_settings · BASIC_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `openpose_from` | `COMBO` | 下拉选项 |
| 必填 | `openpose_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `openpose_start` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `openpose_end` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `openpose_body` | `COMBO` | 下拉选项 |
| 必填 | `openpose_face` | `COMBO` | 下拉选项 |
| 必填 | `openpose_hand` | `COMBO` | 下拉选项 |
| 输出 1 | `openpose_settings` | `BASIC_PIPE` | — |

<a name="node-39"></a>

### CtrlNet ZoeDepth Settings (JPS)

工作流标识 `CtrlNet ZoeDepth Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["CtrlNet ZoeDepth Settings (JPS)"]
    A["zoe_from · COMBO<br/>zoe_strength · FLOAT<br/>zoe_start · FLOAT<br/>zoe_end · FLOAT"] -->|必填| N
    N -->|输出| Z["zoedepth_settings · BASIC_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `zoe_from` | `COMBO` | 下拉选项 |
| 必填 | `zoe_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `zoe_start` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `zoe_end` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `zoedepth_settings` | `BASIC_PIPE` | — |

<a name="node-40"></a>

### Generation TXT IMG Settings (JPS)

工作流标识 `Generation TXT IMG Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["Generation TXT IMG Settings (JPS)"]
    A["mode · COMBO<br/>img_percentage · INT"] -->|必填| N
    N -->|输出| Z["gen_mode · INT<br/>img_strength · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | `Txt2Img` / `Img2Img` |
| 必填 | `img_percentage` | `INT` | 0 ～ 100 |
| 输出 1 | `gen_mode` | `INT` | 整数 |
| 输出 2 | `img_strength` | `FLOAT` | 浮点数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
