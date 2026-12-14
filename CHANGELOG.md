# 流程更新记录

<!-- 最新的在最上面。版本号格式：年-月-日.序号。AI 和进度网页靠第一个“## ”标题判断版本，不要改这个格式。 -->

## 2026-12-14.2
- **结构拆仓大瘦身（本科与期刊彻底解耦）**：将原 `toolkit/` 全部高阶实证/期刊方法、文本审计与 R 计量脚本迁移并重构至独立公开仓库 [Emergence-Pro](https://github.com/charlie-yus/Emergence-Pro)（6 份无内部暗号的阶段指南 ＋ 4 套可运行工具箱）。
- 本仓库（`Emergence`）回归纯粹的**本科毕业论文小白工作流**：同步清理 `README.md`、`AGENTS.md`、`workflow/00-principles.md`、`resources/using-ai.md` 与 `resources/quality-checklist.md` 中的口径分歧和高阶术语干扰，保留实用避坑手册（9 个大坑）与 30 点软自检清单；在入口保留 1 行跳转至 `Emergence-Pro` 供冲刺硕博/期刊的同学按需使用。

## 2026-12-14.1
- 依据近期实证取证、科研工程化与论文终稿润色实战复盘，向 `toolkit/` 增量合入 **10 项高杠杆新条目**（`catalog.jsonl` 99→109 项，零冗余零路径泄露）：
  - **协作底座与写作终审（00/06 卡 + `lessons-and-priorities.md` 坑 9）**：确立 **“模型终稿硬分工铁律”**（GPT/Codex 严格限定在计量建模、数据清洗、代码取证与对抗审稿，**严禁外包中英文终稿正文润色**以防过度防御叠甲与中文句式杂糅）；新增去防御“三处定位门禁”、中文摘要 300–500 字 / 结语 3 段×3 句标尺，以及人工通读防句式杂糅终检。
  - **选题、文献与文本测度（01/02/04 卡）**：新增**五路独立红队选题压测＋第 1 周真实数据预检**（先核控制组纯净度与伪对照赛马）；明确**“未核验全文 PDF 绝不入正引”**红线与本地双语 SQLite FTS5 毫秒检索底座；新增文本挖掘**“防假零”语料完整性门禁**与稀有事件分层 IPW 盲审 / Krippendorff's α 校验。
  - **实证取证与论文 CI（05/07 卡 + `quality-checklist.md`）**：补入 **TOST 双单侧等价检验**（破除“$p>0.10$ 即无效应”误区）、非平衡面板日历年精确滞后、公告事件窗口污染/右删失核查、A 股题材聚集 **Kolari–Pynnönen + Corrado** 事件研究规范，以及交稿前自动化 CI 四连检；同步刷新 `github-repos-verified.md` 2026-12-14 上游复核状态（标注 `SNL-UCSB/paper-writing-skill` 已 404 下线）。
- 同步扩充素材仓库 `Emergence-assets/tools/`（全量脱敏、零私有路径依赖、克隆即用）：新增配置化论文 CI `check_numbers_ci.py`、CSV 直出 `AMJ/JFE/中文国标` 三线表 `table_gen.py`、双语学术文风自检 `prose_lint.py`、文本防假零 `corpus_integrity.py`、分层盲审抽样 `sampling.py`、信度审计 `reliability.py`、预分析计划模板 `TEMPLATE_pre_analysis_plan.md`，以及 4 套独立 R 现代计量模板（`equivalence_tost.R`、`sensitivity_oster.R`、`causal_did_suite.R`、`panel_and_event_study.R`）。

## 2026-11-26.1
- 新增按本流程 8 阶段＋00 协作底座拆分的**模块化科研工具库 `toolkit/`**（已脱敏去除全部本机路径与第三方版权原文，克隆即用）：包含总控导航 `toolkit/README.md`、9 张渐进折叠工具卡 `toolkit/stages/00`–`08`（涵盖 ClaimNov 查新、每条假设 1 页+ 六模块推演、打破年报词频 6 类新数据与 LLM 测量误差纠偏、交错/连续 DID 与 HonestDiD/内生性三件套、发布会原则反防御与遮住测试、去 AI 味与段长破壁、审稿盲排停手与答辩接招）、2 份方法精要速查卡 `toolkit/knowledge/`、60+ 经 GitHub API 实测核验的开源仓库总表 `toolkit/archives/github-repos-verified.md`，以及防冗余脚手架（单真相源 `registry/catalog.jsonl` + 零依赖校验/路由 CLI `scripts/toolkit_cli.py` + `INTAKE_PROTOCOL.md`）。
- 引入 `W2-MVP` 探索期沙盒邪修分级（保留早期跑通 MVP、探测信号的 6 条高敏技巧并强制标注转正进入发表稿的前置条件；CLI 支持 `--strict` 一键切为严格发表模式），并同步在 `Emergence-assets/skills/README.md` 扩充经实测核验的进阶非 PPT 开源 Skills 选配表。

## 2026-11-25.4
- 新增 `resources/quality-checklist.md`（软性 Control 自检清单）：整理导师历次组会与期刊审稿反复挑刺的 30 个检查点（C01–C30，覆盖选题数据、实证证据、假设结构、去 AI 腔、图表版面、交付答辩六大模块），按 🔴 红灯硬伤 / 🟡 黄灯软提醒分层，支持按学位或期刊目标档位一键自检、防漏检但不卡死进度，并接入 `AGENTS.md`、`README.md`、`workflow/00-principles.md` 与 `workflow/02-writing-to-defense.md`。

## 2026-11-25.3
- 将 `resources/lessons-and-priorities.md` 泛化为**学位论文 & 期刊论文通用版**：新增“先定目标档位（学位保过 / 期刊冲刺 / A·B 双轨并行）”对照表，补充期刊向的精益问题台账、就绪度天花板估算、替代解释矩阵与主张上限管理，使 P0–P3 优先级、8 个 AI 协作大坑及防返工节奏同时适配本硕学位论文与中文顶刊/SCI·SSCI 投稿。
- 同步泛化 `AGENTS.md` 目标说明、`README.md` 目录说明与 `resources/using-ai.md` 提示词 12、15，支持按用户声明的目标档位动态适配标准。

## 2026-11-25.2
- 新增 `resources/lessons-and-priorities.md`（过来人实战手册）：系统整理和 AI 协作写论文最容易踩的 8 个大坑（目标跑偏、转述与抽字幻觉、顺着凑显著与吹牛、单 AI 自审盲区、交接不清、改文坏数与排版失控、AI 不断加活、等长段与单句段 AI 腔）、背后的底层解法，以及做论文的四级优先级法则与 P0–P3 决策标准，并接入 `AGENTS.md` 与 `README.md`。
- 在 `resources/using-ai.md` 新增提示词 15（多 AI 外脑会诊的一页纸提问模板）和提示词 16（新窗口只读复核：只查数字/AI 腔/撞句、不擅自改稿）。

## 2026-11-25.1
- 补充 XX老师 10-27、11-12 后续指导与二次组会改稿要点（`resources/advisor-notes.md`）：假设展开写透与单主理论串联、正文做减法、单设“讨论”章、精简到 3–4 幅核心图与极简黑白框架图、学术表格规范与答辩备查。
- 强化实证与防坑纪律（`workflow/00-principles.md`、`route-A1-secondary-data.md`、`resources/data-sources.md`）：新增 A/B 分线保底（交稿版冻结与深化版并行）、先锁规格与止损（拒绝数据窥探）、统一清洗底表防跨表漂移、付费数据库四步样表核验与慎买网店现成 DID 数据包。
- 升级写作、审稿与答辩流程（`workflow/02-writing-to-defense.md`、`resources/using-ai.md`、`resources/faq.md`）：标杆范文拆解与防撞题查重、改文字锁死数字、外部 AI 审 PDF 先回源稿防抽字误报、深度去 AI 味（打破等长段落与单句成段）、新增提示词 11–14、补充高频答辩拷问与带电脑核查清单。
- 同步更新排版规范（`resources/school-format.md` 及 `Emergence-assets/word-tools/layout-rules.md`）：docx 显式写入 Windows 通用字体名、变量定义表纵向合并单元格、核心回归表完整汇报控制变量、删去“作者自行整理”与无意义计量单位行、目录两级引导对齐。

## 2026-10-27.1
- 三种存放方式：GitHub、本地文件夹、只用聊天。第一次对话时 AI 会问进度放在哪、下次怎么开始，并写进 PROGRESS.md。
- 不用 GitHub 的同学：求助时把 AI 写好的那段话连同 PROGRESS.md 文件发给 Charlie。
- 进度页底部新增“打开进度文件”（也可以把文件拖进页面），不用 GitHub 也能看进度页。
- 不用 GitHub 时点“发给 Charlie”：复制求助的话，同时下载进度文件，并提醒在微信里分两条发。

## 2026-10-26.3
- 步骤和完成标志改为参考骨架：AI 按题目和学生情况判断，可以合并、拆分、跳过、调整顺序。
- 求助只保留按钮：“发给 Charlie”复制的话里直接带上求助内容，网页不再显示求助卡片。
- 素材仓库 Emergence-assets：按路线、按步骤对照的 Skills，学校 LaTeX 模板，Word 排版规则和工具。

## 2026-10-26.2
- 文件和文件夹改成英文名：`PROGRESS.md`、`CHANGELOG.md`、`workflow/`、`resources/`。
- 进度网页只显示有内容的栏目；求助卡片只在真正求助时出现。
- AGENTS 新增“交接”一节：按需读文件、下次要带的文件、重要决定写进仓库、收到回复后关闭求助。

## 2026-10-26.1
- 第一版：四条路线（A1 二手数据实证、A2 问卷实证、B1 调查诊断与对策、B2 案例分析与对策），第 0–17 步从定题到答辩。
- 第一次对话由 AI 主动问名字、题目和老师的要求；没有题目先帮着定题。
- 进度网页：环形流程图，以及“接着做”“我卡住了”“发给 Charlie”三个按钮。
- 每次开始前，AI 先检查上游有没有新版本。
