# 开源活动记录

- 2026-12-23 [release-scope](https://github.com/lsszz2100/release-scope) 首次公开发布。Git暂存检查CLI、四语文档、6项测试通过。

[v0.1.0 版本](https://github.com/lsszz2100/release-scope/releases/tag/v0.1.0)、README 流程图及 JSON 示例和 GitHub 主题已添加。Product Hunt 与 Reddit 宣传草稿已准备，尚未发布。

- 2026-12-23 · [AutoLog](https://github.com/lsszz2100/autolog/commit/d4156b6bfc8cdab033d3784c9cd0cb110cda681b) — 修复了 `3) 준비물` 格式的小标题识别和重新编号问题。5 项 Python 测试通过，未测试 Windows 界面。

- 2026-12-23 · [release-scope v0.2.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.2.0) — 新增个人信息检查（身份号码、银行卡号、手机号、用户目录路径）以及 pipx 安装方式。12 项单元测试通过。

- 2026-12-23 · [release-scope v0.2.1](https://github.com/lsszz2100/release-scope/releases/tag/v0.2.1) — 修复了遇到全角数字时崩溃，以及漏检紧邻中日韩文字的号码的问题。15 项单元测试通过。

- 2026-12-23 · [skilltrigger v0.1.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.1.0) — Agent Skill 触发评估工具：用 Claude Code 运行带标签的查询，判定 Skill 工具调用并按查询输出 PASS/FAIL，零依赖。38 项测试通过，Python 3.9–3.13 的 CI 成功，示例 weekly-report 技能的 demo 运行 12/12 通过。已将个人主页展示（lsszz2100/lsszz2100）更新为 12 月的发布和当前星标数。

- 2026-12-24 · [Release Scope ](https://github.com/lsszz2100/release-scope/commit/b80077009f05b979005c261055d61a83d5b41d22) · 修正了空行后凭据的行号。 16 项测试通过 (LF, CRLF).

- 2026-12-24 · [release-scope](https://github.com/lsszz2100/release-scope/commit/c82e3bb1b594b15ca6f6746f8fb19dc871e3e952) — 通过随机输入测试发现并修复了漏检手机号之后银行卡号的问题，同时改进了超长行的扫描速度。20 项测试通过。

- 2026-12-24 · [skillweight v0.1.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.1.0) — Agent Skills 上下文重量检查器：按 Agent Skills 规范校验 SKILL.md 的 frontmatter，将启动元数据与正文 token 与预算比较，标出重叠的描述（词集合 Jaccard）和缺失的引用。无依赖，73 项测试通过，3 个示例 skill。提供英语、韩语、日语和中文文档。已添加 GitHub topics；Product Hunt、Reddit、Hacker News 发布草稿已准备（未发布）。

- 2026-12-24 · [VibeHacking](https://github.com/lsszz2100/VibeHacking/commit/077d9daf0def1836ad5ddf6600933c7ec5859837) — 修复了战争游戏中 630 道题的分类显示为“undefined”的问题，并在 README 中添加了直接试玩链接。已在浏览器中验证。

- 2026-12-25 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/cd624aa2034c4ef8b7eced8f05bc6530d39c3050) — 每条规则都从上次匹配的位置开始计算换行符。21 项测试全部通过。

- 2026-12-25 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/583daf55605d3be212ba1b995e4b1942f6e2f6f6) — 新增含 21 行人工标签的答案集评估器（nunchi.evaluate、python -m nunchi.run eval），补充 8 项测试（共 36 项），加入 Python 3.11–3.13 CI 与 CI 徽章，以及 README.ja.md、README.zh.md。存储记录得分：决定 21/21、资格 7/8（ev-007 一条与评审标签不一致）、拦截闸门 12/12、零调用沉默 12/12、引用 16/16。

- 2026-12-26 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/5e35c14628011795d2634c36352ae6c2b998de1d) — 检测 shell 的 `export` 后用引号括起的凭据赋值。22 项测试全部通过。

- 2026-12-26 · [kshorts-studio](https://github.com/lsszz2100/kshorts-studio/commit/b6ed4b4c1447fd9e19ee19cf004b6d71e10b4a57) — 项目库新增已预约、已发布状态筛选，时长筛选（30 秒以下、30～60 秒、60 秒以上），按状态计数与总时长汇总，以及当前列表的 CSV 导出（UTF-8、防表格公式注入）。新增 36 项测试（共 462 项全部通过）。在 Node 20 与 22 上加入 GitHub Actions CI（[ci.yml](https://github.com/lsszz2100/kshorts-studio/commit/9eb9d52b5a0b9172cb1ecfa6b611a20c682be746)），两个任务均通过，并补充 CI 徽章与完整日语、中文 README。

- 2026-12-27 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/a4fdd4b4c8e4b1662033976c3719a1d36abcc260) — 修复了 UTF-8 BOM 后首行凭据漏报的问题。全部 23 项测试通过。

- 2026-12-27 · [skillweight v0.2.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.2.0) ([提交](https://github.com/lsszz2100/skillweight/commit/5a77fefcc6bc87f1427f549cf3521de60fb25e4a)) — 新增基线快照与增长关卡：`--save-baseline FILE` 记录一次扫描，`--baseline FILE` 追加 `Baseline` 区块（启动元数据与正文 token 的前后值、新增或删除的技能、各技能变化、新增或已解决的发现；`--json` 中为 `baseline` 对象），`--max-growth N` 在启动元数据增长超过 N 个 token 时以退出码 1 失败。缺失或格式不符的基线文件退出码为 2。新增 23 项测试（共 96 项）在 Python 3.9–3.13 上通过，README 及韩语、日语、中文文档已更新。

- 2026-12-27 · [grok-builders-kit v0.4.0](https://github.com/lsszz2100/grok-builders-kit) ([提交](https://github.com/lsszz2100/grok-builders-kit/commit/9427cc34a8eee2773cb32ce74b45867643de9a61)) — 新增图像理解：`grok-kit ask --image PATH|URL --image-detail low|high|auto` 与 `Grok.ask(images=...)` 将本地文件转为 base64 数据 URL（JPEG、PNG、WebP、ICO，25 MiB 上限）放在 `input_text` 之前，MCP 工具 `grok_ask` 也接受同样参数。默认 base URL 改为 `https://api.grok.com/v1`（2026-12-17 起 Grok API 的新地址，`api.x.ai` 仍可通过 `--base-url` 使用），并支持在 `XAI_API_KEY` 未设置时读取 `GROK_API_KEY`。新增 30 项测试（共 145 项）并通过 ruff，Python 3.9–3.13 CI 通过，四语 README、架构文档与 `examples/07_vision.py` 已更新。

- 2026-12-28 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/72a58a65bdaac3adbe418c4ce11fd85b64cb69c7) — 截止日历导出：`GET /export.ics` 沿用仪表盘的决定、搜索、即将截止与排序筛选，为每个即将到来的截止日期生成一个全天 iCalendar 日程——跳过静默记录与过期截止日期，采用检测到的延期日期，并带提前一天提醒。单条记录用 `/d/<run_key>/calendar.ics`。支持 RFC 5545 转义与 75 字节折行。新增 10 项测试（共 67 项），Python 3.11–3.13 CI 通过，四种语言 README 已更新。

- 2026-12-28 · [skilltrigger v0.3.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.3.0) ([提交](https://github.com/lsszz2100/skilltrigger/commit/196b9ddbef1241b8428ad42852be9a13927f3b30)) — `--jobs N` 最多并行运行 N 条针对真实智能体的查询，报告顺序仍与查询文件一致（demo 智能体不变，JSON 记录 `jobs`，表头显示 `Jobs: N`）。新增 7 项测试（共 59 项，含证明并发执行的屏障测试），Python 3.9–3.13 CI 通过，四种语言 README、文档、CHANGELOG 与 ACTIVITY 已更新。

- 2026-12-28 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/435afd6e868a6da6ec395d104cd4de55c8eff9bf) — 修复了混用 CR、CRLF 和 LF 时的凭据漏报和行号错误。全部 24 项测试通过。

- 2026-12-29 · [Skillweight v0.3.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.3.0) ([提交](https://github.com/lsszz2100/skillweight/commit/6d45f0e59a615ad3579059967102c5b25b730a2d)) — 新增按需读取的引用文件 token 权重（`Refs` 列、JSON `reference_tokens`）、正文重复 `W055` 与未引用文件 `W056` 警告、`--ignore GLOB`。108 项测试，Python 3.9–3.13 CI。

- 2026-12-29 · [Release Scope v0.3.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.3.0) ([提交](https://github.com/lsszz2100/release-scope/commit/c9d4f2fd7d74bb58b6de03dda27c670826c64a65)) — 新增从末端提交的树检查提交范围（PR）的 `--range A..B`、检查 `HEAD` 全部跟踪文件的 `--all`、提交前钩子 `--install-hook`·`--uninstall-hook`、子目录下使用仓库相对路径。34 项测试。
- 2026-12-30 · [skilltrigger v0.4.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.4.0) ([提交](https://github.com/lsszz2100/skilltrigger/commit/652b4f26177750902eea6b59726327ccc6637cb3)) — CI 输出：`--md FILE` 写出 GitHub 风格 Markdown 报告（摘要、逐条查询表、漏触发与误触发、带 `--compare` 时还有相对基线的变化；`-` 则用报告代替表格输出到 stdout），`--badge FILE` 写出五档颜色的 shields.io endpoint JSON 徽章。新增 12 项测试（共 71 项），Python 3.9–3.13 CI 通过，四语言 README、文档与 CHANGELOG、ACTIVITY 更新。

- 2026-12-30 · [research-brief-kit v0.2.0](https://github.com/lsszz2100/research-brief-kit/releases/tag/v0.2.0) ([提交](https://github.com/lsszz2100/research-brief-kit/commit/46d753a34383f21a2c0b146a2c9f8a98b99c286f)) — 抽取前先筛选来源：`--max-per-domain N` 限制每个主机最多 N 条，`--exclude-domain LIST` 连同子域名一起排除，保留的来源从 [1] 重新编号；`--diff PREV.json` 与上一次清单比较，加入新增与消失来源一节以及清单的 `diff` 对象。新增 19 项测试（共 38 项），Python 3.11–3.12 CI 通过，四语言 README 更新。

- 2026-12-31 · [skillweight v0.4.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.4.0) ([提交](https://github.com/lsszz2100/skillweight/commit/6bde68f27642c89a1bfec0dd1fe0e5674360eef3)) — `--sarif FILE` 写出 GitHub 代码扫描用的 SARIF 2.1.0 日志：每条发现一条结果（`ruleId`、级别、消息、位于工作目录下时为相对路径的 `SKILL.md`），规则列表只含本次扫描出现的代码；`--sarif -` 以标准输出代替文本报告（不能与 `--json` 同用），`W060` 预算警告等扫描级发现不带位置报告。新增 9 项测试（共 117 项）；Python 3.9–3.13 CI 通过；README、四语言文档与 CHANGELOG 更新。

- 2026-12-31 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/b96cccca06e7a590073f9040d506e1bf060f60c2) — JSON 导出：`GET /export.json` 把仪表盘筛选、排序后的结果以结构化 JSON 返回（`exported_at`、`count`、`total`、当前 `filters`，以及每条记录的决定与韩文标签、资格、公告名、主办/主管/门户/URL、反映延期检测的截止日期、`days_left`、`next_action`、`approval_status`、已验证与总引用数、`llm_calls`、`reason`）。**JSON 내보내기** 链接保留当前筛选。新增 8 项测试（共 75 项）；Python 3.11–3.13 CI 通过；四语言 README 更新。

- 2026-12-31 · [Release Scope](https://github.com/lsszz2100/release-scope/blob/main/tests/test_release_scope.py) — 测试用临时仓库现已隔离 Git 全局配置，原先因钩子失败的 9 项测试均已通过。 31 项通过，3 项跳过.

- 2027-01-01 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/914160c2622426f0fdabec4bdd58c1e3f29bf546) — 修正了将 HEAD 全部跟踪路径误标为已更改路径的问题。 unittest ✅ 31 · ⏭ 3 (Hypothesis)

- 2027-01-01 · [skilltrigger v0.5.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.5.0) — `--suggest` 增加描述诊断：漏触发的查询列出描述从未写到的查询词和已共享的词，误触发的查询列出与描述共享的词，以及跨两条以上查询重复的词。同样内容进入 `--md` 小节和 JSON 报告的 `suggestions` 对象（提交 6bc451e）。84 项测试通过（新增 13 项），Python 3.9–3.13 CI 通过，更新四种语言的 README、CHANGELOG 与 ACTIVITY。

- 2027-01-02 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/3fbd3fe0b72377916f49f97353b09e459473f0e3) — 在子目录中运行时，默认检查仍覆盖整个仓库的暂存文件。路径相对于仓库根目录。 unittest ✅ 32 · ⏭ 3 (Hypothesis)

- 2027-01-02 · [Claude-architect-Certification · 练习测验](https://github.com/lsszz2100/Claude-architect-Certification/commit/ded2f7726ac841d06957ace53b677f3b4e03382a) — 由 Ch.26 Markdown 原文生成的 50 题互动测验网页应用：`docs/quiz.html`（单文件、离线）— 练习模式（即时评分·解析·复习章节链接）、考试模式（每题 2 分钟计时·标记复查·题目面板·统一评分·超时自动提交）、领域·题数·打乱设置、按 720 分合格线的领域正确率结果页、错题本与继续作答（localStorage）。`tools/build_quiz.py` 解析、校验并生成 `docs/quiz.html` 与 `docs/quiz-data.json`（`--check` 检查是否过期），21 项测试通过，README（韩·英）、TOC 与 Ch.26 页面已加链接。公开地址 https://lsszz2100.github.io/Claude-architect-Certification/quiz.html
