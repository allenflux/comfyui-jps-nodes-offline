# ComfyUI\_JPS-Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPA Switch (JPS)](#node-61) | `IPA Switch (JPS)` | 1 / 5 | `IPADAPTER` |
| [Latent Switch (JPS)](#node-62) | `Latent Switch (JPS)` | 1 / 5 | `LATENT` |
| [Mask Switch (JPS)](#node-63) | `Mask Switch (JPS)` | 1 / 5 | `MASK` |
| [Model Switch (JPS)](#node-64) | `Model Switch (JPS)` | 1 / 5 | `MODEL` |
| [VAE Switch (JPS)](#node-65) | `VAE Switch (JPS)` | 1 / 5 | `VAE` |
| [Get Date Time String (JPS)](#node-66) | `Get Date Time String (JPS)` | 1 / 0 | `STRING` |
| [SDXL Prompt Handling (JPS)](#node-67) | `SDXL Prompt Handling (JPS)` | 3 / 0 | `STRING` |
| [SDXL Prompt Handling Plus (JPS)](#node-68) | `SDXL Prompt Handling Plus (JPS)` | 3 / 0 | `STRING` |
| [Text Concatenate (JPS)](#node-69) | `Text Concatenate (JPS)` | 1 / 5 | `STRING` |
| [Text Prompt (JPS)](#node-70) | `Text Prompt (JPS)` | 1 / 0 | `STRING` |

<a name="node-61"></a>

### IPA Switch (JPS)

工作流标识 `IPA Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["IPA Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["ipa_1 · IPADAPTER<br/>ipa_2 · IPADAPTER<br/>ipa_3 · IPADAPTER<br/>ipa_4 · IPADAPTER<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["IPA_out · IPADAPTER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `ipa_1` | `IPADAPTER` | — |
| 可选 | `ipa_2` | `IPADAPTER` | — |
| 可选 | `ipa_3` | `IPADAPTER` | — |
| 可选 | `ipa_4` | `IPADAPTER` | — |
| 可选 | `ipa_5` | `IPADAPTER` | — |
| 输出 1 | `IPA_out` | `IPADAPTER` | — |

<a name="node-62"></a>

### Latent Switch (JPS)

工作流标识 `Latent Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["Latent Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["latent_1 · LATENT<br/>latent_2 · LATENT<br/>latent_3 · LATENT<br/>latent_4 · LATENT<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["latent_out · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `latent_1` | `LATENT` | 潜空间样本 |
| 可选 | `latent_2` | `LATENT` | 潜空间样本 |
| 可选 | `latent_3` | `LATENT` | 潜空间样本 |
| 可选 | `latent_4` | `LATENT` | 潜空间样本 |
| 可选 | `latent_5` | `LATENT` | 潜空间样本 |
| 输出 1 | `latent_out` | `LATENT` | 潜空间样本 |

<a name="node-63"></a>

### Mask Switch (JPS)

工作流标识 `Mask Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["Mask Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["mask_1 · MASK<br/>mask_2 · MASK<br/>mask_3 · MASK<br/>mask_4 · MASK<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["mask_out · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `mask_1` | `MASK` | 遮罩 |
| 可选 | `mask_2` | `MASK` | 遮罩 |
| 可选 | `mask_3` | `MASK` | 遮罩 |
| 可选 | `mask_4` | `MASK` | 遮罩 |
| 可选 | `mask_5` | `MASK` | 遮罩 |
| 输出 1 | `mask_out` | `MASK` | 遮罩 |

<a name="node-64"></a>

### Model Switch (JPS)

工作流标识 `Model Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["Model Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["model_1 · MODEL<br/>model_2 · MODEL<br/>model_3 · MODEL<br/>model_4 · MODEL<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["model_out · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `model_1` | `MODEL` | 扩散模型 |
| 可选 | `model_2` | `MODEL` | 扩散模型 |
| 可选 | `model_3` | `MODEL` | 扩散模型 |
| 可选 | `model_4` | `MODEL` | 扩散模型 |
| 可选 | `model_5` | `MODEL` | 扩散模型 |
| 输出 1 | `model_out` | `MODEL` | 扩散模型 |

<a name="node-65"></a>

### VAE Switch (JPS)

工作流标识 `VAE Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

```mermaid
flowchart LR
    N["VAE Switch (JPS)"]
    A["select · INT"] -->|必填| N
    B["vae_1 · VAE<br/>vae_2 · VAE<br/>vae_3 · VAE<br/>vae_4 · VAE<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["vae_out · VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 整数 |
| 可选 | `vae_1` | `VAE` | 图像编解码器 |
| 可选 | `vae_2` | `VAE` | 图像编解码器 |
| 可选 | `vae_3` | `VAE` | 图像编解码器 |
| 可选 | `vae_4` | `VAE` | 图像编解码器 |
| 可选 | `vae_5` | `VAE` | 图像编解码器 |
| 输出 1 | `vae_out` | `VAE` | 图像编解码器 |

<a name="node-66"></a>

### Get Date Time String (JPS)

工作流标识 `Get Date Time String (JPS)`　·　菜单 `JPS Nodes/Text`

```mermaid
flowchart LR
    N["Get Date Time String (JPS)"]
    A["style · COMBO"] -->|必填| N
    N -->|输出| Z["time_format · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `style` | `COMBO` | 下拉选项 |
| 输出 1 | `time_format` | `STRING` | 文本 |

<a name="node-67"></a>

### SDXL Prompt Handling (JPS)

工作流标识 `SDXL Prompt Handling (JPS)`　·　菜单 `JPS Nodes/Text`

```mermaid
flowchart LR
    N["SDXL Prompt Handling (JPS)"]
    A["handling · COMBO<br/>pos_g · STRING<br/>pos_l · STRING"] -->|必填| N
    N -->|输出| Z["pos_g · STRING<br/>pos_l · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `handling` | `COMBO` | 下拉选项 |
| 必填 | `pos_g` | `STRING` | 文本 |
| 必填 | `pos_l` | `STRING` | 文本 |
| 输出 1 | `pos_g` | `STRING` | 文本 |
| 输出 2 | `pos_l` | `STRING` | 文本 |

<a name="node-68"></a>

### SDXL Prompt Handling Plus (JPS)

工作流标识 `SDXL Prompt Handling Plus (JPS)`　·　菜单 `JPS Nodes/Text`

```mermaid
flowchart LR
    N["SDXL Prompt Handling Plus (JPS)"]
    A["handling · COMBO<br/>pos_g · STRING<br/>pos_l · STRING"] -->|必填| N
    N -->|输出| Z["pos_g · STRING<br/>pos_l · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `handling` | `COMBO` | 下拉选项 |
| 必填 | `pos_g` | `STRING` | 文本 |
| 必填 | `pos_l` | `STRING` | 文本 |
| 输出 1 | `pos_g` | `STRING` | 文本 |
| 输出 2 | `pos_l` | `STRING` | 文本 |

<a name="node-69"></a>

### Text Concatenate (JPS)

工作流标识 `Text Concatenate (JPS)`　·　菜单 `JPS Nodes/Text`

```mermaid
flowchart LR
    N["Text Concatenate (JPS)"]
    A["delimiter · COMBO"] -->|必填| N
    B["text1 · STRING<br/>text2 · STRING<br/>text3 · STRING<br/>text4 · STRING<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `delimiter` | `COMBO` | 下拉选项 |
| 可选 | `text1` | `STRING` | 接线输入 |
| 可选 | `text2` | `STRING` | 接线输入 |
| 可选 | `text3` | `STRING` | 接线输入 |
| 可选 | `text4` | `STRING` | 接线输入 |
| 可选 | `text5` | `STRING` | 接线输入 |
| 输出 1 | `text` | `STRING` | 文本 |

<a name="node-70"></a>

### Text Prompt (JPS)

工作流标识 `Text Prompt (JPS)`　·　菜单 `JPS Nodes/Text`

```mermaid
flowchart LR
    N["Text Prompt (JPS)"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `text` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)
