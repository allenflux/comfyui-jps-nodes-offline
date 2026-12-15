# JPS Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `CtrlNet ZoeDepth Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![CtrlNet ZoeDepth Pipe (JPS) · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `zoedepth_settings` | `BASIC_PIPE` | — |
| Output 1 | `zoe_source` | `INT` | Integer |
| Output 2 | `zoe_strength` | `FLOAT` | Float |
| Output 3 | `zoe_start` | `FLOAT` | Float |
| Output 4 | `zoe_end` | `FLOAT` | Float |

<a name="node-22"></a>

### Image Prepare Pipe (JPS)

Workflow ID `Image Prepare Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![Image Prepare Pipe (JPS) · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `imageprepare_settings` | `BASIC_PIPE` | — |
| Output 1 | `offset_width` | `INT` | Integer |
| Output 2 | `offset_height` | `INT` | Integer |
| Output 3 | `crop_left` | `INT` | Integer |
| Output 4 | `crop_right` | `INT` | Integer |
| Output 5 | `crop_top` | `INT` | Integer |
| Output 6 | `crop_bottom` | `INT` | Integer |
| Output 7 | `padding_left` | `INT` | Integer |
| Output 8 | `padding_right` | `INT` | Integer |
| Output 9 | `padding_top` | `INT` | Integer |
| Output 10 | `padding_bottom` | `INT` | Integer |
| Output 11 | `interpolation` | `COMBO` | Dropdown |
| Output 12 | `sharpening` | `FLOAT` | Float |

<a name="node-23"></a>

### Images Masks MultiPipe (JPS)

Workflow ID `Images Masks MultiPipe (JPS)` · Menu `JPS Nodes/Pipes`

![Images Masks MultiPipe (JPS) · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `generation_img` | `IMAGE` | Image batch |
| Optional | `generation_mask` | `MASK` | Mask |
| Optional | `ipa1_img` | `IMAGE` | Image batch |
| Optional | `ipa2_img` | `IMAGE` | Image batch |
| Optional | `ipa1_mask` | `MASK` | Mask |
| Optional | `ipa2_mask` | `MASK` | Mask |
| Optional | `revision1_img` | `IMAGE` | Image batch |
| Optional | `revision2_img` | `IMAGE` | Image batch |
| Optional | `inpaint_model` | `MODEL` | Diffusion model |
| Output 1 | `generation_img` | `IMAGE` | Image batch |
| Output 2 | `generation_mask` | `MASK` | Mask |
| Output 3 | `ipa1_img` | `IMAGE` | Image batch |
| Output 4 | `ipa2_img` | `IMAGE` | Image batch |
| Output 5 | `ipa1_mask` | `MASK` | Mask |
| Output 6 | `ipa2_mask` | `MASK` | Mask |
| Output 7 | `revision1_img` | `IMAGE` | Image batch |
| Output 8 | `revision2_img` | `IMAGE` | Image batch |
| Output 9 | `inpaint_model` | `MODEL` | Diffusion model |

<a name="node-24"></a>

### ImageToImage Pipe (JPS)

Workflow ID `ImageToImage Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![ImageToImage Pipe (JPS) · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `img2img_settings` | `BASIC_PIPE` | — |
| Output 1 | `img2img_strength` | `FLOAT` | Float |
| Output 2 | `inpaint_strength` | `FLOAT` | Float |
| Output 3 | `inpaint_grow_mask` | `INT` | Integer |
| Output 4 | `unsampler_strength` | `FLOAT` | Float |
| Output 5 | `unsampler_cfg` | `FLOAT` | Float |
| Output 6 | `unsampler_sampler` | `COMBO` | Dropdown |
| Output 7 | `unsampler_scheduler` | `COMBO` | Dropdown |

<a name="node-25"></a>

### InstantID Mask Prepare Pipe (JPS)

Workflow ID `InstantID Mask Prepare Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![InstantID Mask Prepare Pipe (JPS) · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `imageprepare_settings` | `BASIC_PIPE` | — |
| Output 1 | `mask_type` | `INT` | Integer |
| Output 2 | `resize_to` | `INT` | Integer |
| Output 3 | `resize_type` | `COMBO` | Dropdown |
| Output 4 | `offset_width` | `INT` | Integer |
| Output 5 | `offset_height` | `INT` | Integer |
| Output 6 | `crop_left` | `INT` | Integer |
| Output 7 | `crop_right` | `INT` | Integer |
| Output 8 | `crop_top` | `INT` | Integer |
| Output 9 | `crop_bottom` | `INT` | Integer |
| Output 10 | `padding_left` | `INT` | Integer |
| Output 11 | `padding_right` | `INT` | Integer |
| Output 12 | `padding_top` | `INT` | Integer |
| Output 13 | `padding_bottom` | `INT` | Integer |
| Output 14 | `interpolation` | `COMBO` | Dropdown |
| Output 15 | `sharpening` | `FLOAT` | Float |

<a name="node-26"></a>

### InstantID Pipe (JPS)

Workflow ID `InstantID Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![InstantID Pipe (JPS) · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `instantid_settings` | `BASIC_PIPE` | — |
| Output 1 | `ip_weight` | `FLOAT` | Float |
| Output 2 | `cn_strength` | `FLOAT` | Float |
| Output 3 | `noise` | `FLOAT` | Float |
| Output 4 | `start` | `FLOAT` | Float |
| Output 5 | `end` | `FLOAT` | Float |

<a name="node-27"></a>

### InstantID Pose Prepare Pipe (JPS)

Workflow ID `InstantID Pose Prepare Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![InstantID Pose Prepare Pipe (JPS) · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `imageprepare_settings` | `BASIC_PIPE` | — |
| Output 1 | `resize_to` | `INT` | Integer |
| Output 2 | `offset_width` | `INT` | Integer |
| Output 3 | `offset_height` | `INT` | Integer |
| Output 4 | `crop_left` | `INT` | Integer |
| Output 5 | `crop_right` | `INT` | Integer |
| Output 6 | `crop_top` | `INT` | Integer |
| Output 7 | `crop_bottom` | `INT` | Integer |
| Output 8 | `padding_left` | `INT` | Integer |
| Output 9 | `padding_right` | `INT` | Integer |
| Output 10 | `padding_top` | `INT` | Integer |
| Output 11 | `padding_bottom` | `INT` | Integer |
| Output 12 | `interpolation` | `COMBO` | Dropdown |
| Output 13 | `sharpening` | `FLOAT` | Float |
| Output 14 | `flip` | `COMBO` | Dropdown |

<a name="node-28"></a>

### InstantID Source Prepare Pipe (JPS)

Workflow ID `InstantID Source Prepare Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![InstantID Source Prepare Pipe (JPS) · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `imageprepare_settings` | `BASIC_PIPE` | — |
| Output 1 | `resize_to` | `INT` | Integer |
| Output 2 | `offset_width` | `INT` | Integer |
| Output 3 | `offset_height` | `INT` | Integer |
| Output 4 | `crop_left` | `INT` | Integer |
| Output 5 | `crop_right` | `INT` | Integer |
| Output 6 | `crop_top` | `INT` | Integer |
| Output 7 | `crop_bottom` | `INT` | Integer |
| Output 8 | `interpolation` | `COMBO` | Dropdown |
| Output 9 | `sharpening` | `FLOAT` | Float |
| Output 10 | `flip` | `COMBO` | Dropdown |

<a name="node-29"></a>

### IP Adapter Settings Pipe (JPS)

Workflow ID `IP Adapter Settings Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![IP Adapter Settings Pipe (JPS) · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ip_adapter_settings` | `BASIC_PIPE` | — |
| Output 1 | `ipa_weight` | `FLOAT` | Float |
| Output 2 | `ipa_wtype` | `COMBO` | Dropdown |
| Output 3 | `ipa_noise` | `FLOAT` | Float |
| Output 4 | `ipa_start` | `FLOAT` | Float |
| Output 5 | `ipa_stop` | `FLOAT` | Float |
| Output 6 | `ipa_crop` | `COMBO` | Dropdown |
| Output 7 | `ipa_zoom` | `FLOAT` | Float |
| Output 8 | `ipa_offset_x` | `INT` | Integer |
| Output 9 | `ipa_offset_y` | `INT` | Integer |
| Output 10 | `ipa_mask` | `INT` | Integer |
| Output 11 | `crop_intpol` | `COMBO` | Dropdown |
| Output 12 | `sharpening` | `FLOAT` | Float |
| Output 13 | `ipa_model` | `INT` | Integer |

<a name="node-30"></a>

### IP Adapter Tiled Settings Pipe (JPS)

Workflow ID `IP Adapter Tiled Settings Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![IP Adapter Tiled Settings Pipe (JPS) · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ip_adapter_settings` | `BASIC_PIPE` | — |
| Output 1 | `ipa_model` | `INT` | Integer |
| Output 2 | `ipa_wtype` | `COMBO` | Dropdown |
| Output 3 | `ipa_weight` | `FLOAT` | Float |
| Output 4 | `ipa_noise` | `FLOAT` | Float |
| Output 5 | `ipa_start` | `FLOAT` | Float |
| Output 6 | `ipa_end` | `FLOAT` | Float |
| Output 7 | `tile_short` | `INT` | Integer |
| Output 8 | `tile_weight` | `FLOAT` | Float |
| Output 9 | `zoom` | `INT` | Integer |
| Output 10 | `offset_w` | `INT` | Integer |
| Output 11 | `offset_h` | `INT` | Integer |
| Output 12 | `prepare_type` | `INT` | Integer |
| Output 13 | `prepare_intpol` | `COMBO` | Dropdown |
| Output 14 | `prepare_sharpening` | `FLOAT` | Float |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
