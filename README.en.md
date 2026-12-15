# Civitai Comfy Nodes

[简体中文](README.md) · English

## About

Select checkpoints and LoRAs by local filename or Civitai version, with separate strength controls for the model and text encoder.

**Features**

- Select weights by local filename or Civitai version
- Set separate LoRA strengths for the model and CLIP
- Load the model, CLIP and VAE from one checkpoint

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Apply a LoRA to a checkpoint</summary>

Nodes · [CivitAI Checkpoint Loader](#node-1) · [CivitAI Lora Loader](#node-2)

![Apply a LoRA to a checkpoint (Chinese diagram)](docs-cn/art/workflow.svg)

![CivitAI Checkpoint Loader wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [CivitAI Checkpoint Loader](#node-1).

1. Choose a local checkpoint.
2. Load a matching LoRA.
3. Tune both strengths independently.
4. Encode text and sample.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install civitai-comfy-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `CivitAI Lora Loader`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>CivitAI Checkpoint Loader</summary>

Workflow ID `CivitAI_Checkpoint_Loader` · Menu `CivitAI/Loaders`

![CivitAI Checkpoint Loader · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_air` | `STRING` | Text |
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Optional | `api_key` | `STRING` | Text |
| Optional | `download_chunks` | `INT` | 1 to 12 |
| Optional | `download_path` | `COMBO` | Dropdown |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `VAE` | `VAE` | VAE |

</details>

<a name="node-2"></a>

<details>
<summary>CivitAI Lora Loader</summary>

Workflow ID `CivitAI_Lora_Loader` · Menu `CivitAI/Loaders`

![CivitAI Lora Loader · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `lora_air` | `STRING` | Text |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Optional | `api_key` | `STRING` | Text |
| Optional | `download_chunks` | `INT` | 1 to 12 |
| Optional | `download_path` | `COMBO` | Dropdown |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
