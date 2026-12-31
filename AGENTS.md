# 🤖 Awesome-Gemini 维护指南（人类 & AI Agent 通用）

本文件为 `ai919/Awesome-Gemini` 的唯一维护规范。无论你是仓库作者、Meta Muse 在线主运营 Agent，还是接手本仓库的本地 Coding Agent，请严格遵循以下定位、收录红线、校验流程与协作边界。

---

## 1. 仓库定位与收录红线

- **核心定位**：**「收藏这一个就够了」**——聚焦整个 **Google AI / Gemini 全生态**的中文旗舰实战知识库，均衡覆盖普通用户与免费额度（Gemini App / AI Studio / Gemini Notebook / Workspace AI）、创作者多模态（Nano Banana / Imagen / Veo / Lyria / Genie）、开发者与开源（`google-genai` SDK / Gemini CLI / Antigravity / Jules / ADK / A2A / Gemma / LiteRT）。
- **核验原则**：每条关键数据（星数、许可证、发布日期、订阅价格、额度政策）必须标注核验日期；实测与未实测严格区分，禁止含糊吹捧。

### 准入标准（满足其一）
1. Google AI / Gemini 官方入口、产品、API、SDK、开源项目、文档与重要政策变化。
2. 面向 Gemini / AI Studio / Gemini Notebook（原 NotebookLM）/ Workspace AI 用户的优质教程、提示词模板与社区工具。
3. 明确支持 Gemini / Vertex AI 的 AI 编程工具、Agent 框架（ADK / A2A / Genkit / MCP）、客户端与多模型网关。
4. Nano Banana / Imagen、Veo、Lyria、Genie 多模态创作指南与合规提示词资源。
5. Gemma 开源模型生态（`gemma.cpp` / LiteRT / Ollama / 微调）与同类高星 Awesome 宝库。

### 拒绝红线
- 与 Google AI / Gemini 生态无直接关系的泛 AI 大杂烩或纯竞品单独教程。
- 假冒站点、镜像站、低价代充、共享账号池、逆向破解、诱导泄露明文 API Key 或绕过安全审批的脚本。
- 未经核实存在的 URL、已归档（`archived: true`）仍当主力推荐的仓库、无实证的暴富/收益宣传。
- 未披露利益相关的自荐条目。

---

## 2. 仓库文件结构

| 文件 / 目录 | 职责 | 更新规则 |
| :--- | :--- | :--- |
| `README.md` | 中文旗舰主门面与全生态全景索引 | 首屏三痛点 + 30 秒定位 + 编辑精选 + 新闻/实战/全板块露出，保持高信噪比 |
| `README.en.md` | 英文总览页（精炼版） | 与 `README.md` 重大版本和本周精选同步 |
| `docs/getting-started.md` | 新手 30 分钟上手、订阅选档、免费额度与避坑 | 价格或档位调整时同步核验日期与「以官网为准」说明 |
| `docs/news.md` | Google AI / Gemini 官方动态与历史归档 | 只收官方发布与重要政策变化，首页保留近期重点 |
| `docs/model-cases.md` | 最新模型实战案例与生态标杆项目 | 模型换代后将上一代案例移入文末历史归档 |
| `docs/radar.md` | 本周精选、同类宝库与每日自动雷达 | 人工精选在标记之外；自动区 `<!-- AUTO-RADAR:* -->` 仅供脚本维护 |
| `docs/notebooklm-workspace.md` | Gemini Notebook（原 NotebookLM）、Workspace AI 与 Gems | 新扩展/工作流沉淀至此，非官方工具须明示风险 |
| `docs/coding-and-agents.md` | Gemini CLI、Antigravity、Jules、ADK、A2A、Genkit 与 MCP | 涉及写操作/外发能力的工具必须标注安全边界 |
| `docs/multimodal.md` | Nano Banana / Imagen、Veo、Lyria、Genie 多模态创作 | 保留水印（SynthID / C2PA）与版权合规提醒 |
| `docs/gemma-and-local.md` | Gemma 开源家族、端侧推理 LiteRT 与本地微调 | 同步记录新模型权重、框架支持与硬件要求 |
| `docs/dev-and-deploy.md` | `google-genai` SDK、降本策略、Vertex AI 与客户端/网关 | 强调新统一 SDK，避免误导用户使用旧版已弃用包 |
| `docs/prompts.md` | 即用中文 Prompt / System Instruction / Gem 模板 | 保持可直接复制、无废话、标注适用产品 |
| `CONTRIBUTING.md` | 社区投稿与 PR 规范 | 与本文件红线和微标签保持一致 |
| `scripts/update_radar.py` | 每日自动雷达抓取脚本（仅标准库） | 工程底座文件，默认不由日常运营随意改动 |
| `.github/workflows/daily-radar.yml` | 每日自动刷新 `docs/radar.md` 自动区 | 工程底座文件 |
| `.github/workflows/link-check.yml` | 每周一与 docs/README 变动时的死链巡检 | 工程底座文件 |

---

## 3. 条目格式与微标签规范

- **微标签图例**（按需选用 1~3 个）：
  - `` `☁️ 官方` `` · `` `🔓 开源` `` · `` `🆓 有免费档` `` · `` `💻 编程/Agent` `` · `` `🎨 多模态` `` · `` `📱 端侧/本地` `` · `` `🔐 需写权限` ``
