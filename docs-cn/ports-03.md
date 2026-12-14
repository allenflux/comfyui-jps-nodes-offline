# JPS Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CtrlNet ZoeDepth Pipe (JPS)](#node-21) | `CtrlNet ZoeDepth Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [Image Prepare Pipe (JPS)](#node-22) | `Image Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [Images Masks MultiPipe (JPS)](#node-23) | `Images Masks MultiPipe (JPS)` | 0 / 9 | `IMAGE` · `MASK` · `MODEL` |
| [ImageToImage Pipe (JPS)](#node-24) | `ImageToImage Pipe (JPS)` | 1 / 0 | `FLOAT` · `INT` · `COMBO` |
| [InstantID Mask Prepare Pipe (JPS)](#node-25) | `InstantID Mask Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [InstantID Pipe (JPS)](#node-26) | `InstantID Pipe (JPS)` | 1 / 0 | `FLOAT` |
| [InstantID Pose Prepare Pipe (JPS)](#node-27) | `InstantID Pose Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [InstantID Source Prepare Pipe (JPS)](#node-28) | `InstantID Source Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [IP Adapter Settings Pipe (JPS)](#node-29) | `IP Adapter Settings Pipe (JPS)` | 1 / 0 | `FLOAT` · `COMBO` · `INT` |
| [IP Adapter Tiled Settings Pipe (JPS)](#node-30) | `IP Adapter Tiled Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |

<a name="node-21"></a>

### CtrlNet ZoeDepth Pipe (JPS)

工作流标识 `CtrlNet ZoeDepth Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![CtrlNet ZoeDepth Pipe (JPS) · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `zoedepth_settings` | `BASIC_PIPE` | — |
| 输出 1 | `zoe_source` | `INT` | 整数 |
| 输出 2 | `zoe_strength` | `FLOAT` | 浮点数 |
| 输出 3 | `zoe_start` | `FLOAT` | 浮点数 |
| 输出 4 | `zoe_end` | `FLOAT` | 浮点数 |

<a name="node-22"></a>

### Image Prepare Pipe (JPS)

工作流标识 `Image Prepare Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![Image Prepare Pipe (JPS) · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `imageprepare_settings` | `BASIC_PIPE` | — |
| 输出 1 | `offset_width` | `INT` | 整数 |
| 输出 2 | `offset_height` | `INT` | 整数 |
| 输出 3 | `crop_left` | `INT` | 整数 |
| 输出 4 | `crop_right` | `INT` | 整数 |
| 输出 5 | `crop_top` | `INT` | 整数 |
| 输出 6 | `crop_bottom` | `INT` | 整数 |
| 输出 7 | `padding_left` | `INT` | 整数 |
| 输出 8 | `padding_right` | `INT` | 整数 |
| 输出 9 | `padding_top` | `INT` | 整数 |
| 输出 10 | `padding_bottom` | `INT` | 整数 |
| 输出 11 | `interpolation` | `COMBO` | 下拉选项 |
| 输出 12 | `sharpening` | `FLOAT` | 浮点数 |

<a name="node-23"></a>

### Images Masks MultiPipe (JPS)

工作流标识 `Images Masks MultiPipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![Images Masks MultiPipe (JPS) · 接线图](art/node-023.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `generation_img` | `IMAGE` | 图像批次 |
| 可选 | `generation_mask` | `MASK` | 遮罩 |
| 可选 | `ipa1_img` | `IMAGE` | 图像批次 |
| 可选 | `ipa2_img` | `IMAGE` | 图像批次 |
| 可选 | `ipa1_mask` | `MASK` | 遮罩 |
| 可选 | `ipa2_mask` | `MASK` | 遮罩 |
| 可选 | `revision1_img` | `IMAGE` | 图像批次 |
| 可选 | `revision2_img` | `IMAGE` | 图像批次 |
| 可选 | `inpaint_model` | `MODEL` | 扩散模型 |
| 输出 1 | `generation_img` | `IMAGE` | 图像批次 |
| 输出 2 | `generation_mask` | `MASK` | 遮罩 |
| 输出 3 | `ipa1_img` | `IMAGE` | 图像批次 |
| 输出 4 | `ipa2_img` | `IMAGE` | 图像批次 |
| 输出 5 | `ipa1_mask` | `MASK` | 遮罩 |
| 输出 6 | `ipa2_mask` | `MASK` | 遮罩 |
| 输出 7 | `revision1_img` | `IMAGE` | 图像批次 |
| 输出 8 | `revision2_img` | `IMAGE` | 图像批次 |
| 输出 9 | `inpaint_model` | `MODEL` | 扩散模型 |

<a name="node-24"></a>

### ImageToImage Pipe (JPS)

工作流标识 `ImageToImage Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![ImageToImage Pipe (JPS) · 接线图](art/node-024.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `img2img_settings` | `BASIC_PIPE` | — |
| 输出 1 | `img2img_strength` | `FLOAT` | 浮点数 |
| 输出 2 | `inpaint_strength` | `FLOAT` | 浮点数 |
| 输出 3 | `inpaint_grow_mask` | `INT` | 整数 |
| 输出 4 | `unsampler_strength` | `FLOAT` | 浮点数 |
| 输出 5 | `unsampler_cfg` | `FLOAT` | 浮点数 |
| 输出 6 | `unsampler_sampler` | `COMBO` | 下拉选项 |
| 输出 7 | `unsampler_scheduler` | `COMBO` | 下拉选项 |

<a name="node-25"></a>

### InstantID Mask Prepare Pipe (JPS)

工作流标识 `InstantID Mask Prepare Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![InstantID Mask Prepare Pipe (JPS) · 接线图](art/node-025.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `imageprepare_settings` | `BASIC_PIPE` | — |
| 输出 1 | `mask_type` | `INT` | 整数 |
| 输出 2 | `resize_to` | `INT` | 整数 |
| 输出 3 | `resize_type` | `COMBO` | 下拉选项 |
| 输出 4 | `offset_width` | `INT` | 整数 |
| 输出 5 | `offset_height` | `INT` | 整数 |
| 输出 6 | `crop_left` | `INT` | 整数 |
| 输出 7 | `crop_right` | `INT` | 整数 |
| 输出 8 | `crop_top` | `INT` | 整数 |
| 输出 9 | `crop_bottom` | `INT` | 整数 |
| 输出 10 | `padding_left` | `INT` | 整数 |
| 输出 11 | `padding_right` | `INT` | 整数 |
| 输出 12 | `padding_top` | `INT` | 整数 |
| 输出 13 | `padding_bottom` | `INT` | 整数 |
| 输出 14 | `interpolation` | `COMBO` | 下拉选项 |
| 输出 15 | `sharpening` | `FLOAT` | 浮点数 |

<a name="node-26"></a>

### InstantID Pipe (JPS)

工作流标识 `InstantID Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![InstantID Pipe (JPS) · 接线图](art/node-026.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `instantid_settings` | `BASIC_PIPE` | — |
| 输出 1 | `ip_weight` | `FLOAT` | 浮点数 |
| 输出 2 | `cn_strength` | `FLOAT` | 浮点数 |
| 输出 3 | `noise` | `FLOAT` | 浮点数 |
| 输出 4 | `start` | `FLOAT` | 浮点数 |
| 输出 5 | `end` | `FLOAT` | 浮点数 |

<a name="node-27"></a>

### InstantID Pose Prepare Pipe (JPS)

工作流标识 `InstantID Pose Prepare Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![InstantID Pose Prepare Pipe (JPS) · 接线图](art/node-027.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `imageprepare_settings` | `BASIC_PIPE` | — |
| 输出 1 | `resize_to` | `INT` | 整数 |
| 输出 2 | `offset_width` | `INT` | 整数 |
| 输出 3 | `offset_height` | `INT` | 整数 |
| 输出 4 | `crop_left` | `INT` | 整数 |
| 输出 5 | `crop_right` | `INT` | 整数 |
| 输出 6 | `crop_top` | `INT` | 整数 |
| 输出 7 | `crop_bottom` | `INT` | 整数 |
| 输出 8 | `padding_left` | `INT` | 整数 |
| 输出 9 | `padding_right` | `INT` | 整数 |
| 输出 10 | `padding_top` | `INT` | 整数 |
| 输出 11 | `padding_bottom` | `INT` | 整数 |
| 输出 12 | `interpolation` | `COMBO` | 下拉选项 |
| 输出 13 | `sharpening` | `FLOAT` | 浮点数 |
| 输出 14 | `flip` | `COMBO` | 下拉选项 |

<a name="node-28"></a>

### InstantID Source Prepare Pipe (JPS)

工作流标识 `InstantID Source Prepare Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![InstantID Source Prepare Pipe (JPS) · 接线图](art/node-028.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `imageprepare_settings` | `BASIC_PIPE` | — |
| 输出 1 | `resize_to` | `INT` | 整数 |
| 输出 2 | `offset_width` | `INT` | 整数 |
| 输出 3 | `offset_height` | `INT` | 整数 |
| 输出 4 | `crop_left` | `INT` | 整数 |
| 输出 5 | `crop_right` | `INT` | 整数 |
| 输出 6 | `crop_top` | `INT` | 整数 |
| 输出 7 | `crop_bottom` | `INT` | 整数 |
| 输出 8 | `interpolation` | `COMBO` | 下拉选项 |
| 输出 9 | `sharpening` | `FLOAT` | 浮点数 |
| 输出 10 | `flip` | `COMBO` | 下拉选项 |

<a name="node-29"></a>

### IP Adapter Settings Pipe (JPS)

工作流标识 `IP Adapter Settings Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![IP Adapter Settings Pipe (JPS) · 接线图](art/node-029.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ip_adapter_settings` | `BASIC_PIPE` | — |
| 输出 1 | `ipa_weight` | `FLOAT` | 浮点数 |
| 输出 2 | `ipa_wtype` | `COMBO` | 下拉选项 |
| 输出 3 | `ipa_noise` | `FLOAT` | 浮点数 |
| 输出 4 | `ipa_start` | `FLOAT` | 浮点数 |
| 输出 5 | `ipa_stop` | `FLOAT` | 浮点数 |
| 输出 6 | `ipa_crop` | `COMBO` | 下拉选项 |
| 输出 7 | `ipa_zoom` | `FLOAT` | 浮点数 |
| 输出 8 | `ipa_offset_x` | `INT` | 整数 |
| 输出 9 | `ipa_offset_y` | `INT` | 整数 |
| 输出 10 | `ipa_mask` | `INT` | 整数 |
| 输出 11 | `crop_intpol` | `COMBO` | 下拉选项 |
| 输出 12 | `sharpening` | `FLOAT` | 浮点数 |
| 输出 13 | `ipa_model` | `INT` | 整数 |

<a name="node-30"></a>

### IP Adapter Tiled Settings Pipe (JPS)

工作流标识 `IP Adapter Tiled Settings Pipe (JPS)`　·　菜单 `JPS Nodes/Pipes`

![IP Adapter Tiled Settings Pipe (JPS) · 接线图](art/node-030.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ip_adapter_settings` | `BASIC_PIPE` | — |
| 输出 1 | `ipa_model` | `INT` | 整数 |
| 输出 2 | `ipa_wtype` | `COMBO` | 下拉选项 |
| 输出 3 | `ipa_weight` | `FLOAT` | 浮点数 |
| 输出 4 | `ipa_noise` | `FLOAT` | 浮点数 |
| 输出 5 | `ipa_start` | `FLOAT` | 浮点数 |
| 输出 6 | `ipa_end` | `FLOAT` | 浮点数 |
| 输出 7 | `tile_short` | `INT` | 整数 |
| 输出 8 | `tile_weight` | `FLOAT` | 浮点数 |
| 输出 9 | `zoom` | `INT` | 整数 |
| 输出 10 | `offset_w` | `INT` | 整数 |
| 输出 11 | `offset_h` | `INT` | 整数 |
| 输出 12 | `prepare_type` | `INT` | 整数 |
| 输出 13 | `prepare_intpol` | `COMBO` | 下拉选项 |
| 输出 14 | `prepare_sharpening` | `FLOAT` | 浮点数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
