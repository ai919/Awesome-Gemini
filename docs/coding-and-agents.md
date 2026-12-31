# 💻 AI 编程与 Agent 全工具链

> 返回主指南：[README.md](../README.md) · 核验日期：`2026-12-31`

Google 在 AI 编程与 Agent 基础设施上铺开了完整拼图：从终端 CLI、异步云端 Coding Agent、桌面 IDE/Agent 平台，到多智能体开发框架（ADK）和开放互通协议（A2A）。

---

## 一、编程 Agent 与平台入口

- **[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)** `☁️ 官方` `🔓 开源` `💻 编程/Agent` `🔐 需写权限` — 110,474 星，Apache-2.0（2026-12-31 核验）。Google 官方开源终端 AI Agent，直接在命令行读仓、改码、跑命令并接入 CI/CD 与扩展。
- **[Google Antigravity](https://antigravity.google/)** `☁️ 官方` `💻 编程/Agent` `🔐 需写权限` — Google 新一代 AI Agent 编程与协同平台（Google AI Ultra 享优先权益）。
- **[google-antigravity/antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python)** `☁️ 官方` `🔓 开源` `💻 编程/Agent` — 4,877 星，Apache-2.0（2026-12-31 核验）。官方 Python SDK，用于构建充分发挥 Antigravity 能力的自定义 AI Agent。
- **[Google Jules](https://jules.google/)** `☁️ 官方` `💻 编程/Agent` `🔐 需写权限` — 面向 GitHub 工作流的异步编程 Agent，其核心远程自治能力正与 Google Antigravity 远程 Agent 生态协同演进。

### Gemini CLI 扩展与精选清单
- **[Piebald-AI/awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli)** `🔓 开源` — 867 星，CC0-1.0（2026-12-31 核验）。Gemini CLI 社区工具、工作流与资源精选。
- **[Piebald-AI/awesome-gemini-cli-extensions](https://github.com/Piebald-AI/awesome-gemini-cli-extensions)** `🔓 开源` — 237 星，CC0-1.0（2026-12-31 核验）。专注 Gemini CLI 扩展插件的目录清单。

---

## 二、Agent 框架与开放协议（ADK / A2A / Genkit / MCP）

| 项目 / 协议 | 链接 | 星数（2026-12-31） | 许可证 | 定位 |
| :--- | :--- | :--- | :--- | :--- |
| **ADK Python** | [google/adk-python](https://github.com/google/adk-python) | 22,904 | Apache-2.0 | Google 官方代码优先 Agent 开发、评估与部署工具包 |
| **ADK 官方文档** | [google.github.io/adk-docs](https://google.github.io/adk-docs/) · [源码仓](https://github.com/google/adk-docs) | 1,577 | Apache-2.0 | ADK 架构、多 Agent 编排与部署指南 |
| **A2A 协议** | [a2aproject/A2A](https://github.com/a2aproject/A2A) | 27,143 | Apache-2.0 | Agent2Agent 开放协议，解决不同框架/厂商智能体之间的互通 |
| **Firebase Genkit** | [firebase/genkit](https://github.com/firebase/genkit) | 6,766 | Apache-2.0 | 支持 JS / Go / Dart / Python 的开源 Agentic 应用开发框架 |
| **MCP 协议** | [modelcontextprotocol.io](https://modelcontextprotocol.io/) | — | 开放标准 | 将外部工具、数据源与编程 Agent 安全桥接的通用协议 |

> **A2A 与 MCP 怎么区分？** 简单记：**MCP 管“Agent 连工具/数据”**（手和眼），**A2A 管“Agent 连 Agent”**（团队协作通信），两者互补不冲突。

---

## 三、Agent 写权限与安全边界提醒

凡是赋予 **终端执行、改代码、提 PR、发邮件、改云端资源** 权限的编程 Agent（标注 `🔐 需写权限`），建议遵守 4 条底线：

1. **隔离工作区**：在独立 Git 分支或沙箱/容器内运行破坏性任务，避免直改 `main`。
2. **敏感操作人工审批**：删除文件、强推远端、对外发消息、生产库变更必须留人工确认闸口。
3. **最小凭证原则**：使用只读或临时受限 Token，严禁把主账号密码或生产明文 Key 写进 Prompt。
4. **验证先行**：在任务说明里写清“怎么算完成”（跑通单测、构建通过、输出 diff），比堆几百行约束更有用。
