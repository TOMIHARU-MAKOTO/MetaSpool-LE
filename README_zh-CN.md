# MetaSpool LE · 图库工坊 LE (`v1.0.0`)

**面向图库供稿人的绿色本地 AI 视觉打标与无损 IPTC/XMP 桌面工作台（Windows 10/11）**

[English](README.md) | **简体中文**

[![下载最新版](https://img.shields.io/github/v/release/TOMIHARU-MAKOTO/MetaSpool-LE?label=%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88&color=10b981)](https://github.com/TOMIHARU-MAKOTO/MetaSpool-LE/releases/latest)
[![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%2010%2F11%20x64-38bdf8)](#下载与快速上手)
[![隐私](https://img.shields.io/badge/%E9%9A%90%E7%A7%81-100%25%20%E6%9C%AC%E5%9C%B0%E8%BF%90%E8%A1%8C%20%C2%B7%20%E9%9B%B6%E9%81%A5%E6%B5%8B-10b981)](#安全与校验说明)

**MetaSpool LE** 是一款免费、100% 本地运行、无账号、无遥测的图库素材元数据工作台（适用于 Adobe Stock、Shutterstock、Getty、视觉中国、图虫等全平台）。支持直连个人云端 AI API 或 **100% 离线本地 GGUF 视觉模型**，一键生成商业标题与精准 **49 个高权重关键词**，无损写入原图 IPTC/XMP 并导出标准 CSV。

---

## ✨ 核心特性

- **零安装绿色便携**：内置独立 Python 3.12 运行时与原生无黑框桌面启动器 `MetaSpool LE.exe`——无需安装 Python，也不强制要求安装 Chrome（自动匹配 Chrome → Windows 自带 Microsoft Edge → 默认浏览器）。不写注册表、无开发者云端服务器。
- **高效 4 步工作流（支持直接拖放图片 & 一键托管）**：
  1. **目录选择或随时拖入**：支持指定待处理目录（自动识别子文件夹地点/主题提示）+ 可选导出整理目录，也可直接把图片拖进工作台临时处理。
  2. **智能扫描与相似连拍归组**：支持 JPG 与透明底 PNG（自动识别抠图透明通道）、读取 EXIF GPS，并可按画面相似度自动归组，仅分析最清晰代表图以大幅节省 AI 费用。
  3. **灵活 AI 视觉引擎（云端自带 Key + 离线本地显卡/CPU）**：
     - **云端 API**：支持 Google Gemini 原生 SDK（自适应模型推荐 + 低思考深度省费模式）及任意自定义 OpenAI 兼容接口（OpenRouter、Ollama、中转站等）。
     - **100% 离线本地视觉模型**：内置 `llama.cpp` 引擎，支持 Vulkan 显卡加速（空闲 60 秒自动释放显存；无独显自动回退 CPU）。
     - **多语言元数据输出**：通过可自由编辑的提示词模板，可输出英文、简体中文、正體中文、日语、德语、西语、法语等任意语言标题与 49 个关键词。
  4. **原图无损写入 + 标准 CSV 导出**：不重压缩像素，将 UTF-8 标题与 49 个关键词直接无损写入 JPG/PNG 原图元数据，并生成标准图库 CSV（`Filename, Title, Keywords, Category, Releases`）。
- **内置轻量增量更新 & 端口防冲突**：
  - 自动检测 GitHub Releases 新版本，增量更新仅下载约 2 MB 补丁并校验 SHA-256，完整保留你的 `data/` 配置、历史台账与已导入的本地模型。
  - 支持自定义本地服务端口，遇端口占用时自动避让。
- **三语界面 & 双主题**：一键切换 `English` / `简体中文` / `正體中文` 以及暗房深色 / 日间亮光主题。

---

## 🚀 下载与快速上手

1. 前往 [**Releases → Latest**](https://github.com/TOMIHARU-MAKOTO/MetaSpool-LE/releases/latest) 下载完整便携包 **`MetaSpool-LE-v1.0.0-win64.zip`**。
2. 解压到任意文件夹（例如 `D:\MetaSpool-LE\`），双击 **`MetaSpool LE.exe`** 即可运行。
3. 首次启动选择界面语言（`简体中文` / `正體中文` / `English`）。
4. 打开 **系统设置 → 二、AI 视觉分析引擎**：
   - **云端 API**：新建预设并填入 Google Gemini API Key 或任意 OpenAI 兼容端点与 Key；**或**
   - **本地离线模型**：选择 `本地模型` 并一键导入 GGUF 视觉模型包（见下方指南）。
5. 回到 **任务工作台**，选择目录（或直接拖入图片），扫描、打标、一键导出！

---

## 🧠 离线视觉模型获取与一键导入指南（Hugging Face · GGUF）

MetaSpool LE 已内置 `llama.cpp` 推理引擎（`runtime/llama`），安装包**默认不捆绑数 GB 的模型权重**，让你可以按需下载、自由替换模型。

### 1. 支持的模型格式（一键导入必备 2 个文件）
只需获取任意兼容 `llama.cpp` 的 **GGUF 多模态视觉语言模型**，同系列必须包含以下 **2 个文件**（缺一不可）：

1. **主模型权重文件（`*.gguf`）**：例如 `Q4_K_M`、`Q5_K_M` 或 `Q8_0` 量化版本（文件名**不含** `mmproj`）。
2. **多模态视觉投影文件（`mmproj*.gguf`）**：例如 `mmproj-BF16.gguf`、`mmproj-F16.gguf` 或 `mmproj-Q8_0.gguf`（必须与主模型来自同一模型系列/仓库）。

### 2. 测试基准与硬件选型建议
- **官方测试基准**：开发与测试阶段我们主要采用 **Gemma 4 E4B**（GGUF 视觉版，如 `Q4_K_M` + 对应 `mmproj` 文件）作为基准模型，在主流电脑上兼顾了出词准确度、速度与显存占用。
- **按自身电脑性能自由选择**：你不必局限于单一模型，可根据本机显存与内存容量，在 Hugging Face 自由挑选更轻量或更大参数的开源 GGUF 视觉模型：
  - **轻薄本 / 入门显卡（4～6 GB 显存或纯 CPU）**：选择更轻量的 2B～4B `Q4_K_M` GGUF 视觉模型。
  - **主流独显（8～12 GB 显存）**：推荐使用 **Gemma 4 E4B**（`Q4_K_M` / `Q5_K_M` / `Q8_0`）或同级别中等尺寸视觉模型。
  - **高配显卡（16 GB+ 显存）**：可选更高精度量化（`Q8_0`）或 8B～12B+ 更大参数视觉模型以获得更细腻的画面理解。

### 3. 三步获取并一键导入
1. 前往 [**Hugging Face**](https://huggingface.co/models?other=gguf&sort=trending) 搜索开源 GGUF 视觉模型（例如搜索 `Gemma 4 E4B GGUF`，或关注 `unsloth`、`bartowski`、`ggml-org` 等主流 GGUF 量化发布者）。
2. 将下载好的 **主模型 `*.gguf`** 与对应的 **`mmproj*.gguf`** 放在**同一个文件夹**中（或打包为同一个 `.zip`）。
3. 在 MetaSpool LE 中进入 **系统设置 → 二、AI 视觉分析引擎 → 本地模型**，点击 **「导入模型文件夹」**（或 **「导入压缩包 (.zip)」**）选中即可完成一键导入，全程免命令行，直接离线使用。

---

## 🛡️ 安全与校验说明

由于 **MetaSpool LE** 是免费独立开发者软件，未购买昂贵的商业 EV 代码签名证书，首次运行 `MetaSpool LE.exe` 时 Windows SmartScreen 可能会弹出“Windows 已保护你的电脑”提示。点击 **「更多信息 (More info)」 → 「仍要运行 (Run anyway)」** 即可正常运行。

- **100% 本地闭环**：无安装程序、无遥测上报、无云端中转服务器。
- **VirusTotal 公开扫描报告（`v1.0.0`）**：
  - [`MetaSpool LE.exe` (53.5 KB)](https://www.virustotal.com/gui/file/239e53e7642327c14388f76658e7c3abeb9527bfc306788b2d90d932e50ad7ea) — Microsoft Defender、Malwarebytes、Kaspersky、Bitdefender、ESET、Avast、CrowdStrike、Google 均 0 检出。
  - [`MetaSpool-LE-v1.0.0-patch.zip` (1.83 MB — 全部应用源码与启动器)](https://www.virustotal.com/gui/file/fbe7482c6954d186506582eb0df9125aabdf6c2ada93a432b9121f8a0816f738)
- 完整 SHA-256 校验值均随每个版本发布在 [**GitHub Releases**](https://github.com/TOMIHARU-MAKOTO/MetaSpool-LE/releases/latest) 页面。

---

## 📖 完整使用手册

压缩包内已附带三语完整手册（软件内点右上角 **「快速使用 → 打开完整使用手册」** 也可直接查阅）：

- English: `USER_MANUAL_EN.md`
- 简体中文: `使用手册.md`
- 正體中文: `使用手冊_繁體.md`
- 开源组件许可声明: [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt)
