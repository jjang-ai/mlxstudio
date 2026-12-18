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

## Benchmarks — 128 GB MacBook Pro &amp; Mac Studio (`v1.6.99`)

### 128 GB MacBook Pro (Apple M5 Max, 614 GB/s)

| Model &amp; Quantization | Context | Prefill | Decode / Speculative | Memory &amp; Cache Notes |
|---|---|---|---|---|
| **DeepSeek-V4.1-Flash-1214** (`JANGHT1.4`) | `4K → 32K → 207K` | **2,113 pp/s** (`32K`) · `2,008` (`8K`) · `1,888` (`4K`) | **105.3 tok/s** steady code (Adaptive DSpark) · **53.8 tok/s** prose · **86.4 tok/s** @ `207K` | **~1.0 GB KV @ 1M** (`34.7 MB` @ `32K`) · **`1.17 s` RAM / `1.22 s` SSD TTFT** @ `207K` (`19/19` hits) |
| **Qwen4-35B-A3B** (`JANG_4M`, NAX) | `4K / 8K` | **5,852 pp/s** (`8K`) · `5,701 pp/s` (`4K`) | **200.0 tok/s** code (`+12.5%`) · **146.3 tok/s** prose (Adaptive DFlash2) | K-amortized INT8 NAX + single-pass fused GDN |
| **Gemma 4 26B-A4B-it-qat** (`JANG_4M`) | `1K / 4K` | **7,221 pp/s** (`4K`) · `5,648 pp/s` (`1K`) | **93.6 tok/s** (`270 tok/s eq` @ `S=4` verify) | Fused Metal GeGLU MoE (`3.89×` faster experts) |
| **Nemotron-3.5-Lightning 30B-A3B** (`JANG_6M`) | `4K` | **5,649 pp/s** | **121.8 tok/s** | Hybrid Mamba-2 SSM + NAX SwitchMLP |
| **Qwen3.8-Flash-Next / 27B** (`JANGH4 / H2`) | `1K / 4K` | **2,621 / 1,227 pp/s** (`4K`) | `+43.7%` @ `1K` dense | INT8×INT8 NAX Dual-Z (`cos = 0.999986`) |

### 256 GB Mac Studio (Apple M5 Ultra)

| Model &amp; Quantization | Context | Prefill | Decode / Speculative | Memory &amp; Cache Notes |
|---|---|---|---|---|
| **Qwen4-35B-A3B** (`JANG_4M`, NAX) | `4K → 8K → 110K` | **10,653 pp/s** (`8K`) · **9,959 pp/s** (`4K`, `1.82×` Max) | **276.2 tok/s** code · **219.7 tok/s** prose · **284–404 tok/s** @ `110K` (peak **461.1**) | **`439 ms` RAM / `499 ms` Pure-SSD TTFT** @ `110K` · `9.9K–12.4K new pp/s` |
| **Qwen4-35B-A3B** (`JANG_6M`, NAX) | `4K / 8K` | **10,210 pp/s** (`8K`) · **9,601 pp/s** (`4K`) | **223.3 tok/s** code · **203.8 tok/s** prose (`+16–29%`) | Near-lossless 6-bit + PLE/Engram read-ahead |
| **Qwen4-35B-A3B** (`JANG_4M`, Metal 3 `NO_NAX=1`) | `4K / 8K` | **5,364 pp/s** (`4K`, `+7.2%`) · `5,367 pp/s` (`8K`) | **257.4 tok/s** code · **183.1 tok/s** prose | First-class M1–M4 Metal 3 kernel path (no NAX needed) |
| **Bonsai-2.5-27B** (`Ternary-JANG`, Default Q8 KV) | `4K → 32K → 57K` | **2,537 pp/s** (`4K`, `+30.2%` vs BF16) · **2,175 pp/s** (`32K`) | **58.0 / 48.6 tok/s** (`4K / 32K`, beats BF16) · `70.6 → 49.5` Native MTP | **`2.96×` smaller KV+GDN RAM** (`1,865 vs 5,525 MB`) · **`1.11 s` RAM / `1.22 s` SSD TTFT** @ `57K` (beats BF16 SSD `1.28 s`) |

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
