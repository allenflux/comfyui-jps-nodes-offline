# JPS Nodes · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [JPS Nodes/Conditioning](#group-1) (1)
- [JPS Nodes/IO](#group-2) (2)
- [JPS Nodes/Image](#group-3) (6)
- [JPS Nodes/Math](#group-4) (7)
- [JPS Nodes/Pipes](#group-5) (18)
- [JPS Nodes/Settings](#group-6) (19)
- [JPS Nodes/Style](#group-7) (1)
- [JPS Nodes/Switches](#group-8) (11)
- [JPS Nodes/Text](#group-9) (7)

</details>

<a name="group-1"></a>

### JPS Nodes/Conditioning

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CLIPTextEncode SDXL Plus (JPS)](ports-01.md#node-1) | `CLIPTextEncode SDXL Plus (JPS)` | 6 / 0 | `CONDITIONING` |

<a name="group-2"></a>

### JPS Nodes/IO

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Lora Loader (JPS)](ports-01.md#node-2) | `Lora Loader (JPS)` | 6 / 0 | `MODEL` · `CLIP` |
| [Save Images Plus (JPS)](ports-01.md#node-3) | `Save Images Plus (JPS)` | 2 / 0 | `INT` |

<a name="group-3"></a>

### JPS Nodes/Image

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Crop Image Square (JPS)](ports-01.md#node-4) | `Crop Image Square (JPS)` | 8 / 0 | `IMAGE` |
| [Crop Image TargetSize (JPS)](ports-01.md#node-5) | `Crop Image TargetSize (JPS)` | 7 / 0 | `IMAGE` |
| [Get Image Size (JPS)](ports-01.md#node-6) | `Get Image Size (JPS)` | 1 / 0 | `INT` |
| [Prepare Image (JPS)](ports-01.md#node-7) | `Prepare Image (JPS)` | 9 / 0 | `IMAGE` |
| [Prepare Image Plus (JPS)](ports-01.md#node-8) | `Prepare Image Plus (JPS)` | 17 / 0 | `IMAGE` |
| [Prepare Image Tiled IPA (JPS)](ports-01.md#node-9) | `Prepare Image Tiled IPA (JPS)` | 10 / 0 | `IMAGE` |

<a name="group-4"></a>

### JPS Nodes/Math

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Largest Int (JPS)](ports-01.md#node-10) | `Largest Int (JPS)` | 2 / 0 | `INT` |
| [Multiply Float Float (JPS)](ports-02.md#node-11) | `Multiply Float Float (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Multiply Int Float (JPS)](ports-02.md#node-12) | `Multiply Int Float (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Multiply Int Int (JPS)](ports-02.md#node-13) | `Multiply Int Int (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Resolution Multiply (JPS)](ports-02.md#node-14) | `Resolution Multiply (JPS)` | 3 / 0 | `INT` |
| [SDXL Recommended Resolution Calc (JPS)](ports-02.md#node-15) | `SDXL Recommended Resolution Calc (JPS)` | 2 / 0 | `INT` |
| [Substract Int Int (JPS)](ports-02.md#node-16) | `Substract Int Int (JPS)` | 2 / 0 | `INT` · `FLOAT` |

<a name="group-5"></a>

### JPS Nodes/Pipes

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Crop Image Pipe (JPS)](ports-02.md#node-17) | `Crop Image Pipe (JPS)` | 1 / 0 | `COMBO` · `INT` |
| [CtrlNet CannyEdge Pipe (JPS)](ports-02.md#node-18) | `CtrlNet CannyEdge Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [CtrlNet MiDaS Pipe (JPS)](ports-02.md#node-19) | `CtrlNet MiDaS Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [CtrlNet OpenPose Pipe (JPS)](ports-02.md#node-20) | `CtrlNet OpenPose Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` · `COMBO` |
| [CtrlNet ZoeDepth Pipe (JPS)](ports-03.md#node-21) | `CtrlNet ZoeDepth Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [Image Prepare Pipe (JPS)](ports-03.md#node-22) | `Image Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [Images Masks MultiPipe (JPS)](ports-03.md#node-23) | `Images Masks MultiPipe (JPS)` | 0 / 9 | `IMAGE` · `MASK` · `MODEL` |
| [ImageToImage Pipe (JPS)](ports-03.md#node-24) | `ImageToImage Pipe (JPS)` | 1 / 0 | `FLOAT` · `INT` · `COMBO` |
| [InstantID Mask Prepare Pipe (JPS)](ports-03.md#node-25) | `InstantID Mask Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [InstantID Pipe (JPS)](ports-03.md#node-26) | `InstantID Pipe (JPS)` | 1 / 0 | `FLOAT` |
| [InstantID Pose Prepare Pipe (JPS)](ports-03.md#node-27) | `InstantID Pose Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [InstantID Source Prepare Pipe (JPS)](ports-03.md#node-28) | `InstantID Source Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [IP Adapter Settings Pipe (JPS)](ports-03.md#node-29) | `IP Adapter Settings Pipe (JPS)` | 1 / 0 | `FLOAT` · `COMBO` · `INT` |
| [IP Adapter Tiled Settings Pipe (JPS)](ports-03.md#node-30) | `IP Adapter Tiled Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [Revision Settings Pipe (JPS)](ports-04.md#node-31) | `Revision Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [SDXL Basic Settings Pipe (JPS)](ports-04.md#node-32) | `SDXL Basic Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` … |
| [SDXL Fundamentals MultiPipe (JPS)](ports-04.md#node-33) | `SDXL Fundamentals MultiPipe (JPS)` | 0 / 10 | `VAE` · `MODEL` · `CLIP` … |
| [SDXL Settings Pipe (JPS)](ports-04.md#node-34) | `SDXL Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` … |

<a name="group-6"></a>

### JPS Nodes/Settings

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Crop Image Settings (JPS)](ports-04.md#node-35) | `Crop Image Settings (JPS)` | 5 / 0 | `BASIC_PIPE` |
| [CtrlNet CannyEdge Settings (JPS)](ports-04.md#node-36) | `CtrlNet CannyEdge Settings (JPS)` | 6 / 0 | `BASIC_PIPE` |
| [CtrlNet MiDaS Settings (JPS)](ports-04.md#node-37) | `CtrlNet MiDaS Settings (JPS)` | 6 / 0 | `BASIC_PIPE` |
| [CtrlNet OpenPose Settings (JPS)](ports-04.md#node-38) | `CtrlNet OpenPose Settings (JPS)` | 7 / 0 | `BASIC_PIPE` |
| [CtrlNet ZoeDepth Settings (JPS)](ports-04.md#node-39) | `CtrlNet ZoeDepth Settings (JPS)` | 4 / 0 | `BASIC_PIPE` |
| [Generation TXT IMG Settings (JPS)](ports-04.md#node-40) | `Generation TXT IMG Settings (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Image Prepare Settings (JPS)](ports-05.md#node-41) | `Image Prepare Settings (JPS)` | 12 / 0 | `BASIC_PIPE` |
| [ImageToImage Settings (JPS)](ports-05.md#node-42) | `ImageToImage Settings (JPS)` | 7 / 0 | `BASIC_PIPE` |
| [InstantID Mask Prepare Settings (JPS)](ports-05.md#node-43) | `InstantID Mask Prepare Settings (JPS)` | 15 / 0 | `BASIC_PIPE` |
| [InstantID Pose Prepare Settings (JPS)](ports-05.md#node-44) | `InstantID Pose Prepare Settings (JPS)` | 14 / 0 | `BASIC_PIPE` |
| [InstantID Settings (JPS)](ports-05.md#node-45) | `InstantID Settings (JPS)` | 5 / 0 | `BASIC_PIPE` |
| [InstantID Source Prepare Settings (JPS)](ports-05.md#node-46) | `InstantID Source Prepare Settings (JPS)` | 10 / 0 | `BASIC_PIPE` |
| [IP Adapter Settings (JPS)](ports-05.md#node-47) | `IP Adapter Settings (JPS)` | 13 / 0 | `BASIC_PIPE` |
| [IP Adapter Tiled Settings (JPS)](ports-05.md#node-48) | `IP Adapter Tiled Settings (JPS)` | 14 / 0 | `BASIC_PIPE` |
| [Revision Settings (JPS)](ports-05.md#node-49) | `Revision Settings (JPS)` | 10 / 0 | `BASIC_PIPE` |
| [Sampler Scheduler Settings (JPS)](ports-05.md#node-50) | `Sampler Scheduler Settings (JPS)` | 2 / 0 | `COMBO` |
| [SDXL Basic Settings (JPS)](ports-06.md#node-51) | `SDXL Basic Settings (JPS)` | 12 / 0 | `BASIC_PIPE` |
| [SDXL Resolutions (JPS)](ports-06.md#node-52) | `SDXL Resolutions (JPS)` | 1 / 0 | `INT` |
| [SDXL Settings (JPS)](ports-06.md#node-53) | `SDXL Settings (JPS)` | 9 / 0 | `BASIC_PIPE` |

<a name="group-7"></a>

### JPS Nodes/Style

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SDXL Prompt Styler (JPS)](ports-06.md#node-54) | `SDXL Prompt Styler (JPS)` | 9 / 0 | `STRING` |

<a name="group-8"></a>

### JPS Nodes/Switches

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Conditioning Switch (JPS)](ports-06.md#node-55) | `Conditioning Switch (JPS)` | 1 / 5 | `CONDITIONING` |
| [ControlNet Switch (JPS)](ports-06.md#node-56) | `ControlNet Switch (JPS)` | 1 / 5 | `CONTROL_NET` |
| [Disable Enable Switch (JPS)](ports-06.md#node-57) | `Disable Enable Switch (JPS)` | 3 / 0 | `COMBO` |
| [Enable Disable Switch (JPS)](ports-06.md#node-58) | `Enable Disable Switch (JPS)` | 3 / 0 | `COMBO` |
| [Image Switch (JPS)](ports-06.md#node-59) | `Image Switch (JPS)` | 1 / 5 | `IMAGE` |
| [Integer Switch (JPS)](ports-06.md#node-60) | `Integer Switch (JPS)` | 1 / 5 | `INT` |
| [IPA Switch (JPS)](ports-07.md#node-61) | `IPA Switch (JPS)` | 1 / 5 | `IPADAPTER` |
| [Latent Switch (JPS)](ports-07.md#node-62) | `Latent Switch (JPS)` | 1 / 5 | `LATENT` |
| [Mask Switch (JPS)](ports-07.md#node-63) | `Mask Switch (JPS)` | 1 / 5 | `MASK` |
| [Model Switch (JPS)](ports-07.md#node-64) | `Model Switch (JPS)` | 1 / 5 | `MODEL` |
| [VAE Switch (JPS)](ports-07.md#node-65) | `VAE Switch (JPS)` | 1 / 5 | `VAE` |

<a name="group-9"></a>

### JPS Nodes/Text

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Get Date Time String (JPS)](ports-07.md#node-66) | `Get Date Time String (JPS)` | 1 / 0 | `STRING` |
| [SDXL Prompt Handling (JPS)](ports-07.md#node-67) | `SDXL Prompt Handling (JPS)` | 3 / 0 | `STRING` |
| [SDXL Prompt Handling Plus (JPS)](ports-07.md#node-68) | `SDXL Prompt Handling Plus (JPS)` | 3 / 0 | `STRING` |
| [Text Concatenate (JPS)](ports-07.md#node-69) | `Text Concatenate (JPS)` | 1 / 5 | `STRING` |
| [Text Prompt (JPS)](ports-07.md#node-70) | `Text Prompt (JPS)` | 1 / 0 | `STRING` |
| [Text Prompt Combo (JPS)](ports-08.md#node-71) | `Text Prompt Combo (JPS)` | 2 / 0 | `STRING` |
| [Time Seed (JPS)](ports-08.md#node-72) | `Time Seed (JPS)` | 1 / 0 | `INT` |
