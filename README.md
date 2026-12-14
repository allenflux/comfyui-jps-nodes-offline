<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="JPS Nodes · 切换提示词与控制条件以比较构图"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/166-jps-image-width.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

把图像裁剪、SDXL 文本编码和 ControlNet 预处理配置拆成可复用的参数组。通过开关切换条件分支，便于比较多种构图。

## 使用示例

![准备两套提示词 → 分别编码文本条件 → 通过开关选择条件 → 接入采样器对比构图](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.3**　·　**72** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-jps-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **CLIPTextEncode SDXL Plus (JPS)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CLIPTextEncode SDXL Plus (JPS)](docs-cn/ports-01.md#node-1) | `CLIPTextEncode SDXL Plus (JPS)` | 6 / 0 | `CONDITIONING` |
| [Lora Loader (JPS)](docs-cn/ports-01.md#node-2) | `Lora Loader (JPS)` | 6 / 0 | `MODEL` · `CLIP` |
| [Save Images Plus (JPS)](docs-cn/ports-01.md#node-3) | `Save Images Plus (JPS)` | 2 / 0 | `INT` |
| [Crop Image Square (JPS)](docs-cn/ports-01.md#node-4) | `Crop Image Square (JPS)` | 8 / 0 | `IMAGE` |
| [Crop Image TargetSize (JPS)](docs-cn/ports-01.md#node-5) | `Crop Image TargetSize (JPS)` | 7 / 0 | `IMAGE` |
| [Get Image Size (JPS)](docs-cn/ports-01.md#node-6) | `Get Image Size (JPS)` | 1 / 0 | `INT` |
| [Prepare Image (JPS)](docs-cn/ports-01.md#node-7) | `Prepare Image (JPS)` | 9 / 0 | `IMAGE` |
| [Prepare Image Plus (JPS)](docs-cn/ports-01.md#node-8) | `Prepare Image Plus (JPS)` | 17 / 0 | `IMAGE` |
| [Prepare Image Tiled IPA (JPS)](docs-cn/ports-01.md#node-9) | `Prepare Image Tiled IPA (JPS)` | 10 / 0 | `IMAGE` |
| [Largest Int (JPS)](docs-cn/ports-01.md#node-10) | `Largest Int (JPS)` | 2 / 0 | `INT` |
| [Multiply Float Float (JPS)](docs-cn/ports-02.md#node-11) | `Multiply Float Float (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Multiply Int Float (JPS)](docs-cn/ports-02.md#node-12) | `Multiply Int Float (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Multiply Int Int (JPS)](docs-cn/ports-02.md#node-13) | `Multiply Int Int (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Resolution Multiply (JPS)](docs-cn/ports-02.md#node-14) | `Resolution Multiply (JPS)` | 3 / 0 | `INT` |
| [SDXL Recommended Resolution Calc (JPS)](docs-cn/ports-02.md#node-15) | `SDXL Recommended Resolution Calc (JPS)` | 2 / 0 | `INT` |
| [Substract Int Int (JPS)](docs-cn/ports-02.md#node-16) | `Substract Int Int (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Crop Image Pipe (JPS)](docs-cn/ports-02.md#node-17) | `Crop Image Pipe (JPS)` | 1 / 0 | `COMBO` · `INT` |
| [CtrlNet CannyEdge Pipe (JPS)](docs-cn/ports-02.md#node-18) | `CtrlNet CannyEdge Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [CtrlNet MiDaS Pipe (JPS)](docs-cn/ports-02.md#node-19) | `CtrlNet MiDaS Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [CtrlNet OpenPose Pipe (JPS)](docs-cn/ports-02.md#node-20) | `CtrlNet OpenPose Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` · `COMBO` |
| [CtrlNet ZoeDepth Pipe (JPS)](docs-cn/ports-03.md#node-21) | `CtrlNet ZoeDepth Pipe (JPS)` | 1 / 0 | `INT` · `FLOAT` |
| [Image Prepare Pipe (JPS)](docs-cn/ports-03.md#node-22) | `Image Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [Images Masks MultiPipe (JPS)](docs-cn/ports-03.md#node-23) | `Images Masks MultiPipe (JPS)` | 0 / 9 | `IMAGE` · `MASK` · `MODEL` |
| [ImageToImage Pipe (JPS)](docs-cn/ports-03.md#node-24) | `ImageToImage Pipe (JPS)` | 1 / 0 | `FLOAT` · `INT` · `COMBO` |
| [InstantID Mask Prepare Pipe (JPS)](docs-cn/ports-03.md#node-25) | `InstantID Mask Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [InstantID Pipe (JPS)](docs-cn/ports-03.md#node-26) | `InstantID Pipe (JPS)` | 1 / 0 | `FLOAT` |
| [InstantID Pose Prepare Pipe (JPS)](docs-cn/ports-03.md#node-27) | `InstantID Pose Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [InstantID Source Prepare Pipe (JPS)](docs-cn/ports-03.md#node-28) | `InstantID Source Prepare Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [IP Adapter Settings Pipe (JPS)](docs-cn/ports-03.md#node-29) | `IP Adapter Settings Pipe (JPS)` | 1 / 0 | `FLOAT` · `COMBO` · `INT` |
| [IP Adapter Tiled Settings Pipe (JPS)](docs-cn/ports-03.md#node-30) | `IP Adapter Tiled Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [Revision Settings Pipe (JPS)](docs-cn/ports-04.md#node-31) | `Revision Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` |
| [SDXL Basic Settings Pipe (JPS)](docs-cn/ports-04.md#node-32) | `SDXL Basic Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` … |
| [SDXL Fundamentals MultiPipe (JPS)](docs-cn/ports-04.md#node-33) | `SDXL Fundamentals MultiPipe (JPS)` | 0 / 10 | `VAE` · `MODEL` · `CLIP` … |
| [SDXL Settings Pipe (JPS)](docs-cn/ports-04.md#node-34) | `SDXL Settings Pipe (JPS)` | 1 / 0 | `INT` · `COMBO` · `FLOAT` … |
| [Crop Image Settings (JPS)](docs-cn/ports-04.md#node-35) | `Crop Image Settings (JPS)` | 5 / 0 | `BASIC_PIPE` |
| [CtrlNet CannyEdge Settings (JPS)](docs-cn/ports-04.md#node-36) | `CtrlNet CannyEdge Settings (JPS)` | 6 / 0 | `BASIC_PIPE` |
| [CtrlNet MiDaS Settings (JPS)](docs-cn/ports-04.md#node-37) | `CtrlNet MiDaS Settings (JPS)` | 6 / 0 | `BASIC_PIPE` |
| [CtrlNet OpenPose Settings (JPS)](docs-cn/ports-04.md#node-38) | `CtrlNet OpenPose Settings (JPS)` | 7 / 0 | `BASIC_PIPE` |
| [CtrlNet ZoeDepth Settings (JPS)](docs-cn/ports-04.md#node-39) | `CtrlNet ZoeDepth Settings (JPS)` | 4 / 0 | `BASIC_PIPE` |
| [Generation TXT IMG Settings (JPS)](docs-cn/ports-04.md#node-40) | `Generation TXT IMG Settings (JPS)` | 2 / 0 | `INT` · `FLOAT` |
| [Image Prepare Settings (JPS)](docs-cn/ports-05.md#node-41) | `Image Prepare Settings (JPS)` | 12 / 0 | `BASIC_PIPE` |
| [ImageToImage Settings (JPS)](docs-cn/ports-05.md#node-42) | `ImageToImage Settings (JPS)` | 7 / 0 | `BASIC_PIPE` |
| [InstantID Mask Prepare Settings (JPS)](docs-cn/ports-05.md#node-43) | `InstantID Mask Prepare Settings (JPS)` | 15 / 0 | `BASIC_PIPE` |
| [InstantID Pose Prepare Settings (JPS)](docs-cn/ports-05.md#node-44) | `InstantID Pose Prepare Settings (JPS)` | 14 / 0 | `BASIC_PIPE` |
| [InstantID Settings (JPS)](docs-cn/ports-05.md#node-45) | `InstantID Settings (JPS)` | 5 / 0 | `BASIC_PIPE` |
| [InstantID Source Prepare Settings (JPS)](docs-cn/ports-05.md#node-46) | `InstantID Source Prepare Settings (JPS)` | 10 / 0 | `BASIC_PIPE` |
| [IP Adapter Settings (JPS)](docs-cn/ports-05.md#node-47) | `IP Adapter Settings (JPS)` | 13 / 0 | `BASIC_PIPE` |
| [IP Adapter Tiled Settings (JPS)](docs-cn/ports-05.md#node-48) | `IP Adapter Tiled Settings (JPS)` | 14 / 0 | `BASIC_PIPE` |
| [Revision Settings (JPS)](docs-cn/ports-05.md#node-49) | `Revision Settings (JPS)` | 10 / 0 | `BASIC_PIPE` |
| [Sampler Scheduler Settings (JPS)](docs-cn/ports-05.md#node-50) | `Sampler Scheduler Settings (JPS)` | 2 / 0 | `COMBO` |
| [SDXL Basic Settings (JPS)](docs-cn/ports-06.md#node-51) | `SDXL Basic Settings (JPS)` | 12 / 0 | `BASIC_PIPE` |
| [SDXL Resolutions (JPS)](docs-cn/ports-06.md#node-52) | `SDXL Resolutions (JPS)` | 1 / 0 | `INT` |
| [SDXL Settings (JPS)](docs-cn/ports-06.md#node-53) | `SDXL Settings (JPS)` | 9 / 0 | `BASIC_PIPE` |
| [SDXL Prompt Styler (JPS)](docs-cn/ports-06.md#node-54) | `SDXL Prompt Styler (JPS)` | 9 / 0 | `STRING` |
| [Conditioning Switch (JPS)](docs-cn/ports-06.md#node-55) | `Conditioning Switch (JPS)` | 1 / 5 | `CONDITIONING` |
| [ControlNet Switch (JPS)](docs-cn/ports-06.md#node-56) | `ControlNet Switch (JPS)` | 1 / 5 | `CONTROL_NET` |
| [Disable Enable Switch (JPS)](docs-cn/ports-06.md#node-57) | `Disable Enable Switch (JPS)` | 3 / 0 | `COMBO` |
| [Enable Disable Switch (JPS)](docs-cn/ports-06.md#node-58) | `Enable Disable Switch (JPS)` | 3 / 0 | `COMBO` |
| [Image Switch (JPS)](docs-cn/ports-06.md#node-59) | `Image Switch (JPS)` | 1 / 5 | `IMAGE` |
| [Integer Switch (JPS)](docs-cn/ports-06.md#node-60) | `Integer Switch (JPS)` | 1 / 5 | `INT` |
| [IPA Switch (JPS)](docs-cn/ports-07.md#node-61) | `IPA Switch (JPS)` | 1 / 5 | `IPADAPTER` |
| [Latent Switch (JPS)](docs-cn/ports-07.md#node-62) | `Latent Switch (JPS)` | 1 / 5 | `LATENT` |
| [Mask Switch (JPS)](docs-cn/ports-07.md#node-63) | `Mask Switch (JPS)` | 1 / 5 | `MASK` |
| [Model Switch (JPS)](docs-cn/ports-07.md#node-64) | `Model Switch (JPS)` | 1 / 5 | `MODEL` |
| [VAE Switch (JPS)](docs-cn/ports-07.md#node-65) | `VAE Switch (JPS)` | 1 / 5 | `VAE` |
| [Get Date Time String (JPS)](docs-cn/ports-07.md#node-66) | `Get Date Time String (JPS)` | 1 / 0 | `STRING` |
| [SDXL Prompt Handling (JPS)](docs-cn/ports-07.md#node-67) | `SDXL Prompt Handling (JPS)` | 3 / 0 | `STRING` |
| [SDXL Prompt Handling Plus (JPS)](docs-cn/ports-07.md#node-68) | `SDXL Prompt Handling Plus (JPS)` | 3 / 0 | `STRING` |
| [Text Concatenate (JPS)](docs-cn/ports-07.md#node-69) | `Text Concatenate (JPS)` | 1 / 5 | `STRING` |
| [Text Prompt (JPS)](docs-cn/ports-07.md#node-70) | `Text Prompt (JPS)` | 1 / 0 | `STRING` |
| [Text Prompt Combo (JPS)](docs-cn/ports-08.md#node-71) | `Text Prompt Combo (JPS)` | 2 / 0 | `STRING` |
| [Time Seed (JPS)](docs-cn/ports-08.md#node-72) | `Time Seed (JPS)` | 1 / 0 | `INT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-jps-nodes-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_JPS-Nodes](https://github.com/JPS-GER/ComfyUI_JPS-Nodes) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`6` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
