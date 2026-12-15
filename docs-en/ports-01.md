# JPS Nodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [CLIPTextEncode SDXL Plus (JPS)](#node-1) | `CLIPTextEncode SDXL Plus (JPS)` | 6 / 0 | `CONDITIONING` |
| [Lora Loader (JPS)](#node-2) | `Lora Loader (JPS)` | 6 / 0 | `MODEL` · `CLIP` |
| [Save Images Plus (JPS)](#node-3) | `Save Images Plus (JPS)` | 2 / 0 | `INT` |
| [Crop Image Square (JPS)](#node-4) | `Crop Image Square (JPS)` | 8 / 0 | `IMAGE` |
| [Crop Image TargetSize (JPS)](#node-5) | `Crop Image TargetSize (JPS)` | 7 / 0 | `IMAGE` |
| [Get Image Size (JPS)](#node-6) | `Get Image Size (JPS)` | 1 / 0 | `INT` |
| [Prepare Image (JPS)](#node-7) | `Prepare Image (JPS)` | 9 / 0 | `IMAGE` |
| [Prepare Image Plus (JPS)](#node-8) | `Prepare Image Plus (JPS)` | 17 / 0 | `IMAGE` |
| [Prepare Image Tiled IPA (JPS)](#node-9) | `Prepare Image Tiled IPA (JPS)` | 10 / 0 | `IMAGE` |
| [Largest Int (JPS)](#node-10) | `Largest Int (JPS)` | 2 / 0 | `INT` |

<a name="node-1"></a>

### CLIPTextEncode SDXL Plus (JPS)

Workflow ID `CLIPTextEncode SDXL Plus (JPS)` · Menu `JPS Nodes/Conditioning`

![CLIPTextEncode SDXL Plus (JPS) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 0 to 12288 |
| Required | `height` | `INT` | 0 to 12288 |
| Required | `res_factor` | `INT` | 1 to 8 |
| Required | `text_pos` | `STRING` | Text |
| Required | `text_neg` | `STRING` | Text |
| Required | `clip` | `CLIP` | Text encoder |
| Output 1 | `cond_pos` | `CONDITIONING` | Conditioning |
| Output 2 | `cond_neg` | `CONDITIONING` | Conditioning |

<a name="node-2"></a>

### Lora Loader (JPS)

Workflow ID `Lora Loader (JPS)` · Menu `JPS Nodes/IO`

![Lora Loader (JPS) · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `switch` | `COMBO` | Dropdown |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |

<a name="node-3"></a>

### Save Images Plus (JPS)

Workflow ID `Save Images Plus (JPS)` · Menu `JPS Nodes/IO`

![Save Images Plus (JPS) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `filename_prefix` | `STRING` | Text |
| Output 1 | `dummy_out` | `INT` | Integer |

This node can serve as a workflow output.

<a name="node-4"></a>

### Crop Image Square (JPS)

Workflow ID `Crop Image Square (JPS)` · Menu `JPS Nodes/Image`

![Crop Image Square (JPS) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `crop_position` | `COMBO` | Dropdown |
| Required | `offset_x` | `INT` | -4096 to 4096 |
| Required | `offset_y` | `INT` | -4096 to 4096 |
| Required | `zoom` | `FLOAT` | 1 to 5 |
| Required | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `target_rez` | `INT` | Integer |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-5"></a>

### Crop Image TargetSize (JPS)

Workflow ID `Crop Image TargetSize (JPS)` · Menu `JPS Nodes/Image`

![Crop Image TargetSize (JPS) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `target_w` | `INT` | Integer |
| Required | `target_h` | `INT` | Integer |
| Required | `crop_position` | `COMBO` | Dropdown |
| Required | `offset` | `INT` | -2048 to 2048 |
| Required | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-6"></a>

### Get Image Size (JPS)

Workflow ID `Get Image Size (JPS)` · Menu `JPS Nodes/Image`

![Get Image Size (JPS) · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

<a name="node-7"></a>

### Prepare Image (JPS)

Workflow ID `Prepare Image (JPS)` · Menu `JPS Nodes/Image`

![Prepare Image (JPS) · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `target_w` | `INT` | Integer |
| Required | `target_h` | `INT` | Integer |
| Required | `crop_w_percent` | `INT` | 10 to 100 |
| Required | `crop_h_percent` | `INT` | 10 to 100 |
| Required | `offset_w` | `INT` | -4096 to 4096 |
| Required | `offset_h` | `INT` | -4096 to 4096 |
| Required | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-8"></a>

### Prepare Image Plus (JPS)

Workflow ID `Prepare Image Plus (JPS)` · Menu `JPS Nodes/Image`

![Prepare Image Plus (JPS) · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `target_w` | `INT` | Integer |
| Required | `target_h` | `INT` | Integer |
| Required | `offset_w` | `INT` | -99 to 99 |
| Required | `offset_h` | `INT` | -99 to 99 |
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
| Required | `resize_type` | `COMBO` | Dropdown |
| Required | `flip` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-9"></a>

### Prepare Image Tiled IPA (JPS)

Workflow ID `Prepare Image Tiled IPA (JPS)` · Menu `JPS Nodes/Image`

![Prepare Image Tiled IPA (JPS) · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `target_w` | `INT` | Integer |
| Required | `target_h` | `INT` | Integer |
| Required | `zoom` | `INT` | 1 to 500 |
| Required | `offset_w` | `INT` | -4096 to 4096 |
| Required | `offset_h` | `INT` | -4096 to 4096 |
| Required | `interpolation` | `COMBO` | `lanczos` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Required | `tile_short` | `INT` | 1 to 5 |
| Required | `prepare_type` | `INT` | 1 to 9 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-10"></a>

### Largest Int (JPS)

Workflow ID `Largest Int (JPS)` · Menu `JPS Nodes/Math`

![Largest Int (JPS) · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `int_a` | `INT` | Integer |
| Required | `int_b` | `INT` | Integer |
| Output 1 | `larger_int` | `INT` | Integer |
| Output 2 | `smaller_int` | `INT` | Integer |
| Output 3 | `is_a_larger` | `INT` | Integer |

[Node index](nodes.md) · [Next](ports-02.md)
