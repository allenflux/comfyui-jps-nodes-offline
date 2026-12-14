# JPS Nodes · 接线图册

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

![SDXL Basic Settings (JPS) · 接线图](art/node-051.svg)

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

![SDXL Resolutions (JPS) · 接线图](art/node-052.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

<a name="node-53"></a>

### SDXL Settings (JPS)

工作流标识 `SDXL Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![SDXL Settings (JPS) · 接线图](art/node-053.svg)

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

![SDXL Prompt Styler (JPS) · 接线图](art/node-054.svg)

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

![Conditioning Switch (JPS) · 接线图](art/node-055.svg)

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

![ControlNet Switch (JPS) · 接线图](art/node-056.svg)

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

![Disable Enable Switch (JPS) · 接线图](art/node-057.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 1 ～ 9 |
| 必填 | `compare` | `INT` | 1 ～ 9 |
| 必填 | `match` | `COMBO` | 下拉选项 |
| 输出 1 | `disable_enable` | `COMBO` | 下拉选项 |

<a name="node-58"></a>

### Enable Disable Switch (JPS)

工作流标识 `Enable Disable Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

![Enable Disable Switch (JPS) · 接线图](art/node-058.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `select` | `INT` | 1 ～ 9 |
| 必填 | `compare` | `INT` | 1 ～ 9 |
| 必填 | `match` | `COMBO` | 下拉选项 |
| 输出 1 | `enable_disable` | `COMBO` | 下拉选项 |

<a name="node-59"></a>

### Image Switch (JPS)

工作流标识 `Image Switch (JPS)`　·　菜单 `JPS Nodes/Switches`

![Image Switch (JPS) · 接线图](art/node-059.svg)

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

![Integer Switch (JPS) · 接线图](art/node-060.svg)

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
