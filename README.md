# civitai comfy nodes

按 Civitai 模型编号和版本号或本地文件名选择基础模型和 LoRA。基础模型加载器输出模型、CLIP 和 VAE，LoRA 加载器可分别调整模型与文本编码器的强度。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["选择本地基础模型"] --> B["载入配套的LoRA"] --> C["分别调整两路强度"] --> D["送入文本编码与采样"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.3**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install civitai-comfy-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **CivitAI Checkpoint Loader**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CivitAI Checkpoint Loader](#node-1) | `CivitAI_Checkpoint_Loader` | 2 / 3 | `MODEL` · `CLIP` · `VAE` |
| [CivitAI Lora Loader](#node-2) | `CivitAI_Lora_Loader` | 6 / 3 | `MODEL` · `CLIP` |

<a name="node-1"></a>

### CivitAI Checkpoint Loader

工作流标识 `CivitAI_Checkpoint_Loader`　·　菜单 `CivitAI/Loaders`

```mermaid
flowchart LR
    N["CivitAI Checkpoint Loader"]
    A["ckpt_air · STRING<br/>ckpt_name · COMBO"] -->|必填| N
    B["api_key · STRING<br/>download_chunks · INT<br/>download_path · COMBO"] -->|可选| N
    N -->|输出| Z["MODEL<br/>CLIP<br/>VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### CivitAI Lora Loader

工作流标识 `CivitAI_Lora_Loader`　·　菜单 `CivitAI/Loaders`

```mermaid
flowchart LR
    N["CivitAI Lora Loader"]
    A["model · MODEL<br/>clip · CLIP<br/>lora_air · STRING<br/>lora_name · COMBO<br/>另有 2 项"] -->|必填| N
    B["api_key · STRING<br/>download_chunks · INT<br/>download_path · COMBO"] -->|可选| N
    N -->|输出| Z["MODEL<br/>CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="original"></a>

## 原版说明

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
