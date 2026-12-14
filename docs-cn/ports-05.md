# JPS Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Image Prepare Settings (JPS)](#node-41) | `Image Prepare Settings (JPS)` | 12 / 0 | `BASIC_PIPE` |
| [ImageToImage Settings (JPS)](#node-42) | `ImageToImage Settings (JPS)` | 7 / 0 | `BASIC_PIPE` |
| [InstantID Mask Prepare Settings (JPS)](#node-43) | `InstantID Mask Prepare Settings (JPS)` | 15 / 0 | `BASIC_PIPE` |
| [InstantID Pose Prepare Settings (JPS)](#node-44) | `InstantID Pose Prepare Settings (JPS)` | 14 / 0 | `BASIC_PIPE` |
| [InstantID Settings (JPS)](#node-45) | `InstantID Settings (JPS)` | 5 / 0 | `BASIC_PIPE` |
| [InstantID Source Prepare Settings (JPS)](#node-46) | `InstantID Source Prepare Settings (JPS)` | 10 / 0 | `BASIC_PIPE` |
| [IP Adapter Settings (JPS)](#node-47) | `IP Adapter Settings (JPS)` | 13 / 0 | `BASIC_PIPE` |
| [IP Adapter Tiled Settings (JPS)](#node-48) | `IP Adapter Tiled Settings (JPS)` | 14 / 0 | `BASIC_PIPE` |
| [Revision Settings (JPS)](#node-49) | `Revision Settings (JPS)` | 10 / 0 | `BASIC_PIPE` |
| [Sampler Scheduler Settings (JPS)](#node-50) | `Sampler Scheduler Settings (JPS)` | 2 / 0 | `COMBO` |

<a name="node-41"></a>

### Image Prepare Settings (JPS)

工作流标识 `Image Prepare Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![Image Prepare Settings (JPS) · 接线图](art/node-041.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `offset_width` | `INT` | -99 ～ 99 |
| 必填 | `offset_height` | `INT` | -99 ～ 99 |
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
| 输出 1 | `imageprepare_settings` | `BASIC_PIPE` | — |

<a name="node-42"></a>

### ImageToImage Settings (JPS)

工作流标识 `ImageToImage Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![ImageToImage Settings (JPS) · 接线图](art/node-042.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `img2img_strength` | `INT` | 0 ～ 100 |
| 必填 | `inpaint_strength` | `INT` | 2 ～ 100 |
| 必填 | `inpaint_grow_mask` | `INT` | 0 ～ 200 |
| 必填 | `unsampler_strength` | `INT` | 0 ～ 100 |
| 必填 | `unsampler_cfg` | `FLOAT` | 1 ～ 10 |
| 必填 | `unsampler_sampler` | `COMBO` | 下拉选项 |
| 必填 | `unsampler_scheduler` | `COMBO` | 下拉选项 |
| 输出 1 | `img2img_settings` | `BASIC_PIPE` | — |

<a name="node-43"></a>

### InstantID Mask Prepare Settings (JPS)

工作流标识 `InstantID Mask Prepare Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![InstantID Mask Prepare Settings (JPS) · 接线图](art/node-043.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask_type` | `COMBO` | 下拉选项 |
| 必填 | `resize_to` | `COMBO` | 下拉选项 |
| 必填 | `resize_type` | `COMBO` | 下拉选项 |
| 必填 | `offset_width` | `INT` | -99 ～ 99 |
| 必填 | `offset_height` | `INT` | -99 ～ 99 |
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
| 输出 1 | `imageprepare_settings` | `BASIC_PIPE` | — |

<a name="node-44"></a>

### InstantID Pose Prepare Settings (JPS)

工作流标识 `InstantID Pose Prepare Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![InstantID Pose Prepare Settings (JPS) · 接线图](art/node-044.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resize_to` | `COMBO` | 下拉选项 |
| 必填 | `offset_width` | `INT` | -99 ～ 99 |
| 必填 | `offset_height` | `INT` | -99 ～ 99 |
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
| 必填 | `flip` | `COMBO` | 下拉选项 |
| 输出 1 | `imageprepare_settings` | `BASIC_PIPE` | — |

<a name="node-45"></a>

### InstantID Settings (JPS)

工作流标识 `InstantID Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![InstantID Settings (JPS) · 接线图](art/node-045.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ip_weight` | `FLOAT` | 0 ～ 1 |
| 必填 | `cn_strength` | `FLOAT` | 0 ～ 10 |
| 必填 | `noise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `start` | `FLOAT` | 0 ～ 1 |
| 必填 | `end` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `instantid_settings` | `BASIC_PIPE` | — |

<a name="node-46"></a>

### InstantID Source Prepare Settings (JPS)

工作流标识 `InstantID Source Prepare Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![InstantID Source Prepare Settings (JPS) · 接线图](art/node-046.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resize_to` | `COMBO` | 下拉选项 |
| 必填 | `offset_width` | `INT` | -99 ～ 99 |
| 必填 | `offset_height` | `INT` | -99 ～ 99 |
| 必填 | `crop_left` | `INT` | 0 ～ 90 |
| 必填 | `crop_right` | `INT` | 0 ～ 90 |
| 必填 | `crop_top` | `INT` | 0 ～ 90 |
| 必填 | `crop_bottom` | `INT` | 0 ～ 90 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `sharpening` | `FLOAT` | 0 ～ 1 |
| 必填 | `flip` | `COMBO` | 下拉选项 |
| 输出 1 | `imageprepare_settings` | `BASIC_PIPE` | — |

<a name="node-47"></a>

### IP Adapter Settings (JPS)

工作流标识 `IP Adapter Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![IP Adapter Settings (JPS) · 接线图](art/node-047.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipa_weight` | `FLOAT` | 0 ～ 3 |
| 必填 | `ipa_wtype` | `COMBO` | 下拉选项 |
| 必填 | `ipa_noise` | `FLOAT` | 0 ～ 1 |
| 必填 | `ipa_start` | `FLOAT` | 0 ～ 1 |
| 必填 | `ipa_stop` | `FLOAT` | 0 ～ 1 |
| 必填 | `ipa_crop` | `COMBO` | 下拉选项 |
| 必填 | `ipa_zoom` | `FLOAT` | 1 ～ 5 |
| 必填 | `ipa_offset_x` | `INT` | -4096 ～ 4096 |
| 必填 | `ipa_offset_y` | `INT` | -4096 ～ 4096 |
| 必填 | `ipa_mask` | `COMBO` | 下拉选项 |
| 必填 | `crop_intpol` | `COMBO` | 下拉选项 |
| 必填 | `sharpening` | `FLOAT` | 0 ～ 1 |
| 必填 | `ipa_model` | `COMBO` | 下拉选项 |
| 输出 1 | `ip_adapter_single_settings` | `BASIC_PIPE` | — |

<a name="node-48"></a>

### IP Adapter Tiled Settings (JPS)

工作流标识 `IP Adapter Tiled Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![IP Adapter Tiled Settings (JPS) · 接线图](art/node-048.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipa_model` | `COMBO` | 下拉选项 |
| 必填 | `ipa_wtype` | `COMBO` | 下拉选项 |
| 必填 | `ipa_weight` | `FLOAT` | 0 ～ 3 |
| 必填 | `ipa_noise` | `FLOAT` | 0 ～ 1 |
| 必填 | `ipa_start` | `FLOAT` | 0 ～ 1 |
| 必填 | `ipa_end` | `FLOAT` | 0 ～ 1 |
| 必填 | `tile_short` | `INT` | 1 ～ 5 |
| 必填 | `tile_weight` | `FLOAT` | 0 ～ 1 |
| 必填 | `zoom` | `INT` | 1 ～ 500 |
| 必填 | `offset_w` | `INT` | -4096 ～ 4096 |
| 必填 | `offset_h` | `INT` | -4096 ～ 4096 |
| 必填 | `prepare_type` | `COMBO` | 下拉选项 |
| 必填 | `prepare_intpol` | `COMBO` | 下拉选项 |
| 必填 | `prepare_sharpening` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `ip_adapter_tiled_settings` | `BASIC_PIPE` | — |

<a name="node-49"></a>

### Revision Settings (JPS)

工作流标识 `Revision Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![Revision Settings (JPS) · 接线图](art/node-049.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `rev1_strength` | `FLOAT` | 0 ～ 10 |
| 必填 | `rev2_strength` | `FLOAT` | 0 ～ 10 |
| 必填 | `rev1_noiseaug` | `FLOAT` | 0 ～ 1 |
| 必填 | `rev2_noiseaug` | `FLOAT` | 0 ～ 1 |
| 必填 | `rev1_crop` | `COMBO` | 下拉选项 |
| 必填 | `rev1_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `rev2_crop` | `COMBO` | 下拉选项 |
| 必填 | `rev2_offset` | `INT` | -2048 ～ 2048 |
| 必填 | `crop_intpol` | `COMBO` | 下拉选项 |
| 必填 | `crop_res` | `INT` | 224 ～ 1792 |
| 输出 1 | `revision_settings` | `BASIC_PIPE` | — |

<a name="node-50"></a>

### Sampler Scheduler Settings (JPS)

工作流标识 `Sampler Scheduler Settings (JPS)`　·　菜单 `JPS Nodes/Settings`

![Sampler Scheduler Settings (JPS) · 接线图](art/node-050.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 输出 1 | `sampler_name` | `COMBO` | 下拉选项 |
| 输出 2 | `scheduler` | `COMBO` | 下拉选项 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
