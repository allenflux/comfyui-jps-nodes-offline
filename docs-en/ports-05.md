# JPS Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `Image Prepare Settings (JPS)` · Menu `JPS Nodes/Settings`

![Image Prepare Settings (JPS) · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `offset_width` | `INT` | -99 to 99 |
| Required | `offset_height` | `INT` | -99 to 99 |
| Required | `crop_left` | `INT` | 0 to 90 |
| Required | `crop_right` | `INT` | 0 to 90 |
| Required | `crop_top` | `INT` | 0 to 90 |
| Required | `crop_bottom` | `INT` | 0 to 90 |
| Required | `padding_left` | `INT` | 0 to 500 |
| Required | `padding_right` | `INT` | 0 to 500 |
| Required | `padding_top` | `INT` | 0 to 500 |
| Required | `padding_bottom` | `INT` | 0 to 500 |
| Required | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Output 1 | `imageprepare_settings` | `BASIC_PIPE` | — |

<a name="node-42"></a>

### ImageToImage Settings (JPS)

Workflow ID `ImageToImage Settings (JPS)` · Menu `JPS Nodes/Settings`

![ImageToImage Settings (JPS) · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `img2img_strength` | `INT` | 0 to 100 |
| Required | `inpaint_strength` | `INT` | 2 to 100 |
| Required | `inpaint_grow_mask` | `INT` | 0 to 200 |
| Required | `unsampler_strength` | `INT` | 0 to 100 |
| Required | `unsampler_cfg` | `FLOAT` | 1 to 10 |
| Required | `unsampler_sampler` | `COMBO` | Dropdown |
| Required | `unsampler_scheduler` | `COMBO` | Dropdown |
| Output 1 | `img2img_settings` | `BASIC_PIPE` | — |

<a name="node-43"></a>

### InstantID Mask Prepare Settings (JPS)

Workflow ID `InstantID Mask Prepare Settings (JPS)` · Menu `JPS Nodes/Settings`

![InstantID Mask Prepare Settings (JPS) · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask_type` | `COMBO` | Dropdown |
| Required | `resize_to` | `COMBO` | Dropdown |
| Required | `resize_type` | `COMBO` | Dropdown |
| Required | `offset_width` | `INT` | -99 to 99 |
| Required | `offset_height` | `INT` | -99 to 99 |
| Required | `crop_left` | `INT` | 0 to 90 |
| Required | `crop_right` | `INT` | 0 to 90 |
| Required | `crop_top` | `INT` | 0 to 90 |
| Required | `crop_bottom` | `INT` | 0 to 90 |
| Required | `padding_left` | `INT` | 0 to 500 |
| Required | `padding_right` | `INT` | 0 to 500 |
| Required | `padding_top` | `INT` | 0 to 500 |
| Required | `padding_bottom` | `INT` | 0 to 500 |
| Required | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Output 1 | `imageprepare_settings` | `BASIC_PIPE` | — |

<a name="node-44"></a>

### InstantID Pose Prepare Settings (JPS)

Workflow ID `InstantID Pose Prepare Settings (JPS)` · Menu `JPS Nodes/Settings`

![InstantID Pose Prepare Settings (JPS) · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resize_to` | `COMBO` | Dropdown |
| Required | `offset_width` | `INT` | -99 to 99 |
| Required | `offset_height` | `INT` | -99 to 99 |
| Required | `crop_left` | `INT` | 0 to 90 |
| Required | `crop_right` | `INT` | 0 to 90 |
| Required | `crop_top` | `INT` | 0 to 90 |
| Required | `crop_bottom` | `INT` | 0 to 90 |
| Required | `padding_left` | `INT` | 0 to 500 |
| Required | `padding_right` | `INT` | 0 to 500 |
| Required | `padding_top` | `INT` | 0 to 500 |
| Required | `padding_bottom` | `INT` | 0 to 500 |
| Required | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Required | `flip` | `COMBO` | Dropdown |
| Output 1 | `imageprepare_settings` | `BASIC_PIPE` | — |

<a name="node-45"></a>

### InstantID Settings (JPS)

Workflow ID `InstantID Settings (JPS)` · Menu `JPS Nodes/Settings`

![InstantID Settings (JPS) · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ip_weight` | `FLOAT` | 0 to 1 |
| Required | `cn_strength` | `FLOAT` | 0 to 10 |
| Required | `noise` | `FLOAT` | 0.0 to 1.0 |
| Required | `start` | `FLOAT` | 0 to 1 |
| Required | `end` | `FLOAT` | 0 to 1 |
| Output 1 | `instantid_settings` | `BASIC_PIPE` | — |

<a name="node-46"></a>

### InstantID Source Prepare Settings (JPS)

Workflow ID `InstantID Source Prepare Settings (JPS)` · Menu `JPS Nodes/Settings`

![InstantID Source Prepare Settings (JPS) · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resize_to` | `COMBO` | Dropdown |
| Required | `offset_width` | `INT` | -99 to 99 |
| Required | `offset_height` | `INT` | -99 to 99 |
| Required | `crop_left` | `INT` | 0 to 90 |
| Required | `crop_right` | `INT` | 0 to 90 |
| Required | `crop_top` | `INT` | 0 to 90 |
| Required | `crop_bottom` | `INT` | 0 to 90 |
| Required | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Required | `flip` | `COMBO` | Dropdown |
| Output 1 | `imageprepare_settings` | `BASIC_PIPE` | — |

<a name="node-47"></a>

### IP Adapter Settings (JPS)

Workflow ID `IP Adapter Settings (JPS)` · Menu `JPS Nodes/Settings`

![IP Adapter Settings (JPS) · wiring diagram](../docs-cn/art/node-047.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipa_weight` | `FLOAT` | 0 to 3 |
| Required | `ipa_wtype` | `COMBO` | Dropdown |
| Required | `ipa_noise` | `FLOAT` | 0 to 1 |
| Required | `ipa_start` | `FLOAT` | 0 to 1 |
| Required | `ipa_stop` | `FLOAT` | 0 to 1 |
| Required | `ipa_crop` | `COMBO` | Dropdown |
| Required | `ipa_zoom` | `FLOAT` | 1 to 5 |
| Required | `ipa_offset_x` | `INT` | -4096 to 4096 |
| Required | `ipa_offset_y` | `INT` | -4096 to 4096 |
| Required | `ipa_mask` | `COMBO` | Dropdown |
| Required | `crop_intpol` | `COMBO` | Dropdown |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Required | `ipa_model` | `COMBO` | Dropdown |
| Output 1 | `ip_adapter_single_settings` | `BASIC_PIPE` | — |

<a name="node-48"></a>

### IP Adapter Tiled Settings (JPS)

Workflow ID `IP Adapter Tiled Settings (JPS)` · Menu `JPS Nodes/Settings`

![IP Adapter Tiled Settings (JPS) · wiring diagram](../docs-cn/art/node-048.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipa_model` | `COMBO` | Dropdown |
| Required | `ipa_wtype` | `COMBO` | Dropdown |
| Required | `ipa_weight` | `FLOAT` | 0 to 3 |
| Required | `ipa_noise` | `FLOAT` | 0 to 1 |
| Required | `ipa_start` | `FLOAT` | 0 to 1 |
| Required | `ipa_end` | `FLOAT` | 0 to 1 |
| Required | `tile_short` | `INT` | 1 to 5 |
| Required | `tile_weight` | `FLOAT` | 0 to 1 |
| Required | `zoom` | `INT` | 1 to 500 |
| Required | `offset_w` | `INT` | -4096 to 4096 |
| Required | `offset_h` | `INT` | -4096 to 4096 |
| Required | `prepare_type` | `COMBO` | Dropdown |
| Required | `prepare_intpol` | `COMBO` | Dropdown |
| Required | `prepare_sharpening` | `FLOAT` | 0 to 1 |
| Output 1 | `ip_adapter_tiled_settings` | `BASIC_PIPE` | — |

<a name="node-49"></a>

### Revision Settings (JPS)

Workflow ID `Revision Settings (JPS)` · Menu `JPS Nodes/Settings`

![Revision Settings (JPS) · wiring diagram](../docs-cn/art/node-049.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `rev1_strength` | `FLOAT` | 0 to 10 |
| Required | `rev2_strength` | `FLOAT` | 0 to 10 |
| Required | `rev1_noiseaug` | `FLOAT` | 0 to 1 |
| Required | `rev2_noiseaug` | `FLOAT` | 0 to 1 |
| Required | `rev1_crop` | `COMBO` | Dropdown |
| Required | `rev1_offset` | `INT` | -2048 to 2048 |
| Required | `rev2_crop` | `COMBO` | Dropdown |
| Required | `rev2_offset` | `INT` | -2048 to 2048 |
| Required | `crop_intpol` | `COMBO` | Dropdown |
| Required | `crop_res` | `INT` | 224 to 1792 |
| Output 1 | `revision_settings` | `BASIC_PIPE` | — |

<a name="node-50"></a>

### Sampler Scheduler Settings (JPS)

Workflow ID `Sampler Scheduler Settings (JPS)` · Menu `JPS Nodes/Settings`

![Sampler Scheduler Settings (JPS) · wiring diagram](../docs-cn/art/node-050.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Output 1 | `sampler_name` | `COMBO` | Dropdown |
| Output 2 | `scheduler` | `COMBO` | Dropdown |

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)
