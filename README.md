<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-wide-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-wide-light.png">
    <img alt="MLX Studio" src="assets/logo-wide-light.png" width="460">
  </picture>
</p>

<p align="center">
  <strong>Native macOS app for the vMLX inference engine on Apple Silicon (M1–M5)</strong>
</p>

<p align="center">
  <a href="https://github.com/jjang-ai/mlxstudio/releases/latest"><img src="https://img.shields.io/github/v/release/jjang-ai/mlxstudio?style=flat-square&label=Latest%20Release&color=4B8BBE" alt="Latest Release"></a>
  <a href="https://github.com/jjang-ai/mlxstudio/releases"><img src="https://img.shields.io/github/downloads/jjang-ai/mlxstudio/total?style=flat-square&label=Downloads&color=2E8B57" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Apple_Silicon-M1%2FM2%2FM3%2FM4%2FM5-191B1F?style=flat-square&logo=apple" alt="Platform">
  <a href="https://mlx.studio"><img src="https://img.shields.io/badge/Website-mlx.studio-202328?style=flat-square" alt="Website"></a>
  <a href="https://github.com/jjang-ai/vmlx/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-orange?style=flat-square" alt="License"></a>
</p>

---

**MLX Studio** is the native macOS desktop app for [vMLX](https://github.com/jjang-ai/vmlx) — run frontier LLMs, vision-language models, 29+ image generation &amp; multi-reference editing models, and local video generation completely offline on Apple Silicon, with OpenAI, Responses, Anthropic, and Ollama compatible APIs built in.

## Screenshots — Studio Graphite

<table>
  <tr>
    <td align="center"><img src="assets/chat-tab.png" width="440" alt="Chat UI"><br><b>Chat Interface (Studio Graphite + Titlebar Telemetry Pill)</b></td>
    <td align="center"><img src="assets/agentic-chat.png" width="440" alt="Multi-turn Reasoning & Tools"><br><b>Multi-Turn Reasoning, Tool Calling &amp; Inline Diffs</b></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/servers-dashboard.png" width="440" alt="Servers Dashboard"><br><b>Multi-Model Servers Dashboard</b></td>
    <td align="center"><img src="assets/session-cache.png" width="440" alt="Prefix Cache Controls"><br><b>Pure-SSD &amp; Linear RAM+SSD Cache Controls</b></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/session-monitor.png" width="440" alt="Live Monitor"><br><b>Live Inference &amp; Token Telemetry Monitor</b></td>
    <td align="center"><img src="assets/models-library.png" width="440" alt="Models Library"><br><b>Built-in Model Browser &amp; Local Library</b></td>
  </tr>
</table>

## Benchmarks on a 128 GB Mac (M5 Max)

| Model &amp; Quantization | Context | Prefill | Decode / Speculative | Memory &amp; Cache Notes |
|---|---|---|---|---|
| **DeepSeek-V4.1-Flash-1214** (`JANGHT1.4`) | `4K → 25K → 1M` | **2,114–2,181 pp/s** (`16K–32K`) | **103–113 tok/s** code (Adaptive DSpark) · **51 tok/s** prose | **917 MB KV @ 1M ctx** (`< 1 GB`) · `< 5 ms` SSD reuse |
| **Gemma 4 26B-A4B-it-qat** (`JANG_4M`) | `4K` | **7,221 pp/s** | **93.6 tok/s** (`270 tok/s eq` @ `S=4`) | Fused Metal GeGLU MoE (`3.89×` faster experts) |
| **Nemotron-3.5-Lightning 30B-A3B** (`JANG_6M`) | `4K` | **5,649 pp/s** | **121.8 tok/s** | Hybrid Mamba-2 SSM + NAX SwitchMLP |
| **Qwen3.8-Flash-Next / 27B** (`JANGH4 / H2`) | `4K` | **2,621 / 1,227 pp/s** | `+43.7%` @ `1K` dense | INT8×INT8 NAX Dual-Z (`cos = 0.999986`) |

## Download

> **[Download the latest signed &amp; notarized DMG from Releases](https://github.com/jjang-ai/mlxstudio/releases/latest)** or **[mlx.studio/download](https://mlx.studio/download/)**

1. Download `vMLX-X.Y.Z-tahoe-arm64.dmg` for macOS 26 Tahoe (recommended), or `vMLX-X.Y.Z-sequoia-arm64.dmg` for macOS 15 Sequoia
2. Open the DMG and drag **vMLX** into your Applications folder
3. Launch from Applications or Spotlight — bundled Python 3.12 runtime included, zero terminal setup required

All releases are Developer ID signed and Apple notarized.

## Features

- **Studio Graphite UI &amp; Titlebar Telemetry Pill** — Layered neutral dark-grey chrome, sculpted platinum `V` brand icon, live macOS titlebar process pill, smooth streaming animations, and 5 UI languages (`EN`, `ZH`, `JA`, `KO`, `ES`)
- **20 Built-In MCP Tools** — File I/O, grep/glob code search, shell execution, git inspection, web fetch/search, clipboard, and inline diff viewer — zero configuration
- **Vision, Reasoning &amp; Multi-Turn Agentic Workflows** — Native support for DeepSeek-V4.1, Gemma 4, Qwen 3.5/3.8, MiniMax M2.7/M3, Nemotron-3.5, MiMo, GPT-OSS, LFM 2.5, and more
- **Pure-SSD &amp; Linear RAM+SSD Prefix Caching** — Pure-SSD mode keeps persistent KV RAM at `0 B` with `< 5 ms` terminal-wait reuse; optional In-RAM cache grows linearly and evicts oldest blocks cleanly at your GB limit
- **29+ Image Generation &amp; Multi-Reference Editing Models** — **MiniMax H3 Image &amp; Turbo** (up to 16-reference editing), **FLUX 3 Klein / Edit**, **Ideogram 4**, **Qwen Image 2.1 + Turbo + Edit-2511**, **Z-Image** (3/4/6/8-bit), **FLUX.2 Klein**, **FIBO 1/2**, **Krea 2**, **SeedVR2** upscaling, PNG/JPEG/WebP output
- **Local Video Generation (`/v1/videos/*`)** — **Wan 2.1 / 2.2** (T2V/I2V/TI2V), **LTX-2 / 2.3 / 2.5 Audio+Video**, **MiniMax H3 Video+Audio**, and **Seedance 1.0 / 1.5 / 2.0**
- **Full API Parity** — OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/images/*`, `/v1/videos/*`), Anthropic (`/v1/messages`), and Ollama (`/api/*`) endpoints ready for Claude Code, Cursor, Cline, and Codex
- **Built-In Converter &amp; JANG Quantization** — Convert GGUF models to MLX or quantize to JANG/JANGH/JANGT right inside the app
- **Multi-Mac Distributed Inference** — Pool Apple Silicon Macs over Thunderbolt 5, Ethernet, WiFi, or Tailscale

## System Requirements

| Requirement | Minimum |
|---|---|
| **macOS** | 14.0 Sonoma or later (15 Sequoia &amp; 26 Tahoe builds provided) |
| **Chip** | Apple Silicon (**M1, M2, M3, M4, M5** — any variant) |
| **Memory** | 8 GB (16 GB+ recommended; 128 GB runs frontier MoE models like DeepSeek-V4.1-1214 locally) |

## Build from Source

Source code lives in [jjang-ai/vmlx](https://github.com/jjang-ai/vmlx):

```bash
git clone https://github.com/jjang-ai/vmlx.git
cd vmlx
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
cd panel && npm install && npm run build
```

## Links

- Website: [mlx.studio](https://mlx.studio) · Engine: [vmlx.net](https://vmlx.net)
- Source &amp; Issues: [github.com/jjang-ai/vmlx](https://github.com/jjang-ai/vmlx)
- JANG Models: [huggingface.co/JANGQ-AI](https://huggingface.co/JANGQ-AI)
