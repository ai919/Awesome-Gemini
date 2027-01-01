# 🧪 最新模型与生态实战案例

> 返回主指南：[README.md](../README.md) · 核验日期：`2027-01-01`
> 收录标准：只收当前主力模型（Gemini 4 Carbon / Neon / Hydrogen / Helium、Gemini Titanium、Genie 4、Gemini Live、Gemma 4）的分工方法、官方案例与可核验开源项目；实测与未实测明确区分。模型换代后旧案例移入文末历史归档。

---

## 一、Gemini 4 家族怎么选型与分工

别再所有任务都怼最强模型——按“推理深度 × 延迟 × 额度”三档路由，省钱又快：

| 模型 | 发布时间 | 定位 | 推荐使用场景 |
| :--- | :--- | :--- | :--- |
| **Gemini 4 Argon** | 2026-10-13 全球可用（10-01 公布） | Gemini 4 家族首个前沿模型，编程/金融/法律/科研深水任务 | API 与 Pro/Ultra 订阅中的长程推理（后被 Carbon/Neon 分工覆盖） |
| **Gemini 4 Carbon** | 2026-11-10 全面可用（10-28 公布） | 最高档深度推理旗舰（AI Ultra 可用） | 复杂系统架构、跨仓难题攻坚、科研与高难度多步规划 |
| **Gemini 4 Neon** | 2026-11-18 | 复杂编程与深度分析主力（AI Pro 可用） | 日常重度写代码、长文档深度拆解、性价比最高的主力档 |
| **Gemini 4 Hydrogen** | 2026-11-12 | 高速 Agentic 执行 | 高频工具调用、多步自动化子任务、批处理管线 |
| **Gemini Helium** | 2026-12-18 | Hydrogen 日常高速迭代版 | 网页/App 快速问答、低延迟对话与高频 API 调用 |
| **Gemini Titanium** | 2026-12 | 前沿网络安全模型，仅 Fairwind Beacon 批准伙伴（partner-only，非公众订阅） | 漏洞发现与防御等受控专业场景 |

> [!NOTE]
> 以上定位整理自 Google 官方博客与公开资料（2027-01-01 核验；Helium 官方名不带「4」，API $1.50/$7.50 每百万 token），具体 API 模型 ID、上下文长度与计费请以 [ai.google.dev](https://ai.google.dev/) 最新模型页为准。

---

## 二、官方标杆示例与全栈实战

- **[google-gemini/cookbook](https://github.com/google-gemini/cookbook)** `☁️ 官方` `🔓 开源` — 18,355 星，Apache-2.0（2026-12-31 核验，未逐篇实测）。官方最全的 Gemini API 示例库，覆盖多模态、工具调用、上下文缓存与结构化输出。
- **[GoogleCloudPlatform/generative-ai](https://github.com/GoogleCloudPlatform/generative-ai)** `☁️ 官方` `🔓 开源` — 18,193 星，Apache-2.0（2026-12-31 核验，未实测）。Google Cloud / Vertex AI 官方 Notebook 与企业级参考架构合集。
- **[google-gemini/gemini-fullstack-langgraph-quickstart](https://github.com/google-gemini/gemini-fullstack-langgraph-quickstart)** `☁️ 官方` `🔓 开源` `💻 编程/Agent` — 18,453 星，Apache-2.0（2026-12-31 核验，未实测）。官方全栈研究型 Agent 快速脚手架（前端 + LangGraph + Gemini），适合学习“搜索 → 反思 → 引用输出”完整链路。
- **[google/langextract](https://github.com/google/langextract)** `☁️ 官方` `🔓 开源` — 40,159 星，Apache-2.0（2026-12-31 核验，未实测）。把合同、报告、医疗文本等非结构化内容精准抽成可溯源结构化数据的 Python 库。

---

## 三、Gemini Live 与实时交互实战

- **[Project-N-E-K-O/N.E.K.O](https://github.com/Project-N-E-K-O/N.E.K.O)** `🔓 开源` `🎨 多模态` — 3,440 星，Apache-2.0（2026-12-31 核验，未实测）。专为 Live 类实时模型（Gemini Live / GPT-Live）打造的开源数字生命框架，适合搭建长期语音陪伴与桌宠互动。
- **Genie 4 实时世界模拟** `☁️ 官方` `🎨 多模态` — 2026-11-18 扩展至 Project Genie（Google AI Ultra），2026-11-19 开放 Gemini API 与 [Google AI Studio](https://aistudio.google.com/)；支持文本/参考图初始化可交互虚拟世界，详见 [Google DeepMind](https://deepmind.google/)。

---

## 四、Gemma 4 本地与多模态微调实战

- **[google-gemma/cookbook](https://github.com/google-gemma/cookbook)** `☁️ 官方` `🔓 开源` `📱 端侧/本地` — 4,222 星，Apache-2.0（2026-12-31 核验，未实测）。Gemma 开源家族官方微调、推理与部署实操合集。
- **[mattmireles/gemma-tuner-multimodal](https://github.com/mattmireles/gemma-tuner-multimodal)** `🔓 开源` `📱 端侧/本地` — 1,519 星，MIT（2026-12-31 核验，未实测）。在 Apple Silicon 上微调 Gemma 4 / 3n（支持音频、图像与文本），适合 Mac 开发者本地练手。

---

## 历史归档

- （模型换代后，上一代实战案例移至此处归档）
