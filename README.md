# Civitai Comfy Nodes

简体中文 · [English](README.en.md)

## 简介

按 Civitai 模型编号和版本号或本地文件名选择基础模型和 LoRA。

**主要功能**

- 按本地文件名或 Civitai 版本选择权重
- 单独调整 LoRA 对模型和 CLIP 的影响
- 基础模型加载器同时输出模型、CLIP 和 VAE

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>为基础模型加载 LoRA</summary>

相关节点　[CivitAI Checkpoint Loader](#node-1) · [CivitAI Lora Loader](#node-2)

![为基础模型加载 LoRA](docs-cn/art/workflow.svg)

![CivitAI Checkpoint Loader 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [CivitAI Checkpoint Loader](#node-1)。

按本地文件名或 Civitai 版本选择基础模型和 LoRA。将模型与文本编码器分别接入加载器，再独立调整两路权重。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install civitai-comfy-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `CivitAI Lora Loader`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>CivitAI Checkpoint Loader</summary>

工作流标识 `CivitAI_Checkpoint_Loader`　·　菜单 `CivitAI/Loaders`

![CivitAI Checkpoint Loader · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_air` | `STRING` | 文本 |
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 可选 | `api_key` | `STRING` | 文本 |
| 可选 | `download_chunks` | `INT` | 1 ～ 12 |
| 可选 | `download_path` | `COMBO` | 下拉选项 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `VAE` | `VAE` | 图像编解码器 |

</details>

<a name="node-2"></a>

<details>
<summary>CivitAI Lora Loader</summary>

工作流标识 `CivitAI_Lora_Loader`　·　菜单 `CivitAI/Loaders`

![CivitAI Lora Loader · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `lora_air` | `STRING` | 文本 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `api_key` | `STRING` | 文本 |
| 可选 | `download_chunks` | `INT` | 1 ～ 12 |
| 可选 | `download_path` | `COMBO` | 下拉选项 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# civitai-comfy-nodes-offline

Offline-ready, memory-guarded repackaging of [civitai_comfy_nodes](https://github.com/civitai/civitai_comfy_nodes) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
