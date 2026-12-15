# JPS Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `SDXL Basic Settings (JPS)` · Menu `JPS Nodes/Settings`

![SDXL Basic Settings (JPS) · wiring diagram](../docs-cn/art/node-051.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resolution` | `COMBO` | Dropdown |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `steps_total` | `INT` | 20 to 250 |
| Required | `base_percentage` | `INT` | 5 to 100 |
| Required | `cfg` | `FLOAT` | 1 to 20 |
| Required | `cfg_rescale` | `FLOAT` | 0.0 to 1.0 |
| Required | `cfg_refiner` | `FLOAT` | 0 to 20 |
| Required | `ascore_refiner` | `FLOAT` | 1 to 10 |
| Required | `res_factor` | `INT` | 1 to 8 |
| Required | `clip_skip` | `INT` | -24 to -1 |
| Required | `filename` | `STRING` | Text |
| Output 1 | `sdxl_basic_settings` | `BASIC_PIPE` | — |

<a name="node-52"></a>

### SDXL Resolutions (JPS)

Workflow ID `SDXL Resolutions (JPS)` · Menu `JPS Nodes/Settings`

![SDXL Resolutions (JPS) · wiring diagram](../docs-cn/art/node-052.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resolution` | `COMBO` | Dropdown |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

<a name="node-53"></a>

### SDXL Settings (JPS)

Workflow ID `SDXL Settings (JPS)` · Menu `JPS Nodes/Settings`

![SDXL Settings (JPS) · wiring diagram](../docs-cn/art/node-053.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resolution` | `COMBO` | Dropdown |
| Required | `res_factor` | `INT` | 1 to 8 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `steps` | `INT` | 20 to 250 |
| Required | `cfg` | `FLOAT` | 1 to 20 |
| Required | `cfg_rescale` | `FLOAT` | 0.0 to 1.0 |
| Required | `clip_skip` | `INT` | -24 to -1 |
| Required | `filename` | `STRING` | Text |
| Output 1 | `sdxl_settings` | `BASIC_PIPE` | — |

<a name="node-54"></a>

### SDXL Prompt Styler (JPS)

Workflow ID `SDXL Prompt Styler (JPS)` · Menu `JPS Nodes/Style`

![SDXL Prompt Styler (JPS) · wiring diagram](../docs-cn/art/node-054.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_positive_g` | `STRING` | Text |
| Required | `text_positive_l` | `STRING` | Text |
| Required | `text_negative` | `STRING` | Text |
| Required | `artist` | `COMBO` | Dropdown |
| Required | `movie` | `COMBO` | Dropdown |
| Required | `style` | `COMBO` | Dropdown |
| Required | `fooocus_enhance` | `COMBO` | Dropdown |
| Required | `fooocus_negative` | `COMBO` | Dropdown |
| Required | `universal_negative` | `COMBO` | Dropdown |
| Output 1 | `text_positive_g` | `STRING` | Text |
| Output 2 | `text_positive_l` | `STRING` | Text |
| Output 3 | `text_positive` | `STRING` | Text |
| Output 4 | `text_negative` | `STRING` | Text |

<a name="node-55"></a>

### Conditioning Switch (JPS)

Workflow ID `Conditioning Switch (JPS)` · Menu `JPS Nodes/Switches`

![Conditioning Switch (JPS) · wiring diagram](../docs-cn/art/node-055.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `con_1` | `CONDITIONING` | Conditioning |
| Optional | `con_2` | `CONDITIONING` | Conditioning |
| Optional | `con_3` | `CONDITIONING` | Conditioning |
| Optional | `con_4` | `CONDITIONING` | Conditioning |
| Optional | `con_5` | `CONDITIONING` | Conditioning |
| Output 1 | `con_out` | `CONDITIONING` | Conditioning |

<a name="node-56"></a>

### ControlNet Switch (JPS)

Workflow ID `ControlNet Switch (JPS)` · Menu `JPS Nodes/Switches`

![ControlNet Switch (JPS) · wiring diagram](../docs-cn/art/node-056.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `ctrlnet_1` | `CONTROL_NET` | ControlNet |
| Optional | `ctrlnet_2` | `CONTROL_NET` | ControlNet |
| Optional | `ctrlnet_3` | `CONTROL_NET` | ControlNet |
| Optional | `ctrlnet_4` | `CONTROL_NET` | ControlNet |
| Optional | `ctrlnet_5` | `CONTROL_NET` | ControlNet |
| Output 1 | `ctrlnet_out` | `CONTROL_NET` | ControlNet |

<a name="node-57"></a>

### Disable Enable Switch (JPS)

Workflow ID `Disable Enable Switch (JPS)` · Menu `JPS Nodes/Switches`

![Disable Enable Switch (JPS) · wiring diagram](../docs-cn/art/node-057.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | 1 to 9 |
| Required | `compare` | `INT` | 1 to 9 |
| Required | `match` | `COMBO` | Dropdown |
| Output 1 | `disable_enable` | `COMBO` | Dropdown |

<a name="node-58"></a>

### Enable Disable Switch (JPS)

Workflow ID `Enable Disable Switch (JPS)` · Menu `JPS Nodes/Switches`

![Enable Disable Switch (JPS) · wiring diagram](../docs-cn/art/node-058.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | 1 to 9 |
| Required | `compare` | `INT` | 1 to 9 |
| Required | `match` | `COMBO` | Dropdown |
| Output 1 | `enable_disable` | `COMBO` | Dropdown |

<a name="node-59"></a>

### Image Switch (JPS)

Workflow ID `Image Switch (JPS)` · Menu `JPS Nodes/Switches`

![Image Switch (JPS) · wiring diagram](../docs-cn/art/node-059.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `img_1` | `IMAGE` | Image batch |
| Optional | `img_2` | `IMAGE` | Image batch |
| Optional | `img_3` | `IMAGE` | Image batch |
| Optional | `img_4` | `IMAGE` | Image batch |
| Optional | `img_5` | `IMAGE` | Image batch |
| Output 1 | `img_out` | `IMAGE` | Image batch |

<a name="node-60"></a>

### Integer Switch (JPS)

Workflow ID `Integer Switch (JPS)` · Menu `JPS Nodes/Switches`

![Integer Switch (JPS) · wiring diagram](../docs-cn/art/node-060.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `select` | `INT` | Integer |
| Optional | `int_1` | `INT` | Integer |
| Optional | `int_2` | `INT` | Integer |
| Optional | `int_3` | `INT` | Integer |
| Optional | `int_4` | `INT` | Integer |
| Optional | `int_5` | `INT` | Integer |
| Output 1 | `int_out` | `INT` | Integer |

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)
