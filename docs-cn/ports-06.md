# ComfyUI\_JPS-Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SDXL Basic Settings (JPS)](#node-51) | `SDXL Basic Settings (JPS)` | 12 / 0 | `BASIC_PIPE` |
| [SDXL Resolutions (JPS)](#node-52) | `SDXL Resolutions (JPS)` | 1 / 0 | `INT` |
| [SDXL Settings (JPS)](#node-53) | `SDXL Settings (JPS)` | 9 / 0 | `BASIC_PIPE` |
| [SDXL Prompt Styler (JPS)](#node-54) | `SDXL Prompt Styler (JPS)` | 9 / 0 | `STRING` |
| [Conditioning Switch (JPS)](#node-55) | `Conditioning Switch (JPS)` | 1 / 5 | `CONDITIONING` |
| [ControlNet Switch (JPS)](#node-56) | `ControlNet Switch (JPS)` | 1 / 5 | `CONTROL_NET` |
| [Disable Enable Switch (JPS)](#node-57) | `Disable Enable Switch (JPS)` | 3 / 0 | `COMBO` |
| [Enable Disable Switch (JPS)](#node-58) | `Enable Disable Switch (JPS)` | 3 / 0 | `COMBO` |
| [Image Switch (JPS)](#node-59) | `Image Switch (JPS)` | 1 / 5 | `IMAGE` |
| [Integer Switch (JPS)](#node-60) | `Integer Switch (JPS)` | 1 / 5 | `INT` |

<a name="node-51"></a>

### SDXL Basic Settings (JPS)

工作流标识 `SDXL Basic Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["SDXL Basic Settings (JPS)"]
    A["resolution · COMBO<br/>sampler_name · COMBO<br/>scheduler · COMBO<br/>steps_total · INT<br/>另有 8 项"] -->|必填| N
    N -->|输出| Z["sdxl_basic_settings · BASIC_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `steps_total` | `INT` | 20 ～ 250 |
| 必填 | `base_percentage` | `INT` | 5 ～ 100 |
| 必填 | `cfg` | `FLOAT` | 1 ～ 20 |
| 必填 | `cfg_rescale` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `cfg_refiner` | `FLOAT` | 0 ～ 20 |
| 必填 | `ascore_refiner` | `FLOAT` | 1 ～ 10 |
| 必填 | `res_factor` | `INT` | 1 ～ 8 |
| 必填 | `clip_skip` | `INT` | -24 ～ -1 |
| 必填 | `filename` | `STRING` | 文本 |
| 输出 1 | `sdxl_basic_settings` | `BASIC_PIPE` | — |

<a name="node-52"></a>

### SDXL Resolutions (JPS)

工作流标识 `SDXL Resolutions (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["SDXL Resolutions (JPS)"]
    A["resolution · COMBO"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-53"></a>

### SDXL Settings (JPS)

工作流标识 `SDXL Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

```mermaid
flowchart LR
    N["SDXL Settings (JPS)"]
    A["resolution · COMBO<br/>res_factor · INT<br/>sampler_name · COMBO<br/>scheduler · COMBO<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["sdxl_settings · BASIC_PIPE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 必填 | `res_factor` | `INT` | 1 ～ 8 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `steps` | `INT` | 20 ～ 250 |
| 必填 | `cfg` | `FLOAT` | 1 ～ 20 |
| 必填 | `cfg_rescale` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `clip_skip` | `INT` | -24 ～ -1 |
| 必填 | `filename` | `STRING` | 文本 |
| 输出 1 | `sdxl_settings` | `BASIC_PIPE` | — |

<a name="node-54"></a>

### SDXL Prompt Styler (JPS)

工作流标识 `SDXL Prompt Styler (JPS)`　·　菜单 `JPS Nodes/Style`

```mermaid
flowchart LR
    N["SDXL Prompt Styler (JPS)"]
    A["text_positive_g · STRING<br/>text_positive_l · STRING<br/>text_negative · STRING<br/>artist · COMBO<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["text_positive_g · STRING<br/>text_positive_l · STRING<br/>text_positive · STRING<br/>text_negative · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_positive_g` | `STRING` | 文本 |
| 必填 | `text_positive_l` | `STRING` | 文本 |
| 必填 | `text_negative` | `STRING` | 文本 |
| 必填 | `artist` | `COMBO` | 下拉选项 |
| 必填 | `movie` | `COMBO` | 下拉选项 |
| 必填 | `style` | `COMBO` | 下拉选项 |
| 必填 | `fooocus_enhance` | `COMBO` | 下拉选项 |
| 必填 | `fooocus_negative` | `COMBO` | 下拉选项 |
| 必填 | `universal_negative` | `COMBO` | 下拉选项 |
| 输出 1 | `text_positive_g` | `STRING` | 文本 |
| 输出 2 | `text_positive_l` | `STRING` | 文本 |
| 输出 3 | `text_positive` | `STRING` | 文本 |
| 输出 4 | `text_negative` | `STRING` | 文本 |

<a name="node-55"></a>

### Conditioning Switch (JPS)

工作流标识 `Conditioning Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["Conditioning Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["con_1 · CONDITIONING<br/>con_2 · CONDITIONING<br/>con_3 · CONDITIONING<br/>con_4 · CONDITIONING<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["con_out · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `con_1` | `CONDITIONING` | 条件数据 |
| 可选 | `con_2` | `CONDITIONING` | 条件数据 |
| 可选 | `con_3` | `CONDITIONING` | 条件数据 |
| 可选 | `con_4` | `CONDITIONING` | 条件数据 |
| 可选 | `con_5` | `CONDITIONING` | 条件数据 |
| 输出 1 | `con_out` | `CONDITIONING` | 条件数据 |

<a name="node-56"></a>

### ControlNet Switch (JPS)

工作流标识 `ControlNet Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["ControlNet Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["ctrlnet_1 · CONTROL_NET<br/>ctrlnet_2 · CONTROL_NET<br/>ctrlnet_3 · CONTROL_NET<br/>ctrlnet_4 · CONTROL_NET<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["ctrlnet_out · CONTROL_NET"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `ctrlnet_1` | `CONTROL_NET` | 控制网络 |
| 可选 | `ctrlnet_2` | `CONTROL_NET` | 控制网络 |
| 可选 | `ctrlnet_3` | `CONTROL_NET` | 控制网络 |
| 可选 | `ctrlnet_4` | `CONTROL_NET` | 控制网络 |
| 可选 | `ctrlnet_5` | `CONTROL_NET` | 控制网络 |
| 输出 1 | `ctrlnet_out` | `CONTROL_NET` | 控制网络 |

<a name="node-57"></a>

### Disable Enable Switch (JPS)

工作流标识 `Disable Enable Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["Disable Enable Switch (JPS)"]
    A["select · INT<br/>compare · INT<br/>match · COMBO"] -->|必填| N
    N -->|输出| Z["disable_enable · COMBO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 1 ～ 9 |
| 必填 | `compare` | `INT` | 1 ～ 9 |
| 必填 | `match` | `COMBO` | 下拉选项 |
| 输出 1 | `disable_enable` | `COMBO` | 下拉选项 |

<a name="node-58"></a>

### Enable Disable Switch (JPS)

工作流标识 `Enable Disable Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["Enable Disable Switch (JPS)"]
    A["select · INT<br/>compare · INT<br/>match · COMBO"] -->|必填| N
    N -->|输出| Z["enable_disable · COMBO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 1 ～ 9 |
| 必填 | `compare` | `INT` | 1 ～ 9 |
| 必填 | `match` | `COMBO` | 下拉选项 |
| 输出 1 | `enable_disable` | `COMBO` | 下拉选项 |

<a name="node-59"></a>

### Image Switch (JPS)

工作流标识 `Image Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["Image Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["img_1 · IMAGE<br/>img_2 · IMAGE<br/>img_3 · IMAGE<br/>img_4 · IMAGE<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["img_out · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `img_1` | `IMAGE` | 图像批次 |
| 可选 | `img_2` | `IMAGE` | 图像批次 |
| 可选 | `img_3` | `IMAGE` | 图像批次 |
| 可选 | `img_4` | `IMAGE` | 图像批次 |
| 可选 | `img_5` | `IMAGE` | 图像批次 |
| 输出 1 | `img_out` | `IMAGE` | 图像批次 |

<a name="node-60"></a>

### Integer Switch (JPS)

工作流标识 `Integer Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["Integer Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["int_1 · INT<br/>int_2 · INT<br/>int_3 · INT<br/>int_4 · INT<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["int_out · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `int_1` | `INT` | 整数 |
| 可选 | `int_2` | `INT` | 整数 |
| 可选 | `int_3` | `INT` | 整数 |
| 可选 | `int_4` | `INT` | 整数 |
| 可选 | `int_5` | `INT` | 整数 |
| 输出 1 | `int_out` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)
