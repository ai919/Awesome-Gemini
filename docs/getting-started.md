# 🚀 新手 30 分钟上手 Google AI / Gemini

> 返回主指南：[README.md](../README.md) · 核验日期：`2027-01-01`（订阅价格与额度可能随地区/活动调整，**一律以官网最新页面为准**）

刚接触 Google AI 全家桶，最容易懵在“入口太多、名字太杂、免费档与付费档搞混”。按这 30 分钟走完一遍，就能选对工具、不花冤枉钱、不踩假站坑。

---

## 一、先认准 4 个官方主入口

| 你想做什么 | 官方入口 | 定位 |
| :--- | :--- | :--- |
| 日常问答、写作、多模态对话、Deep Research、Gems | **[gemini.google.com](https://gemini.google.com/)** `☁️ 官方` `🆓 有免费档` | 面向普通用户的 Gemini 主入口（含网页与移动 App） |
| 免费试玩最新模型、调提示词、拿 Gemini API Key | **[aistudio.google.com](https://aistudio.google.com/)** `☁️ 官方` `🆓 有免费档` | 面向开发者与重度玩家的原型工坊，独立于消费级订阅 |
| 上传 PDF/网页/文档做知识库与播客总结 | **[notebook.google.com](https://notebook.google.com/)** `☁️ 官方` `🆓 有免费档` | Gemini Notebook（原 NotebookLM；旧域名 `notebooklm.google.com` 过渡中） |
| 查 API 文档、SDK 接入、计费与模型卡 | **[ai.google.dev](https://ai.google.dev/)** `☁️ 官方` | Gemini API 官方开发者文档与 Gemma 入口 |

---

## 二、消费级订阅档位怎么选（美区价格，2027-01-01 核验，以官网为准）

Google 已将早期 “Gemini Advanced / Google One AI Premium” 体系重组为清晰的分层方案，绑定云存储与生态权益：

| 档位 | 参考价格（USD） | 核心权益 | 适合谁 |
| :--- | :--- | :--- | :--- |
| **Free** | **$0 / 月** | 基础 Flash 模型 + 有限 Pro 每日额度、15 GB 云存储 | 先体验日常问答与基础多模态 |
| **Google AI Plus** | **$4.99 / 月**（地区价格不同） | 更高用量与生图额度、400 GB 云存储 | 轻量高频用户、想低成本扩容量 |
| **Google AI Pro** | **$19.99 / 月** | 高额度前沿模型（含 Neon 等）、Deep Research、增强 Gemini Notebook、Workspace（Gmail/Docs/Sheets）深度集成、5 TB 存储 | **绝大多数职场/创作/编程主力推荐档** |
| **Google AI Ultra（5x）** | **$99.99 / 月** | Pro 5 倍用量、Carbon/Neon 前沿权限、Antigravity 优先权、Project Genie（Genie 4）、20 TB 存储、YouTube Premium 个人权益 | 重度开发者、AI 视频/世界模型创作者 |
| **Google AI Ultra（20x）** | **$199.99 / 月** | Pro 20 倍用量、30 TB 存储与顶级权益（如 YouTube Premium Family 等） | 全天候高频生产力与团队核心个人 |

> [!TIP]
> **隐私差异必看**：Free 免费档（含 Gemini App 与 AI Studio Free Tier）的输入数据**可能被用于改进 Google 产品**；涉密、客户资料或未公开代码，请使用付费 API 档（Pay-as-you-go，不用于训练）或企业级 [Vertex AI](https://cloud.google.com/vertex-ai)。

---

## 三、AI Studio 免费额度 vs 消费级订阅：别搞混！

1. **两套账本彼此独立**：在 Google AI Studio 里申请的 API Key 走开发者额度与计费，不占用你的 Gemini 网页订阅聊天次数（部分高档 Pro/Ultra 订阅会额外发放月度 Cloud/API 赠金，具体以账单页为准）。
2. **Free Tier（免费档 API）**：适合个人脚本、测试原型和轻度自动化，**$0 起步**；Hydrogen/Helium 等免费档约 20 次/日·项目（2026-12-31 第三方实测 AI Studio 限额页，官方不保证固定数值，以自己项目限额页为准），Carbon/Neon 无免费档，输入可能用于改进模型。
3. **Paid Tier（按量付费 API）**：绑卡开启后解锁更高并发、**Context Caching（上下文缓存）**、**Batch API（批处理 5 折）** 与完整数据隐私承诺。

---

## 四、新手 30 分钟上手清单

- **第 0–5 分钟**：登录 `gemini.google.com`，熟悉模型切换与文件/图片上传。
- **第 5–12 分钟**：打开 `notebook.google.com`，建一个测试笔记本，丢进 2 份长 PDF，试一次带引用的问答与音频概览。
- **第 12–20 分钟**：去 `aistudio.google.com` 体验 System Instructions（系统指令）与参数调优，了解免费档与付费档边界。
- **第 20–30 分钟**：把 [prompts.md](prompts.md) 里的 1~2 套模板存成常用提示词或自定义 Gem，立即接手你手头的周报、文档或排障任务。

---

## 五、防假站与防踩坑清单

1. **警惕假冒站与套壳站**：搜索“Gemini 登录”“NotebookLM 中文版”时，认准 `google.com` / `google.dev` 官方域名，不把账号密码输入第三方镜像站。
2. **远离低价代充与共享号池**：共享号存在隐私泄露、对话串号与随时封号风险；低价黑卡代充可能牵连整个 Google 主账号（含 Gmail / 云盘 / 照片）。
3. **严禁公开提交 API Key**：在 AI Studio 创建的 `GEMINI_API_KEY` 务必放进环境变量或 `.env` 并加入 `.gitignore`，切勿贴进公开仓库、Issue 或截图。
4. **注意旧 SDK 与旧命名踩坑**：开发者现在应使用新一代统一 `google-genai` SDK（见 [dev-and-deploy.md](dev-and-deploy.md)），别再照搬过时的 `google-generativeai` 旧教程；查 NotebookLM 也别惊讶页面跳转到 `notebook.google.com`。
5. **想找更多实证免费额度信息**：可关注持续维护的 [AI 薅羊毛日报](https://hao.itis.chat) 与 [AI 导航站 itis.chat](https://itis.chat)（均标注实证与核验口径）。
