# JPS Nodes

简体中文 · [English](README.en.md)

## 简介

把图像裁剪、SDXL 文本编码和 ControlNet 预处理配置拆成可复用的参数组。

**主要功能**

- 同一节点编码 SDXL 正反向提示词
- 条件开关最多支持五路输入
- 裁剪和 ControlNet 预处理设置可在分支间复用

<a name="catalog"></a>

[查看全部 72 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>切换提示词对比构图</summary>

将两套提示词分别编码，用条件开关选择送往采样器的那一路。比较构图时可以复用相同的裁剪范围和预处理设置，减少其他因素的影响。

相关节点　[CLIPTextEncode SDXL Plus (JPS)](docs-cn/ports-01.md#node-1) · [Conditioning Switch (JPS)](docs-cn/ports-06.md#node-55)

![切换提示词对比构图](docs-cn/art/workflow.svg)

![CLIPTextEncode SDXL Plus (JPS) 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>单独读取图像宽度</summary>

从横向测试图中读取宽高，只将宽度端口的值送入预览。

示例节点　[Get Image Size (JPS)](docs-cn/ports-01.md#node-6)

![单独读取图像宽度](docs-cn/art/node-006.svg)

</details>

## ComfyUI 工作流

[单独读取图像宽度 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/166-jps-image-width.json)

预览文本应包含 `112`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-jps-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Conditioning Switch (JPS)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
