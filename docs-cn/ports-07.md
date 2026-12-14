# JPS Nodes · 接线图册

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

![IPA Switch (JPS) · 接线图](art/node-061.svg)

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

![Latent Switch (JPS) · 接线图](art/node-062.svg)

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

![Mask Switch (JPS) · 接线图](art/node-063.svg)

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

![Model Switch (JPS) · 接线图](art/node-064.svg)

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

![VAE Switch (JPS) · 接线图](art/node-065.svg)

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

![Get Date Time String (JPS) · 接线图](art/node-066.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `style` | `COMBO` | 下拉选项 |
| 输出 1 | `time_format` | `STRING` | 文本 |

<a name="node-67"></a>

### SDXL Prompt Handling (JPS)

工作流标识 `SDXL Prompt Handling (JPS)`　·　菜单 `JPS Nodes/Text`

![SDXL Prompt Handling (JPS) · 接线图](art/node-067.svg)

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

![SDXL Prompt Handling Plus (JPS) · 接线图](art/node-068.svg)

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

![Text Concatenate (JPS) · 接线图](art/node-069.svg)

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

![Text Prompt (JPS) · 接线图](art/node-070.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `text` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)
