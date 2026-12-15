# JPS Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Revision Settings Pipe (JPS)](#node-31) | `Revision Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [SDXL Basic Settings Pipe (JPS)](#node-32) | `SDXL Basic Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` … |
| [SDXL Fundamentals MultiPipe (JPS)](#node-33) | `SDXL Fundamentals MultiPipe (JPS)` | 0 / 10 | `VAE` · `MODEL` · `CLIP` … |
| [SDXL Settings Pipe (JPS)](#node-34) | `SDXL Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` … |
| [Crop Image Settings (JPS)](#node-35) | `Crop Image Settings (JPS)` | 5 / 0 | `BASIC_PIPE` |
| [CtrlNet CannyEdge Settings (JPS)](#node-36) | `CtrlNet CannyEdge Settings (JPS)` | 6 / 0 | `BASIC_PIPE` |
| [CtrlNet MiDaS Settings (JPS)](#node-37) | `CtrlNet MiDaS Settings (JPS)` | 6 / 0 | `BASIC_PIPE` |
| [CtrlNet OpenPose Settings (JPS)](#node-38) | `CtrlNet OpenPose Settings (JPS)` | 7 / 0 | `BASIC_PIPE` |
| [CtrlNet ZoeDepth Settings (JPS)](#node-39) | `CtrlNet ZoeDepth Settings (JPS)` | 4 / 0 | `BASIC_PIPE` |
| [Generation TXT IMG Settings (JPS)](#node-40) | `Generation TXT IMG Settings (JPS)` | 2 / 0 | `INT` · `FLOAT` |

<a name="node-31"></a>

### Revision Settings Pipe (JPS)

Workflow ID `Revision Settings Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![Revision Settings Pipe (JPS) · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `revision_settings` | `BASIC_PIPE` | — |
| Output 1 | `crop_res` | `INT` | Integer |
| Output 2 | `crop_intpol` | `COMBO` | Dropdown |
| Output 3 | `rev1_crop` | `COMBO` | Dropdown |
| Output 4 | `rev1_offset` | `INT` | Integer |
| Output 5 | `rev2_crop` | `COMBO` | Dropdown |
| Output 6 | `rev2_offset` | `INT` | Integer |
| Output 7 | `rev1_strength` | `FLOAT` | Float |
| Output 8 | `rev2_strength` | `FLOAT` | Float |
| Output 9 | `rev1_noiseaug` | `FLOAT` | Float |
| Output 10 | `rev2_noiseaug` | `FLOAT` | Float |

<a name="node-32"></a>

### SDXL Basic Settings Pipe (JPS)

Workflow ID `SDXL Basic Settings Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![SDXL Basic Settings Pipe (JPS) · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sdxl_basic_settings` | `BASIC_PIPE` | — |
| Output 1 | `image_res` | `INT` | Integer |
| Output 2 | `width` | `INT` | Integer |
| Output 3 | `height` | `INT` | Integer |
| Output 4 | `sampler_name` | `COMBO` | Dropdown |
| Output 5 | `scheduler` | `COMBO` | Dropdown |
| Output 6 | `steps_total` | `INT` | Integer |
| Output 7 | `step_split` | `INT` | Integer |
| Output 8 | `cfg` | `FLOAT` | Float |
| Output 9 | `cfg_rescale` | `FLOAT` | Float |
| Output 10 | `cfg_refiner` | `FLOAT` | Float |
| Output 11 | `ascore_refiner` | `FLOAT` | Float |
| Output 12 | `res_factor` | `INT` | Integer |
| Output 13 | `clip_skip` | `INT` | Integer |
| Output 14 | `filename` | `STRING` | Text |

<a name="node-33"></a>

### SDXL Fundamentals MultiPipe (JPS)

Workflow ID `SDXL Fundamentals MultiPipe (JPS)` · Menu `JPS Nodes/Pipes`

![SDXL Fundamentals MultiPipe (JPS) · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `vae` | `VAE` | VAE |
| Optional | `model_base` | `MODEL` | Diffusion model |
| Optional | `model_refiner` | `MODEL` | Diffusion model |
| Optional | `clip_base` | `CLIP` | Text encoder |
| Optional | `clip_refiner` | `CLIP` | Text encoder |
| Optional | `pos_base` | `CONDITIONING` | Conditioning |
| Optional | `neg_base` | `CONDITIONING` | Conditioning |
| Optional | `pos_refiner` | `CONDITIONING` | Conditioning |
| Optional | `neg_refiner` | `CONDITIONING` | Conditioning |
| Optional | `seed` | `INT` | Integer |
| Output 1 | `vae` | `VAE` | VAE |
| Output 2 | `model_base` | `MODEL` | Diffusion model |
| Output 3 | `model_refiner` | `MODEL` | Diffusion model |
| Output 4 | `clip_base` | `CLIP` | Text encoder |
| Output 5 | `clip_refiner` | `CLIP` | Text encoder |
| Output 6 | `pos_base` | `CONDITIONING` | Conditioning |
| Output 7 | `neg_base` | `CONDITIONING` | Conditioning |
| Output 8 | `pos_refiner` | `CONDITIONING` | Conditioning |
| Output 9 | `neg_refiner` | `CONDITIONING` | Conditioning |
| Output 10 | `seed` | `INT` | Integer |

<a name="node-34"></a>

### SDXL Settings Pipe (JPS)

Workflow ID `SDXL Settings Pipe (JPS)` · Menu `JPS Nodes/Pipes`

![SDXL Settings Pipe (JPS) · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sdxl_settings` | `BASIC_PIPE` | — |
| Output 1 | `image_res` | `INT` | Integer |
| Output 2 | `width` | `INT` | Integer |
| Output 3 | `height` | `INT` | Integer |
| Output 4 | `res_factor` | `INT` | Integer |
| Output 5 | `sampler_name` | `COMBO` | Dropdown |
| Output 6 | `scheduler` | `COMBO` | Dropdown |
| Output 7 | `steps` | `INT` | Integer |
| Output 8 | `cfg` | `FLOAT` | Float |
| Output 9 | `cfg_rescale` | `FLOAT` | Float |
| Output 10 | `clip_skip` | `INT` | Integer |
| Output 11 | `filename` | `STRING` | Text |

<a name="node-35"></a>

### Crop Image Settings (JPS)

Workflow ID `Crop Image Settings (JPS)` · Menu `JPS Nodes/Settings`

![Crop Image Settings (JPS) · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `source_crop_pos` | `COMBO` | Dropdown |
| Required | `source_crop_offset` | `INT` | -2048 to 2048 |
| Required | `support_crop_pos` | `COMBO` | Dropdown |
| Required | `support_crop_offset` | `INT` | -2048 to 2048 |
| Required | `crop_intpol` | `COMBO` | Dropdown |
| Output 1 | `cropimage_settings` | `BASIC_PIPE` | — |

<a name="node-36"></a>

### CtrlNet CannyEdge Settings (JPS)

Workflow ID `CtrlNet CannyEdge Settings (JPS)` · Menu `JPS Nodes/Settings`

![CtrlNet CannyEdge Settings (JPS) · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cannyedge_from` | `COMBO` | Dropdown |
| Required | `cannyedge_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `cannyedge_start` | `FLOAT` | 0.0 to 1.0 |
| Required | `cannyedge_end` | `FLOAT` | 0.0 to 1.0 |
| Required | `cannyedge_low` | `INT` | 0 to 255 |
| Required | `cannyedge_high` | `INT` | 0 to 255 |
| Output 1 | `cannyedge_settings` | `BASIC_PIPE` | — |

<a name="node-37"></a>

### CtrlNet MiDaS Settings (JPS)

Workflow ID `CtrlNet MiDaS Settings (JPS)` · Menu `JPS Nodes/Settings`

![CtrlNet MiDaS Settings (JPS) · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `midas_from` | `COMBO` | Dropdown |
| Required | `midas_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `midas_start` | `FLOAT` | 0.0 to 1.0 |
| Required | `midas_end` | `FLOAT` | 0.0 to 1.0 |
| Required | `midas_a` | `FLOAT` | 0.0 to 15.71 |
| Required | `midas_bg` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `midas_settings` | `BASIC_PIPE` | — |

<a name="node-38"></a>

### CtrlNet OpenPose Settings (JPS)

Workflow ID `CtrlNet OpenPose Settings (JPS)` · Menu `JPS Nodes/Settings`

![CtrlNet OpenPose Settings (JPS) · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `openpose_from` | `COMBO` | Dropdown |
| Required | `openpose_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `openpose_start` | `FLOAT` | 0.0 to 1.0 |
| Required | `openpose_end` | `FLOAT` | 0.0 to 1.0 |
| Required | `openpose_body` | `COMBO` | Dropdown |
| Required | `openpose_face` | `COMBO` | Dropdown |
| Required | `openpose_hand` | `COMBO` | Dropdown |
| Output 1 | `openpose_settings` | `BASIC_PIPE` | — |

<a name="node-39"></a>

### CtrlNet ZoeDepth Settings (JPS)

Workflow ID `CtrlNet ZoeDepth Settings (JPS)` · Menu `JPS Nodes/Settings`

![CtrlNet ZoeDepth Settings (JPS) · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `zoe_from` | `COMBO` | Dropdown |
| Required | `zoe_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `zoe_start` | `FLOAT` | 0.0 to 1.0 |
| Required | `zoe_end` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `zoedepth_settings` | `BASIC_PIPE` | — |

<a name="node-40"></a>

### Generation TXT IMG Settings (JPS)

Workflow ID `Generation TXT IMG Settings (JPS)` · Menu `JPS Nodes/Settings`

![Generation TXT IMG Settings (JPS) · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | `Txt2Img` / `Img2Img` |
| Required | `img_percentage` | `INT` | 0 to 100 |
| Output 1 | `gen_mode` | `INT` | Integer |
| Output 2 | `img_strength` | `FLOAT` | Float |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
