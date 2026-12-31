# 🛠️ Gemini API 开发部署、客户端与网关

> 返回主指南：[README.md](../README.md) · 核验日期：`2026-12-31`

写代码接 Google AI，最容易踩的坑是**照搬过时旧包**或**没开降本特性白烧额度**。本页把最新官方 SDK、降本策略、企业级 Vertex AI 以及多模型客户端/网关一次理顺。

---

## 一、官方统一 SDK（避坑旧版迁移）

> [!WARNING]
> **别再装旧版 `google-generativeai`！** Google 已全面转向新一代统一 **Google Gen AI SDK**，同一套代码可同时对接 Gemini Developer API（AI Studio）与 Google Cloud Vertex AI。

- **[googleapis/python-genai](https://github.com/googleapis/python-genai)** `☁️ 官方` `🔓 开源` — 4,176 星，Apache-2.0（2026-12-31 核验）。新一代官方 Python SDK（`pip install google-genai`）。
- **[googleapis/js-genai](https://github.com/googleapis/js-genai)** `☁️ 官方` `🔓 开源` — 1,746 星，Apache-2.0（2026-12-31 核验）。新一代官方 TypeScript / JavaScript SDK（`npm install @google/genai`）。
- **[google-gemini/cookbook](https://github.com/google-gemini/cookbook)** `☁️ 官方` `🔓 开源` — 18,355 星，Apache-2.0（2026-12-31 核验）。官方 API 实战代码库。
- **[google/langextract](https://github.com/google/langextract)** `☁️ 官方` `🔓 开源` — 40,159 星，Apache-2.0（2026-12-31 核验）。面向生产环境的非结构化文本结构化抽取库。
- **[Vertex AI](https://cloud.google.com/vertex-ai)** `☁️ 官方` — 企业级托管平台，提供 SLA、IAM 权限治理、VPC 与区域合规支持（示例代码见 [GoogleCloudPlatform/generative-ai](https://github.com/GoogleCloudPlatform/generative-ai)）。

---

## 二、生产环境降本 4 招（2026-12-31 核验官方口径）

1. **三档模型路由**：高频简单清洗/分类走轻量快速档（如 Helium / Flash 类），复杂代码与长文分析走 Neon，只有难题攻坚才切 Carbon。
2. **开 Context Caching（上下文缓存）**：反复查询同一份大代码库、长合同或知识文档时，启用缓存避免每次重付全量输入 Token。
3. **非实时任务走 Batch API**：离线翻译、批量打标、夜跑摘要不急着秒回，走批处理通常可享 **5 折优惠**（以 [ai.google.dev](https://ai.google.dev/) 计费页为准）。
4. **结构化输出 + 硬校验**：明确约束 JSON Schema 与输出长度上限，防止模型自由发挥写出长篇废话白烧昂贵的输出 Token。

---

## 三、自托管客户端与多模型统一网关（支持 Gemini / Vertex AI）

| 项目 | 链接 | 星数（2026-12-31） | 许可证 | 一句话定位 |
| :--- | :--- | :--- | :--- | :--- |
| **Open WebUI** | [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,581 | 自定义（NOASSERTION） | 功能最全的自托管 AI Web 界面，支持 Ollama（Gemma）与 API |
| **LobeChat / LobeHub** | [lobehub/lobe-chat](https://github.com/lobehub/lobe-chat) | 87,029 | 自定义（NOASSERTION） | 现代美观的多模型与 Agent 协作平台，原生支持 Gemini API |
| **LiteLLM** | [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,461 | 自定义（NOASSERTION） | 统一 LLM 网关（Rust 核心 + Python SDK），统一路由 Gemini/Vertex AI/百余模型 |
| **Cherry Studio** | [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | 55,001 | AGPL-3.0 | 跨平台开源桌面工作台，原生支持 Gemini 多模态与工作流 |

> **安全提醒**：自托管客户端或网关务必加访问鉴权与 HTTPS，切勿把带余额的 API 网关无鉴权暴露在公网。
