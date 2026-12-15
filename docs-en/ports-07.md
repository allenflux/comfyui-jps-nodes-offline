# JPS Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `IPA Switch (JPS)` · Menu `JPS Nodes/Switches`

![IPA Switch (JPS) · wiring diagram](../docs-cn/art/node-061.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `ipa_1` | `IPADAPTER` | — |
| Optional | `ipa_2` | `IPADAPTER` | — |
| Optional | `ipa_3` | `IPADAPTER` | — |
| Optional | `ipa_4` | `IPADAPTER` | — |
| Optional | `ipa_5` | `IPADAPTER` | — |
| Output 1 | `IPA_out` | `IPADAPTER` | — |

<a name="node-62"></a>

### Latent Switch (JPS)

Workflow ID `Latent Switch (JPS)` · Menu `JPS Nodes/Switches`

![Latent Switch (JPS) · wiring diagram](../docs-cn/art/node-062.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `latent_1` | `LATENT` | Latent samples |
| Optional | `latent_2` | `LATENT` | Latent samples |
| Optional | `latent_3` | `LATENT` | Latent samples |
| Optional | `latent_4` | `LATENT` | Latent samples |
| Optional | `latent_5` | `LATENT` | Latent samples |
| Output 1 | `latent_out` | `LATENT` | Latent samples |

<a name="node-63"></a>

### Mask Switch (JPS)

Workflow ID `Mask Switch (JPS)` · Menu `JPS Nodes/Switches`

![Mask Switch (JPS) · wiring diagram](../docs-cn/art/node-063.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `mask_1` | `MASK` | Mask |
| Optional | `mask_2` | `MASK` | Mask |
| Optional | `mask_3` | `MASK` | Mask |
| Optional | `mask_4` | `MASK` | Mask |
| Optional | `mask_5` | `MASK` | Mask |
| Output 1 | `mask_out` | `MASK` | Mask |

<a name="node-64"></a>

### Model Switch (JPS)

Workflow ID `Model Switch (JPS)` · Menu `JPS Nodes/Switches`

![Model Switch (JPS) · wiring diagram](../docs-cn/art/node-064.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `model_1` | `MODEL` | Diffusion model |
| Optional | `model_2` | `MODEL` | Diffusion model |
| Optional | `model_3` | `MODEL` | Diffusion model |
| Optional | `model_4` | `MODEL` | Diffusion model |
| Optional | `model_5` | `MODEL` | Diffusion model |
| Output 1 | `model_out` | `MODEL` | Diffusion model |

<a name="node-65"></a>

### VAE Switch (JPS)

Workflow ID `VAE Switch (JPS)` · Menu `JPS Nodes/Switches`

![VAE Switch (JPS) · wiring diagram](../docs-cn/art/node-065.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `vae_1` | `VAE` | VAE |
| Optional | `vae_2` | `VAE` | VAE |
| Optional | `vae_3` | `VAE` | VAE |
| Optional | `vae_4` | `VAE` | VAE |
| Optional | `vae_5` | `VAE` | VAE |
| Output 1 | `vae_out` | `VAE` | VAE |

<a name="node-66"></a>

### Get Date Time String (JPS)

Workflow ID `Get Date Time String (JPS)` · Menu `JPS Nodes/Text`

![Get Date Time String (JPS) · wiring diagram](../docs-cn/art/node-066.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `style` | `COMBO` | Dropdown |
| Output 1 | `time_format` | `STRING` | Text |

<a name="node-67"></a>

### SDXL Prompt Handling (JPS)

Workflow ID `SDXL Prompt Handling (JPS)` · Menu `JPS Nodes/Text`

![SDXL Prompt Handling (JPS) · wiring diagram](../docs-cn/art/node-067.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `handling` | `COMBO` | Dropdown |
| Required | `pos_g` | `STRING` | Text |
| Required | `pos_l` | `STRING` | Text |
| Output 1 | `pos_g` | `STRING` | Text |
| Output 2 | `pos_l` | `STRING` | Text |

<a name="node-68"></a>

### SDXL Prompt Handling Plus (JPS)

Workflow ID `SDXL Prompt Handling Plus (JPS)` · Menu `JPS Nodes/Text`

![SDXL Prompt Handling Plus (JPS) · wiring diagram](../docs-cn/art/node-068.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `handling` | `COMBO` | Dropdown |
| Required | `pos_g` | `STRING` | Text |
| Required | `pos_l` | `STRING` | Text |
| Output 1 | `pos_g` | `STRING` | Text |
| Output 2 | `pos_l` | `STRING` | Text |

<a name="node-69"></a>

### Text Concatenate (JPS)

Workflow ID `Text Concatenate (JPS)` · Menu `JPS Nodes/Text`

![Text Concatenate (JPS) · wiring diagram](../docs-cn/art/node-069.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `delimiter` | `COMBO` | Dropdown |
| Optional | `text1` | `STRING` | Connected input |
| Optional | `text2` | `STRING` | Connected input |
| Optional | `text3` | `STRING` | Connected input |
| Optional | `text4` | `STRING` | Connected input |
| Optional | `text5` | `STRING` | Connected input |
| Output 1 | `text` | `STRING` | Text |

<a name="node-70"></a>

### Text Prompt (JPS)

Workflow ID `Text Prompt (JPS)` · Menu `JPS Nodes/Text`

![Text Prompt (JPS) · wiring diagram](../docs-cn/art/node-070.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `text` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)
