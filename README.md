<div align="center">

# ✨ Awesome Gemini & Google AI 中文全指南

**从 Gemini App、AI Studio 免费额度、NotebookLM 到 Gemini CLI、Antigravity、Veo / Genie 与 Gemma 开源——收藏这一份就够了。**

新手 30 分钟上手 · 订阅与免费档避坑 · 全栈编程与 Agent 工具链 · 多模态创作 · Gemma 本地部署 · 每日雷达自动更新

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/ai919/Awesome-Gemini?style=flat-square)](https://github.com/ai919/Awesome-Gemini)
[![GitHub last commit](https://img.shields.io/github/last-commit/ai919/Awesome-Gemini?style=flat-square)](https://github.com/ai919/Awesome-Gemini/commits/main)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)

[🌐 AI 导航站 itis.chat](https://itis.chat) · [🗞️ 新闻动态](#️-google-ai--gemini-新闻动态) · [🧪 模型实战](#-最新模型与生态实战) · [📚 NotebookLM](docs/notebooklm-workspace.md) · [🔥 每日雷达](docs/radar.md) · [🇬🇧 English](README.en.md)

</div>

> **这份指南解决三个问题**：① 新手分不清 Gemini 网页版、AI Studio、NotebookLM、Workspace 与各种新模型命名，怕买贵或踩假站代充坑；② 创作者想一站式玩转 Nano Banana / Imagen 生图、Veo 3.1 视频、Lyria 4 音乐与 Genie 4 世界模型；③ 开发者要在 Gemini API 新 SDK、Gemini CLI、Antigravity、ADK、A2A 与 Gemma 4 本地部署里选对不返工的路线。每条关键信息标注核验日期，实测与未实测分开写。
>
> 🆕 **最近更新（2027-01-01 首班事实审计）**：对 Gemini 4 家族命名、Genie 4、Gemini Notebook 更名、订阅价格与免费额度逐条对 Google 官方核验——补入漏收的 **Gemini 4 Argon**、Nano Banana 3（12-08）/ Lyria 4（12-15）新闻，Carbon 区分 10-28 公布与 11-10 全面可用，订阅修正为 Plus $4.99 / Pro $19.99（5 TB）/ Ultra 5x $99.99·20x $199.99（美区，2027-01-01 核验，以官网为准）。
>
> ⭐ 如果这份指南帮你省了时间，点一颗 Star 就是最好的支持，也能让你在 GitHub 收藏里随时找回它。

## 📑 目录

**先用起来**
- [🧭 按你的问题找](#-按你的问题找30-秒定位) · [⭐ 先看这 10 条](#-先看这-10-条编辑精选) · [🌐 官方入口与产品矩阵](#-google-ai-官方入口与产品矩阵) · [🚀 新手上手与订阅/免费额度](#-新手上手与订阅免费额度) · [📚 NotebookLM 与 Workspace AI](#-notebooklm-与-workspace-ai) · [📖 Prompt 与 Gems 精选](#-prompt-与-gems-精选)

**跟上最新**
- [🔥 本周精选](#-本周精选2026-12-31-创刊期) · [🗞️ 新闻动态](#️-google-ai--gemini-新闻动态) · [🧪 最新模型与生态实战](#-最新模型与生态实战) · [🔥 每日雷达与同类宝库](#-每日雷达与同类宝库)

**进阶与开发**
- [💻 AI 编程与 Agent 工具链](#-ai-编程与-agent-工具链) · [🎨 多模态创作](#-多模态创作图--视频--音乐--世界模型) · [🔓 Gemma 开源与本地部署](#-gemma-开源与本地部署) · [🛠️ 开发者 SDK、客户端与网关](#️-开发者-sdk客户端与网关)

**其他**
- [💰 AI 搞钱与免费羊毛](#-ai-搞钱与免费羊毛) · [🤔 常见问题](#-常见问题faq) · [🤝 参与贡献](#-参与贡献)

---

## 🧭 按你的问题找（30 秒定位）

| 你现在的问题 | 直接看 |
| :--- | :--- |
| 🌱 刚入门，不知道选免费档还是 Pro / Ultra、怕假站 | [新手上手与订阅/免费额度](#-新手上手与订阅免费额度)（详版：[docs/getting-started.md](docs/getting-started.md)） |
| 📚 想把 PDF、论文、网页变成可溯源知识库与播客 | [NotebookLM 与 Workspace AI](#-notebooklm-与-workspace-ai) |
| 🔭 搞不清 Gemini 4 各代号怎么分工、有哪些官方案例 | [新闻动态](#️-google-ai--gemini-新闻动态) + [最新模型与生态实战](#-最新模型与生态实战) |
| 💻 写代码、搭多智能体、用 Gemini CLI / Antigravity / ADK | [AI 编程与 Agent 工具链](#-ai-编程与-agent-工具链) |
| 🎨 做 AI 生图、带原生音效视频、音乐与交互世界 | [多模态创作](#-多模态创作图--视频--音乐--世界模型) |
| 🔓 想完全离线、零 API 账单在本地或端侧跑模型 | [Gemma 开源与本地部署](#-gemma-开源与本地部署) |
| 🛠️ 要接 Gemini API、开缓存/批处理降本、搭自托管客户端 | [开发者 SDK、客户端与网关](#️-开发者-sdk客户端与网关) |
| 📖 想直接复制好用的提示词和自定义 Gem 骨架 | [Prompt 与 Gems 精选](#-prompt-与-gems-精选) |

---

## ⭐ 先看这 10 条（编辑精选）

1. **只认官方域名**（`gemini.google.com` / `aistudio.google.com` / `notebook.google.com` / `ai.google.dev`），远离镜像站、共享号池与低价黑卡代充——[避坑清单](docs/getting-started.md)
2. **Gemini 4 家族别混用**：日常高速选 **Helium**（2026-12-18 发布，官方名不带「4」），复杂编程/深度分析主力选 **Neon**（AI Pro），最高难推理攻坚才上 **Carbon**（AI Ultra），高频 Agent 子任务用 **Hydrogen**；更早的 **Argon**（2026-10-13 全球可用）仍在 API/订阅中——[选型表](docs/model-cases.md)
3. **AI Studio 免费档与网页订阅是两套账本**：免费档 API $0 起步但限 RPM，且**输入可能用于改进产品**；涉密数据务必切付费 API 或 Vertex AI——[隐私与计费](docs/getting-started.md)
4. **NotebookLM 已演进为 Gemini Notebook**（新入口 `notebook.google.com`），配合官方引用角标是普通人最稳的防幻觉知识库——[高效工作流](docs/notebooklm-workspace.md)
5. **⚠️ 写代码别再装旧版 `google-generativeai`**：已全面转向新一代统一 SDK **`google-genai`**（Python / JS 双端）——[开发部署指南](docs/dev-and-deploy.md)
6. **生产环境降本三板斧**：三档模型路由 + **Context Caching** 上下文缓存 + **Batch API** 非实时 5 折——[省钱策略](docs/dev-and-deploy.md)
7. **编程 Agent 先看官方开源 Gemini CLI**（11 万+ 星），搭配 **ADK** 与 **A2A** 协议构建多智能体；高权限工具务必在隔离分支下运行——[安全边界](docs/coding-and-agents.md)
8. **Veo 3.1 视频生成别盲目抽卡**：先用 Nano Banana 3 / Imagen 4 锁死首尾帧，再转视频大幅省钱；注意生成内容带 SynthID / C2PA 水印——[多模态指南](docs/multimodal.md)
9. **想完全本地离线跑**，优先 **Gemma 4 + Ollama**；早期 `google/gemma_pytorch` 仓库已归档，别照旧教程踩坑——[本地部署](docs/gemma-and-local.md)
10. **实证免费额度与搞钱项目**每日滚动核验，拒绝空谈暴富——见文末 [AI 搞钱与免费羊毛](#-ai-搞钱与免费羊毛)

---

## 🔥 本周精选（2026-12-31 创刊期）

> 每周人工精选一期，旧期归档与自动榜单见 [docs/radar.md](docs/radar.md)。

本期主题：**Google AI 全生态必藏底座一次收齐**（星数与许可证均为 `2026-12-31` 实时核验，未逐项实测）：

- ⭐️⭐️⭐️ **[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)** `☁️ 官方` `🔓 开源` `💻 编程/Agent` `🔐 需写权限` — 110,474 星，Apache-2.0。Google 官方开源终端 AI Agent，直接在命令行读仓、改码、跑 CI 与接扩展。
- ⭐️⭐️⭐️ **[google/langextract](https://github.com/google/langextract)** `☁️ 官方` `🔓 开源` — 40,159 星，Apache-2.0。非结构化文本高精度结构化抽取 Python 库，支持逐字溯源定位。
- ⭐️⭐️⭐️ **[a2aproject/A2A](https://github.com/a2aproject/A2A)** `🔓 开源` `💻 编程/Agent` — 27,143 星，Apache-2.0。Agent2Agent 开放互通协议，与 MCP 互补打通跨框架多智能体协作。
- ⭐️⭐️⭐️ **[google/adk-python](https://github.com/google/adk-python)** `☁️ 官方` `🔓 开源` `💻 编程/Agent` — 22,904 星，Apache-2.0。Google 官方代码优先 Agent 开发、评估与部署工具包。
- ⭐️⭐️ **[teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py)** `🔓 开源` `🔐 需写权限` — 20,698 星，MIT。Gemini Notebook 非官方 Python API 与 Agent Skill（非官方接口，使用前留意账号与合规边界）。
- ⭐️⭐️ **[MODSetter/SurfSense](https://github.com/MODSetter/SurfSense)** `🔓 开源` `📱 端侧/本地` — 17,717 星，Apache-2.0。面向机密与私密文档的开源 NotebookLM 平替，适合本地/私有化知识库。

---

## 🗞️ Google AI / Gemini 新闻动态

> 只收官方发布与重要政策变化，链官方出处、标注日期（完整归档：[docs/news.md](docs/news.md)）。

| 日期 | 动态 | 一句话 | 出处 |
| :--- | :--- | :--- | :--- |
| 2026-12-18 | **Gemini Helium 发布** | 高速高量工作负载模型，API $1.50/$7.50 每百万 token，上线 Gemini App/API/Antigravity | [Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/?utm_source=deepmind.google&utm_medium=referral&utm_campaign=gdm&utm_content=) |
| 2026-12-15 | **Lyria 4 发布** | 时间戳分段、多轨 stem 编辑的音乐协同创作模型，上线 Flow Music/API/AI Studio | [Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/) |
| 2026-12-09 | **AI Ultra 第三方编程 Agent 试点** | Ultra 订阅可在 Amp/OpenCode/Pi 等合格工具中用 Gemini 4，试点至 2027-01-09 | [Google 官方博客](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/) |
| 2026-12-08 | **Nano Banana 3 发布** | 对象级精准编辑、透明背景、最高 8K 放大，上线 Gemini 生图 | [Google 官方博客](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) |
| 2026-11-19 | **Genie 4 开放 API 与 AI Studio** | 实时交互世界模型面向开发者开放（API / Google AI Studio） | [ai.google.dev](https://ai.google.dev/) |
| 2026-11-18 | **Gemini 4 Neon 发布** | 面向复杂编程与深度分析的高性价比主力模型（Google AI Pro 可用） | [Google DeepMind](https://deepmind.google/) |
| 2026-11-18 | **Genie 4 扩展至 Project Genie** | Google AI Ultra 订阅用户可体验实时交互世界生成 | Google 官方博客 |
| 2026-11-12 | **Gemini 4 Hydrogen 发布** | 高速 Agentic 执行模型上线，适合高频工具调用与工作流 | Google 官方博客 |
| 2026-11-10 | **Gemini 4 Carbon 全面可用** | 2026-10-28 公布（先供网络防御伙伴），11-10 起 API/Ultra 可用，家族最高档推理旗舰 | Google DeepMind |
| 2026-10-13 | **Gemini 4 Argon 全球可用** | 2026-10-01 公布，Gemini 4 家族首个前沿模型，API 与 Pro/Ultra 订阅可用 | [Google 官方博客](https://blog.google/intl/en-mena/product-updates/explore-get-answers/gemini-4-argon-built-to-solve-your-hardest-problems/) |
| 2026-10-27 | **Genie 4 正式公布** | DeepMind 发布下一代实时交互世界基础模型 | Google DeepMind |

其他官方动态源：[Google Cloud 博客](https://cloud.google.com/blog)

---

## 🧪 最新模型与生态实战

> 精选当前主力模型分工策略、官方案例与可核验开源项目（完整版：[docs/model-cases.md](docs/model-cases.md)）。

- **[google-gemini/cookbook](https://github.com/google-gemini/cookbook)** `☁️ 官方` `🔓 开源` — 18,355 星，Apache-2.0（2026-12-31 核验，未逐篇实测）。官方最全 Gemini API 实战示例库。
- **[google-gemini/gemini-fullstack-langgraph-quickstart](https://github.com/google-gemini/gemini-fullstack-langgraph-quickstart)** `☁️ 官方` `🔓 开源` `💻 编程/Agent` — 18,453 星，Apache-2.0（2026-12-31 核验，未实测）。全栈研究型 Agent 脚手架（前端 + LangGraph + Gemini）。
- **[GoogleCloudPlatform/generative-ai](https://github.com/GoogleCloudPlatform/generative-ai)** `☁️ 官方` `🔓 开源` — 18,193 星，Apache-2.0（2026-12-31 核验，未实测）。Vertex AI / Google Cloud 官方示例与企业级 Notebook 合集。
- **[Project-N-E-K-O/N.E.K.O](https://github.com/Project-N-E-K-O/N.E.K.O)** `🔓 开源` `🎨 多模态` — 3,440 星，Apache-2.0（2026-12-31 核验，未实测）。支持 Gemini Live / GPT-Live 全双工实时模型的开源数字生命框架。

---

## 🌐 Google AI 官方入口与产品矩阵

微标签图例：`☁️ 官方` · `🔓 开源` · `🆓 有免费档` · `💻 编程/Agent` · `🎨 多模态` · `📱 端侧/本地` · `🔐 需写权限`

| 产品 / 平台 | 官方入口 | 标签 | 核心定位 |
| :--- | :--- | :--- | :--- |
| **Gemini 主入口** | [gemini.google.com](https://gemini.google.com/) | `☁️ 官方` `🆓 有免费档` | 对话、多模态、Deep Research、Gems 与 Workspace 联动 |
| **Google AI Studio** | [aistudio.google.com](https://aistudio.google.com/) | `☁️ 官方` `🆓 有免费档` | 浏览器端原型实验、System Instructions 与 API Key 获取 |
| **Gemini Notebook** | [notebook.google.com](https://notebook.google.com/) | `☁️ 官方` `🆓 有免费档` | 原 NotebookLM；有引用的私有资料库与播客总结（旧域名过渡中） |
| **Google Antigravity** | [antigravity.google](https://antigravity.google/) | `☁️ 官方` `💻 编程/Agent` | Google 新一代 AI Agent 编程与协同平台（AI Ultra 享优先权益） |
| **Google Jules** | [jules.google](https://jules.google/) | `☁️ 官方` `💻 编程/Agent` | 面向 GitHub 的异步编程 Agent（能力融入 Antigravity 远程 Agent） |
| **Vertex AI** | [cloud.google.com/vertex-ai](https://cloud.google.com/vertex-ai) | `☁️ 官方` | Google Cloud 企业级 AI 托管、IAM 合规与生产部署平台 |
| **Gemma 官网** | [ai.google.dev/gemma](https://ai.google.dev/gemma) | `☁️ 官方` `🔓 开源` `📱 端侧/本地` | 开源多模态模型家族（Gemma 4 / MedGemma 2 / EmbeddingGemma 2） |
| **Google ADK 文档** | [google.github.io/adk-docs](https://google.github.io/adk-docs/) | `☁️ 官方` `💻 编程/Agent` | Agent Development Kit 官方文档与多 Agent 架构指南 |

---

## 🚀 新手上手与订阅/免费额度

完整选档解析、AI Studio 免费档与隐私边界、防假站避坑清单见 👉 **[docs/getting-started.md](docs/getting-started.md)**。

| 档位 | 参考价（美区，2027-01-01 核验，以官网为准） | 核心亮点 |
| :--- | :--- | :--- |
| **Free** | `$0 / 月` | 基础模型额度（Hydrogen/Helium 免费 API 档约 20 次/日·项目，以 AI Studio 限额页为准）、15 GB 存储（输入可能用于改进产品） |
| **Google AI Plus** | `$4.99 / 月` | 更高用量与生图额度、400 GB 存储（地区价格不同） |
| **Google AI Pro** | `$19.99 / 月` | 高额度前沿模型（含 Neon）、Deep Research、增强 Gemini Notebook、Workspace 集成、5 TB 存储 |
| **Google AI Ultra** | `5x $99.99 / 月` · `20x $199.99 / 月` | 5x/20x 用量（相对 Pro）、Carbon/Neon 前沿权限、Antigravity 优先权、Project Genie、20 TB / 30 TB 存储与 YouTube Premium 权益 |
| **AI Studio API Free Tier** | `$0` | 低 RPM 免费原型开发（数据可能用于改进产品）；付费按量解锁缓存、Batch 5 折与隐私保护 |

---

## 📚 NotebookLM 与 Workspace AI

完整工作流 SOP 与 Workspace 提效技巧见 👉 **[docs/notebooklm-workspace.md](docs/notebooklm-workspace.md)**。

- **[souzatharsis/podcastfy](https://github.com/souzatharsis/podcastfy)** `🔓 开源` `🎨 多模态` — 6,914 星，Apache-2.0（2026-12-31 核验，未实测）。开源版“播客音频概览”生成工具。
- **[joeseesun/qiaomu-anything-to-notebooklm](https://github.com/joeseesun/qiaomu-anything-to-notebooklm)** `🔓 开源` — 6,744 星，MIT（2026-12-31 核验，未实测）。多源内容转 NotebookLM 处理器 Skill（支持微信/公众号等）。
- **[serenakeyitan/awesome-notebookLM-prompts](https://github.com/serenakeyitan/awesome-notebookLM-prompts)** `🔓 开源` — 4,882 星，MIT（2026-12-31 核验，未实测）。NotebookLM 幻灯片与提示词精选库。

（`notebooklm-py` 与 `SurfSense` 见上方本周精选。）

---

## 💻 AI 编程与 Agent 工具链

完整工具链对比、A2A vs MCP 区分与高权限安全底线见 👉 **[docs/coding-and-agents.md](docs/coding-and-agents.md)**。

- **[google-antigravity/antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python)** `☁️ 官方` `🔓 开源` `💻 编程/Agent` — 4,877 星，Apache-2.0（2026-12-31 核验，未实测）。Google Antigravity 官方 Python SDK。
- **[firebase/genkit](https://github.com/firebase/genkit)** `☁️ 官方` `🔓 开源` `💻 编程/Agent` — 6,766 星，Apache-2.0（2026-12-31 核验，未实测）。支持 JS / Go / Dart / Python 的 Agentic 应用框架。
- **[google/adk-docs](https://github.com/google/adk-docs)** `☁️ 官方` `🔓 开源` — 1,577 星，Apache-2.0（2026-12-31 核验）。ADK 官方文档源码仓库。
- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)** `🔓 开源` `💻 编程/Agent` — 连接外部工具与数据源的通用开放协议标准。
- **[Piebald-AI/awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli)** `🔓 开源` — 867 星，CC0-1.0（2026-12-31 核验）。Gemini CLI 精选工具与资源清单。
- **[Piebald-AI/awesome-gemini-cli-extensions](https://github.com/Piebald-AI/awesome-gemini-cli-extensions)** `🔓 开源` — 237 星，CC0-1.0（2026-12-31 核验）。Gemini CLI 扩展插件目录。

---

## 🎨 多模态创作（图 / 视频 / 音乐 / 世界模型）

完整提示词公式、水印与版权避坑提醒见 👉 **[docs/multimodal.md](docs/multimodal.md)**。

- **Imagen 4 / Nano Banana 3** `☁️ 官方` `🎨 多模态` — 分别覆盖企业/API 与消费级生态的高质感生图、排版与精准对象级编辑。
- **Veo 3 / 3.1** `☁️ 官方` `🎨 多模态` — 电影级高清/4K 视频生成，支持原生音频/语音、首尾帧过渡与续写（带 SynthID / C2PA 凭证）。
- **Lyria 4** `☁️ 官方` `🎨 多模态` — 支持时间戳控制的多轨 AI 音乐协同创作。
- **Genie 4** `☁️ 官方` `🎨 多模态` — 实时交互世界基础模型（已扩展至 Project Genie / AI Studio / Gemini API）。

---

## 🔓 Gemma 开源与本地部署

完整部署路线与许可证避坑见 👉 **[docs/gemma-and-local.md](docs/gemma-and-local.md)**。

- **[ollama/ollama](https://github.com/ollama/ollama)** `🔓 开源` `📱 端侧/本地` — 192,019 星，MIT（2026-12-31 核验）。本地一键拉取与运行 Gemma 4 最省心入口。
- **[google/gemma.cpp](https://github.com/google/gemma.cpp)** `☁️ 官方` `🔓 开源` `📱 端侧/本地` — 7,126 星，Apache-2.0（2026-12-31 核验）。官方轻量独立 C++ 推理引擎。
- **[google-deepmind/gemma](https://github.com/google-deepmind/gemma)** `☁️ 官方` `🔓 开源` — 5,988 星，Apache-2.0（2026-12-31 核验）。Google DeepMind 官方 Gemma 代码库。
- **[google-gemma/cookbook](https://github.com/google-gemma/cookbook)** `☁️ 官方` `🔓 开源` — 4,222 星，Apache-2.0（2026-12-31 核验）。Gemma 官方实战指南与示例。
- **[google-ai-edge/LiteRT](https://github.com/google-ai-edge/LiteRT)** `☁️ 官方` `🔓 开源` `📱 端侧/本地` — 3,802 星，Apache-2.0（2026-12-31 核验）。TensorFlow Lite 继任者，官方端侧高性能推理框架。
- **[google-gemma/gemma-translator](https://github.com/google-gemma/gemma-translator)** `☁️ 官方` `🔓 开源` — 1,705 星，Apache-2.0（2026-12-31 核验）。基于 Gemma 的轻量翻译示例。
- **[mattmireles/gemma-tuner-multimodal](https://github.com/mattmireles/gemma-tuner-multimodal)** `🔓 开源` `📱 端侧/本地` — 1,519 星，MIT（2026-12-31 核验）。Apple Silicon 上微调 Gemma 4 / 3n 音视频文本多模态。

---

## 🛠️ 开发者 SDK、客户端与网关

完整降本策略（模型路由 / Context Caching / Batch API 5 折）见 👉 **[docs/dev-and-deploy.md](docs/dev-and-deploy.md)**。

### 官方统一 SDK（新项目务必用它）
- **[googleapis/python-genai](https://github.com/googleapis/python-genai)** `☁️ 官方` `🔓 开源` — 4,176 星，Apache-2.0（2026-12-31 核验）。新一代官方 Python SDK（`pip install google-genai`），取代旧版 `google-generativeai`。
- **[googleapis/js-genai](https://github.com/googleapis/js-genai)** `☁️ 官方` `🔓 开源` — 1,746 星，Apache-2.0（2026-12-31 核验）。新一代官方 TypeScript / JavaScript SDK（`npm install @google/genai`）。

### 自托管客户端与统一网关
- **[open-webui/open-webui](https://github.com/open-webui/open-webui)** `🔓 开源` — 162,581 星，自定义许可（2026-12-31 核验）。功能最全的自托管多模型 Web 界面，兼容 Ollama（Gemma）与 API。
- **[lobehub/lobe-chat](https://github.com/lobehub/lobe-chat)** `🔓 开源` — 87,029 星，自定义许可（2026-12-31 核验）。现代多模型与 Agent 协作平台，原生支持 Gemini API。
- **[BerriAI/litellm](https://github.com/BerriAI/litellm)** `🔓 开源` — 66,461 星，自定义许可（2026-12-31 核验）。统一 AI 网关（Rust 核心 + Python SDK），路由 Gemini / Vertex AI 与百余模型。
- **[CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio)** `🔓 开源` — 55,001 星，AGPL-3.0（2026-12-31 核验）。开源桌面工作台，原生支持 Gemini 多模态与工作流。

---

## 📖 Prompt 与 Gems 精选

完整 6 套即用模板（含长文档溯源、录屏排障、JSON 抽取、调研报告、双语精翻、Gem 骨架）见 👉 **[docs/prompts.md](docs/prompts.md)**。

<details>
<summary>📋 点击展开 2 套高频中文即用模板</summary>

**1. 长文档精准溯源助手（适配 Gemini / Gemini Notebook）**
```markdown
你是一位严谨的资料核查编辑。请**仅依据**我提供的文档/来源回答问题：
1. 每条核心结论后用 `[来源名称/页码或段落]` 标注出处。
2. 如果资料里没有明确证据，直接回答“现有资料未提及，无法确认”，禁止猜测。
3. 若不同来源存在冲突，单独列出“冲突点对照表”。
4. 先用 3 句话给总结论，再展开细节清单。
```

**2. 自定义 Gem 标准骨架**
```markdown
# 角色与目标
你是【岗位/专家】，专门帮我解决【具体场景问题】。
# 固定工作流
1. 先用 1 句话复述核心目标；2. 缺关键前提时最多追问 3 个选择题；3. 信息足够直接交终稿。
# 红线
严禁编造链接、价格与数字；不确定标“待核实”。避免“综上所述/赋能/闭环”等套话。
```

</details>

- **[ZeroLu/awesome-gemini-ai](https://github.com/ZeroLu/awesome-gemini-ai)** `🔓 开源` — 812 星（未声明许可证，2026-12-31 核验）。Gemini 提示词与实用场景合集。
- **[YouMind-OpenLab/awesome-gemini-3-prompts](https://github.com/YouMind-OpenLab/awesome-gemini-3-prompts)** `🔓 开源` — 530 星（NOASSERTION，2026-12-31 核验）。50+ 带图多语言 Gemini 提示词合集。
- **[langgptai/awesome-gemini-prompts](https://github.com/langgptai/awesome-gemini-prompts)** `🔓 开源` — 516 星，CC0-1.0（2026-12-31 核验）。LangGPT 社区 Gemini 中文提示词库。

---

## 🔥 每日雷达与同类宝库

- **[docs/radar.md](docs/radar.md)** — 每日由 GitHub Actions 自动抓取近 30 天新晋高星 Google AI / Gemini 生态仓库（自动区与人工精选区物理隔离），并收录完整同类宝库对照表。

---

## 💰 AI 搞钱与免费羊毛

- **[AI 薅羊毛日报](https://hao.itis.chat)** — 追踪全球大厂免费额度、学生权益、云试用金与避坑提醒（以官网最新规则为准）。
- **[搞钱项目实证库](https://money.itis.chat)** — 按赚钱逻辑、启动成本、收入证据与风险等级拆解的独立开发与副业参考库，拒绝无实证宣传。

---

## 🤔 常见问题（FAQ）

**Q1：Gemini App、AI Studio、Vertex AI 到底有啥区别？**
简单记：**Gemini App** 给普通人日常聊天与用 Workspace；**AI Studio** 给开发者/重度玩家免费试模型、调指令与拿 API Key；**Vertex AI** 给企业上生产（IAM、VPC、合规 SLA）。

**Q2：NotebookLM 是改名还是关停了？**
逐步品牌演进为 **Gemini Notebook**（`notebook.google.com`），旧入口过渡中，核心“基于你上传资料的有引用问答与音频概览”体验延续。

**Q3：为什么我照着网上教程装 `google-generativeai` 报错或没新功能？**
那是旧版 SDK。新项目请统一使用 Python 的 `google-genai` 或 JS/TS 的 `@google/genai`（详见 [docs/dev-and-deploy.md](docs/dev-and-deploy.md)）。

**Q4：本仓库和 `Awesome-ChatGPT`、`Awesome-Muse` 是什么关系？**
同属于 `ai919` 维护的 AI 全生态三件套：分别聚焦 OpenAI/ChatGPT、Meta Muse 与 Google AI/Gemini 三大阵营，彼此不混成大杂烩。

---

## 🤝 参与贡献

欢迎提交优质项目、实战案例、提示词模板或纠错死链！投稿前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)（维护规范与多 Agent 协作边界见 [AGENTS.md](AGENTS.md)）。

- 推荐新资源 / 报死链：[新建 Issue](.github/ISSUE_TEMPLATE/submit-resource.md)（72 小时内核验回复）
- 开源协议：[MIT License](LICENSE)
