# 📚 Gemini Notebook（原 NotebookLM）、Workspace AI 与 Gems

> 返回主指南：[README.md](../README.md) · 核验日期：`2026-12-31`

这是 Google AI 生态里**普通用户最容易立刻感知到爽感**的国民级效率组合：以你的私有资料为事实底座、不瞎编乱造，还能一键把枯燥材料变成播客音频、思维框架与复习卡片。

---

## 一、官方核心入口

- **[Gemini Notebook（原 NotebookLM）](https://notebook.google.com/)** `☁️ 官方` `🆓 有免费档` — 新统一入口；基于你上传的 PDF、网页、文档与音频做**有引用溯源**的问答与播客总结（旧入口 `https://notebooklm.google.com/` 过渡中）。
- **[Gemini 主入口（Gems / Workspace 联动）](https://gemini.google.com/)** `☁️ 官方` `🆓 有免费档` — 在网页/App 内创建专属 **Gems**（固化角色与规则的助手），Google AI Pro 及以上可深度联动 Gmail、Docs、Sheets 等 Google Workspace 应用。

---

## 二、Gemini Notebook 高效工作流（SOP）

1. **资料库隔离法**：按“单一项目 / 单一课程 / 单一主题”建笔记本，别把无关杂物全塞一个本子，回答引用的信噪比高得多。
2. **先结构化再发散**：导入来源后，先让它输出“来源目录 + 互相矛盾的观点 + 关键数字清单”，再进入深度提问或生成播客。
3. **双语学习与通勤听书**：把英文论文/长报告丢进去，用自定义指令生成中文要点风格的音频概览，通勤时间先建立宏观认知。
4. **防幻觉校验**：关键结论务必点开句末引用角标核对原文段落，不要把生成摘要直接当终稿证据。

---

## 三、Google Workspace AI 与 Gems 实用建议

- **Gmail**：优先让它做“长邮件串 3 行摘要 + 待办提取 + 语气更克制的回复草稿”，发送前人工扫一眼收件人与承诺日期（涉及外发请保持人工审批）。
- **Docs / Sheets**：Docs 适合把零散会议纪要转成统一结构的需求稿；Sheets 适合用自然语言生成分类表结构、公式解释与异常值检查。
- **Gems 定制**：把你高频重复的写作规范、审查清单与语气要求固化成 Gem（参考 [prompts.md](prompts.md) 的 Gem 骨架），省得每次复制长提示词。

---

## 四、高星社区工具与开源平替（2026-12-31 核验，未逐项实测）

- **[teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py)** `🔓 开源` `🔐 需写权限` — 20,698 星，MIT。非官方 Python API 与 Agentic Skill，支持程序化操作 Gemini Notebook；**提醒**：非官方接口随时可能受上游变动影响，注意账号安全与平台合规边界。
- **[MODSetter/SurfSense](https://github.com/MODSetter/SurfSense)** `🔓 开源` `📱 端侧/本地` — 17,717 星，Apache-2.0。面向机密与涉密文档的开源 NotebookLM 平替，适合需要离线/私有化部署的团队。
- **[souzatharsis/podcastfy](https://github.com/souzatharsis/podcastfy)** `🔓 开源` `🎨 多模态` — 6,914 星，Apache-2.0。开源版“播客音频概览”工具，将网页/PDF/文本自动转为多角色对话音频。
- **[joeseesun/qiaomu-anything-to-notebooklm](https://github.com/joeseesun/qiaomu-anything-to-notebooklm)** `🔓 开源` — 6,744 星，MIT。多源内容转 NotebookLM 处理器 Skill，支持公众号/微信等多种内容源整理入库。
- **[serenakeyitan/awesome-notebookLM-prompts](https://github.com/serenakeyitan/awesome-notebookLM-prompts)** `🔓 开源` — 4,882 星，MIT。精选 NotebookLM 幻灯片与高质量引导提示词集合。
