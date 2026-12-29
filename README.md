# MetaSpool LE (`v1.0.0`)

**Portable Local AI Stock Metadata & Lossless IPTC/XMP Workbench for Windows 10/11**

**English** | [简体中文](README_zh-CN.md)

[![Download Latest](https://img.shields.io/github/v/release/TOMIHARU-MAKOTO/MetaSpool-LE?label=Download%20Latest&color=10b981)](https://github.com/TOMIHARU-MAKOTO/MetaSpool-LE/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-38bdf8)](#download--quick-start)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20%C2%B7%20Zero%20Telemetry-10b981)](#security--verification)

**MetaSpool LE** is a free, 100% local desktop workbench for stock contributors (Adobe Stock, Shutterstock, Getty Images, etc.). Generate buyer-ready commercial titles and **49 prioritized keywords** using either your own cloud AI API keys or **100% offline local GGUF vision models**, then losslessly embed UTF-8 IPTC/XMP metadata into original JPG/PNG headers and export standard stock-agency CSVs.

---

## ✨ Key Features

- **Zero Installation & 100% Portable**: Self-contained Python 3.12 runtime + native `MetaSpool LE.exe` zero-console desktop launcher — no Python or Google Chrome installation required (automatically opens in Chrome, built-in Microsoft Edge, or your default browser). No registry changes, no accounts, and no developer cloud server.
- **Streamlined 4-Step Workflow (+ Drag & Drop & One-Click Mode)**:
  1. **Folders or Instant Drag & Drop**: Point to a Watch Folder (with automatic subfolder location/theme hints) + optional Export Organizer Folder, or simply drag and drop images directly into the workbench.
  2. **Smart Scan & Burst Auto-Grouping**: Supports JPG and PNG (with automatic transparent cutout detection), reads EXIF GPS, and automatically groups visually similar burst shots so you only spend AI calls on the sharpest representative photo.
  3. **Flexible AI Vision Tagging (Cloud BYOK + Offline Local GPU/CPU)**:
     - **Cloud APIs**: Google Gemini Native SDK (adaptive model recommendations + fast `Low` thinking default) and any Custom OpenAI-Compatible endpoint (OpenRouter, Ollama, gateways, etc.).
     - **100% Offline Local Vision Models**: Built-in `llama.cpp` inference runtime with Vulkan GPU acceleration (auto-releases VRAM after 60s idle; automatic CPU fallback).
     - **Any-Language Metadata Output**: Generate titles and 49 keywords in English, Simplified Chinese, Traditional Chinese, Japanese, German, Spanish, French, or any custom language via editable prompt templates.
  4. **Lossless Write & Agency-Ready CSV**: Embeds UTF-8 IPTC/XMP Title & 49 Keywords directly into original JPG/PNG files without re-compressing pixels, and outputs standard CSV (`Filename, Title, Keywords, Category, Releases`).
- **Built-in Incremental Updates & Port Safety**:
  - Automatically checks GitHub Releases and applies lightweight (~2 MB) code patches with SHA-256 verification — keeping your `data/` config/history and imported local models completely untouched.
  - Supports custom local port settings with automatic fallback if a port is occupied.
- **Trilingual UI & Dual Theme**: Instant switching between `English`, `简体中文`, and `正體中文`, plus Darkroom and Light themes.

---

## 🚀 Download & Quick Start

1. Go to [**Releases → Latest**](https://github.com/TOMIHARU-MAKOTO/MetaSpool-LE/releases/latest) and download **`MetaSpool-LE-v1.0.0-win64.zip`** (full portable package).
2. Extract to any folder (e.g., `D:\MetaSpool-LE\`) and double-click **`MetaSpool LE.exe`**.
3. Choose your UI language (`English` / `简体中文` / `正體中文`).
4. Open **Settings → 2. AI Vision Analysis Engines**:
   - **Cloud API**: Add a preset with your Google Gemini API key or any OpenAI-compatible URL/key, **or**
   - **Offline Local Model**: Select `Local Model` and import a GGUF vision model pack (see guide below).
5. Return to **Workspace**, select your folder (or drag images in), scan, tag, and export!

---

## 🧠 Offline Local Vision Models Guide (Hugging Face · GGUF)

MetaSpool LE bundles the `llama.cpp` runtime (`runtime/llama`) and intentionally **does not bundle multi-gigabyte model weights** inside the download archive, keeping downloads fast while letting you choose the best model for your hardware.

### 1. Required Files (One-Click Import Format)
To run offline inside MetaSpool LE, download any **`llama.cpp`-compatible multimodal vision model in GGUF format** from [**Hugging Face**](https://huggingface.co/models?other=gguf&sort=trending). Each vision model requires **2 files from the same model family**:

1. **Main Model Weights (`*.gguf`)**: e.g., `Q4_K_M`, `Q5_K_M`, or `Q8_0` quantization (filename must **not** contain `mmproj`).
2. **Multimodal Vision Projector (`mmproj*.gguf`)**: e.g., `mmproj-BF16.gguf`, `mmproj-F16.gguf`, or `mmproj-Q8_0.gguf` (must match the exact same model family/repo).

### 2. Our Test Benchmark & Choosing for Your PC
- **Tested Benchmark**: We primarily tested MetaSpool LE with **Gemma 4 E4B** (GGUF vision edition, e.g., `Q4_K_M` + its matching `mmproj` file), which offers an excellent balance of tagging quality, speed, and VRAM footprint on mainstream PCs.
- **Scale Up or Down Based on Your Hardware**: You are free to pick smaller or larger open-source GGUF vision models on Hugging Face based on your GPU VRAM and system RAM:
  - **Entry / Thin Laptops (4–6 GB VRAM or CPU-only)**: Lighter 2B–4B `Q4_K_M` GGUF vision models.
  - **Mainstream GPUs (8–12 GB VRAM)**: **Gemma 4 E4B** (`Q4_K_M` / `Q5_K_M` / `Q8_0`) or similar mid-size vision models.
  - **High-End GPUs (16 GB+ VRAM)**: Higher quantizations (`Q8_0`) or larger 8B–12B+ vision models for even richer visual nuance.

### 3. How to Download & Import in 3 Steps
1. Visit [**Hugging Face**](https://huggingface.co/models?other=gguf&sort=trending) and search for a GGUF vision model (for example, search `Gemma 4 E4B GGUF`, or browse trusted GGUF providers such as `unsloth`, `bartowski`, and `ggml-org`).
2. Download both the main `*.gguf` file and its matching `mmproj*.gguf` file and place them inside the **same folder** (or zip both files together).
3. In MetaSpool LE, open **Settings → 2. AI Vision Analysis Engines → Local Model**, then click **`Import Model Folder`** (or **`Import .zip`**). Once copied, offline vision tagging works immediately with zero command-line setup.

---

## 🛡️ Security & Verification

Because **MetaSpool LE** is a free indie tool without a commercial EV Code Signing certificate, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Click **`More info`** → **`Run anyway`** to proceed.

- **100% Local & Private**: No installer, no telemetry, no remote backend.
- **VirusTotal Reports (`v1.0.0`)**:
  - [`MetaSpool LE.exe` (53.5 KB)](https://www.virustotal.com/gui/file/239e53e7642327c14388f76658e7c3abeb9527bfc306788b2d90d932e50ad7ea) — 0 detections from Microsoft Defender, Malwarebytes, Kaspersky, Bitdefender, ESET, Avast, CrowdStrike & Google.
  - [`MetaSpool-LE-v1.0.0-patch.zip` (1.83 MB — all app code & launcher)](https://www.virustotal.com/gui/file/fbe7482c6954d186506582eb0df9125aabdf6c2ada93a432b9121f8a0816f738)
- Full SHA-256 checksums are published with every release in [**GitHub Releases**](https://github.com/TOMIHARU-MAKOTO/MetaSpool-LE/releases/latest).

---

## 📖 Documentation

Complete manuals are bundled inside the portable archive (and accessible inside the app via **Quick Guide → Full Manual**):

- English: `USER_MANUAL_EN.md`
- 简体中文: `使用手册.md`
- 正體中文: `使用手冊_繁體.md`
- Open-Source Licenses & Notices: `THIRD_PARTY_LICENSES.txt`