- **标准条目格式**：
  ```markdown
  - **[名称](https://example.com)** `🔓 开源` `💻 编程/Agent` — 一句话结论（适合谁 / 解决什么）。
  ```
- **元数据要求**：
  - GitHub 项目标注星数、许可证与核验日期（无许可证则如实写「未声明许可证」）。
  - 订阅/API 价格与免费额度注明核验日期并加上「以官网为准」。
  - 涉及发送邮件、改云端文档、本地写文件或调用终端命令的工具/Skill，附加 `` `🔐 需写权限` `` 并写明安全边界。
- **URL 硬性铁律**：
  - **同一 Markdown 文件内严禁重复出现相同 URL**（首页与二级页重复露出同一核心条目属于刻意设计，允许）。
  - 新增任何链接前必须先联网核实存在，严禁凭记忆编造。
  - X / 社媒内容只摘录要点 + 点评 + 原帖链接，不全文转载。

---

## 4. 标准更新 SOP 与校验命令

1. **信息核查**：巡查 `blog.google`、`ai.google.dev`、`cloud.google.com/blog`、`deepmind.google`、`docs/radar.md` 自动区及社区 Issue / PR，确认新发布、更名、停用或星数变化。
2. **去重与红线过滤**：对照第 1 节过滤无关与高危内容；检查目标文件内是否已存在相同 URL。
3. **编辑更新**：更新 `README.md` 与对应 `docs/*.md`；重大版本或本周精选同步到 `README.en.md`；同步顶部「最近更新」日期。
4. **本地 0 重复 URL 校验**（每次提交前必跑）：
   ```bash
   python -c "
   import re, glob
   from collections import Counter
   for path in ['README.md', 'README.en.md'] + sorted(glob.glob('docs/*.md')):
       urls = re.findall(r'https?://[^\s\)\]>\"\'`]+', open(path, encoding='utf-8').read())
       dups = {k: v for k, v in Counter(urls).items() if v > 1}
       print(path, 'total:', len(urls), 'unique:', len(set(urls)), 'dups:', dups)
   "
   ```
   要求所有文件的 `dups` 均为空字典 `{}`。
5. **提交前同步**：执行 `git pull --rebase origin main`，确认无冲突后再提交推送。

---

## 5. 本机多 GitHub 账号推送配置（重要）

本机配置了多个 GitHub 账号通道，本仓库归属于 **`ai919`**。推送前确认局部配置（切勿覆盖全局 `~/.gitconfig`）：

- **Remote URL**：必须使用 `~/.ssh/config` 中定义的 `github.com-ai919` 别名：
  ```bash
  git remote set-url origin git@github.com-ai919:ai919/Awesome-Gemini.git
  ```
- **局部提交者身份**：
  ```bash
  git config user.name "AI"
  git config user.email "49973376+ai919@users.noreply.github.com"
  ```
- **验证通道与推送**：
  ```bash
  ssh -T git@github.com-ai919   # 应返回 Hi ai919! You've successfully authenticated...
  git add -A
  git commit -m "docs: update Google AI / Gemini ecosystem resources (YYYY-MM-DD)"
  git push origin main
  ```

---

## 6. 多 Agent 协作约定（Meta Muse 在线主运营 + 本地 Coding Agent 辅助/兜底）

本仓库采用 **「Meta Muse 在线主运营 + 本地 Coding Agent 兜底辅助」** 的双层协作模式，双方均以本文件（`AGENTS.md`）为唯一维护规范：

| 角色 | 核心职责 | 边界与约束 |
| :--- | :--- | :--- |
| **Meta Muse（在线主运营）** | 定期追踪 Google 官方与 GitHub 生态动态、筛选增量资源进 `README.md` / `docs/news.md` / `docs/model-cases.md` / `docs/radar.md`（仅人工区）、处置社区投稿 Issue/PR（72 小时内核验）、修复 Link Checker 死链、更新顶部最近更新与 `README.en.md` 重大摘要 | 1. 每次更新前必须先读本文件，严守收录红线、去重与安全标注；<br>2. **禁止擅自修改工程底座文件**（`AGENTS.md`、`LICENSE`、`.github/workflows/*`、`scripts/update_radar.py`），如需调整先在简报中提醒作者；<br>3. 严禁手动改动 `docs/radar.md` 的 `AUTO-RADAR:START` ~ `AUTO-RADAR:END` 自动区；<br>4. 本周期无高价值新增或死链时**跳过提交**，不凑活跃度；<br>5. 每次提交后向作者输出 5 行以内的简明更新简报 |
| **本地 Coding Agent（辅助/兜底）** | 负责仓库结构大改版、新增/重构 `docs/*.md` 专题、脚本与 CI 工作流升级、周期性全仓深度体检（去重/死链/排版一致性）与 Git 冲突修复 | 1. **防冲突铁律**：本地编辑与推送前**必须先执行 `git pull --rebase origin main`**，基于 Muse 最新提交继续工作，严禁强推覆盖远端历史；<br>2. 仅在作者显式触发或需要深度工程维护时介入，不干扰日常主运营节奏 |
