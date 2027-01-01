# 🔓 Gemma 开源模型与端侧/本地部署

> 返回主指南：[README.md](../README.md) · 核验日期：`2027-01-01`

如果你想**完全离线运行、零 API 账单、数据绝对不出本地**，Google DeepMind 的 **Gemma 开源权重家族** 是非常能打的选择——覆盖从手机/边缘端到工作站/云端的全尺寸谱系。

---

## 一、Gemma 4 家族与官方入口

- **[Gemma 官方主页](https://ai.google.dev/gemma)** `☁️ 官方` `🔓 开源` `📱 端侧/本地` — 模型下载、许可说明与最新 **Gemma 4** 多模态家族总入口。
- **Gemma 4 核心亮点（2026 年中发布）**：强化推理与 Agentic 工作流能力，引入统一多模态变体（支持文本、图像与音频输入），同时衍生 **EmbeddingGemma 2**（2026-10-06，多模态向量检索）、**MedGemma 2** 与 **CellGemma**（2026-12，医疗/细胞生物学垂直）等专项分支。
- **[google-deepmind/gemma](https://github.com/google-deepmind/gemma)** `☁️ 官方` `🔓 开源` — 5,988 星，Apache-2.0（2026-12-31 核验）。Google DeepMind 官方 Gemma 开源代码库。
- **[google-gemma/cookbook](https://github.com/google-gemma/cookbook)** `☁️ 官方` `🔓 开源` — 4,222 星，Apache-2.0（2026-12-31 核验）。官方实战指南、量化、微调与推理示例集合。
- **[google-gemma/gemma-translator](https://github.com/google-gemma/gemma-translator)** `☁️ 官方` `🔓 开源` — 1,705 星，Apache-2.0（2026-12-31 核验）。基于 Gemma 的轻量级翻译示例项目。

---

## 二、本地推理、端侧框架与微调工具

| 项目 | 链接 | 星数（2026-12-31） | 许可证 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **Ollama** | [ollama/ollama](https://github.com/ollama/ollama) | 192,019 | MIT | 个人电脑本地一键拉取与运行开源模型（最省心入门） |
| **gemma.cpp** | [google/gemma.cpp](https://github.com/google/gemma.cpp) | 7,126 | Apache-2.0 | 官方轻量独立 C++ 推理引擎，适合研究与无重依赖嵌入 |
| **LiteRT** | [google-ai-edge/LiteRT](https://github.com/google-ai-edge/LiteRT) | 3,802 | Apache-2.0 | TensorFlow Lite 继任者，Google 官方端侧高性能推理框架（Android/iOS/边缘） |
| **Gemma Tuner Multimodal** | [mattmireles/gemma-tuner-multimodal](https://github.com/mattmireles/gemma-tuner-multimodal) | 1,519 | MIT | 在 Apple Silicon Mac 上微调 Gemma 4 / 3n 音视频文本多模态模型 |

---

## 三、本地选型与避坑提示

1. **先跑通再折腾微调**：绝大多数个人场景直接用 [Ollama](https://ollama.com/) 或 Open WebUI 配合适配显存/内存的量化版 Gemma 即可，先验证效果再决定是否做 LoRA/全参数微调。
2. **注意归档旧仓库**：早期 PyTorch 仓 `google/gemma_pytorch` **已归档（archived）**，查新示例与代码请转去 `google-deepmind/gemma` 与 `google-gemma/cookbook`。
3. **核对许可证条款**：Gemma 代码库通常为 Apache-2.0，但**模型权重使用条款**（商用、分发、安全限制）请务必以 **Gemma 官网** 对应版本的许可说明为准。
