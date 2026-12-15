# JPS Nodes

[简体中文](README.md) · English

## About

Switch between prompt conditions and reuse settings for image crops, SDXL text encoding, and ControlNet preprocessing.

**Features**

- Encode both positive and negative SDXL prompts in one node
- Switch among up to five conditioning inputs
- Share crop and ControlNet preprocessing settings across branches

<a name="catalog"></a>

[Browse all 72 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Compare compositions by switching prompts</summary>

1. Prepare two prompt variants.
2. Encode each prompt separately.
3. Select a conditioning branch.
4. Sample and compare compositions.

Nodes · [CLIPTextEncode SDXL Plus (JPS)](docs-en/ports-01.md#node-1) · [Conditioning Switch (JPS)](docs-en/ports-06.md#node-55)

![Compare compositions by switching prompts (Chinese diagram)](docs-cn/art/workflow.svg)

![CLIPTextEncode SDXL Plus (JPS) wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Read image width</summary>

The example measures a landscape image and routes only its width to the preview.

Example node · [Get Image Size (JPS)](docs-en/ports-01.md#node-6)

![Read image width](docs-cn/art/node-006.svg)

</details>

## ComfyUI workflow

[Read image width · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/166-jps-image-width.json)

The preview should contain `112`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-jps-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Conditioning Switch (JPS)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
