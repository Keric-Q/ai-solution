# ai-solution · 产品决策与 BadCase 迭代日志

> 用于随手记录项目推进中的真实痛点、AI 翻车案例（BadCase）与优化动作，直接作为未来 AI PM 作品集与面试复盘素材。

## 2026-12-05 · 立项起点
- **发现的真问题**：遇到复杂设计或工程问题直接问 AI，AI 往往给出“看似合理但未经实战检验”的方案，或者直接从零硬写一套简陋实现（重复造轮子）。
- **最小验证观察**：引导 AI 先去高质量社区/论坛检索大神的实际讨论与成熟开源方案后，得到的结论质量显著提升。
- **产品假设**：将高质量信源与“先调研社区已验证解法、再综合决策”的工作流固化为 Skill/工具，能系统性拉高 AI 的方案可靠度。

---

## 2026-12-08 · 竞品调研与 MVP 范围拍板（/grill-me）
- **竞品结论**：调研了 `last30days-skill`（偏近 30 天热点情报）、`who-built-this-before-me`（偏立项查重）、`reuse-before-build`（偏代码函数复用）及 `Context7`/`Exa` MCP（偏底层检索管道）。结论：**不造底层搜索爬虫轮子，聚焦“分级信源路由 + 强制踩坑验真 + Take/Borrow/Build 决策简报 + 量化 Eval”**。
- **关键取舍**：
  1. 架构支持全领域，但 v0.1 主攻技术选型（70%）+ 通用/产品场景（30%），避免失焦；
  2. 坚决砍掉 Python 脚本与外部 API Key，做纯 Markdown 跨 Agent Skill，零门槛可用；
  3. 引入 8–10 题实战考卷与 4 维打分对比（裸 AI vs 挂载 Skill），作为作品集硬核证据。
- **产物落盘**：已生成 [SPEC.md](SPEC.md)、[AGENTS.md](AGENTS.md) 与 [RESEARCH.md](RESEARCH.md)。

---

## 2026-12-08 · 实施前 Plan 评审与 5 项产品理念升级
- **背景**：评审第一版实施计划时，发现若干过早教条化与信源预设失焦问题，开工前做关键纠偏。
- **关键产品决策**：
  1. **时效收紧至近 6–12 个月**：AI 与工程工具迭代极快，缩短默认检索时间窗口以提高建议新鲜度。
  2. **v0.1 改为显式主动触发**：避免早期自动触发误伤日常问答，待主流程稳定后再迭代双语/自动触发。
  3. **信源分层治理（项目灵魂）**：不盲目堆砌未验证的国外社区。Tier 1 核心白名单确立为 **GitHub / Reddit / X / Context7 / Linux.do / 知乎 / 小红书 / 抖音**；Hacker News、V2EX、Indie Hackers 等放入 Tier 2 待 Eval 筛选池，用实测数据决定去留；同时声明 `ego-browser` / 平台 Open CLI 为可选增强通道（零依赖、可优雅降级）。
  4. **条件化避坑（反教条）**：高共识、高成功率且场景匹配的方案直接推落地，不为了凑格式硬挖负面制造焦虑；仅在多方案难取舍或高风险/成熟度存疑时强制做负面避坑检索。
  5. **三选一单方案拍板**：`Take / Borrow / Build` 严格三选一，对外只给 1 个最推荐方案（内部检索仍做多源核验），拒绝把选择困难抛回给用户。
- **同步动作**：已回写 [SPEC.md](SPEC.md) 保持唯一真相源一致，开始按计划实现 Skill 与 Eval。

---

## 2026-12-08 · v0.1 首次落盘与 2 题抽测 BadCase 复盘
- **落盘产物**：完成 `skill/references/sources.md`（62 行）、`skill/SKILL.md`（64 行）、`evals/cases.md`（10 题主考卷 + Tier 2 筛选协议）。
- **抽测结果**：按协议实测 `T1`（高共识落地型：Python JS 网页转 Markdown → `Take` 拍板 `unclecode/crawl4ai`，跳过冗余负面直给落地）与 `T5`（高风险取舍型：复杂中文表格 PDF 解析 → `Take` 拍板 `opendatalab/MinerU`，触发负面检索挖出显存与 Windows 环境坑）。
- **发现的真实 BadCase**：在 `T5` 中文负面检索中，搜索引擎混入 CSDN/博客园旧帖，仍声称 MinerU 为 `AGPL-3.0`，但定向检索 GitHub 官方仓库发现其已转向基于 Apache 2.0 附加条款的 *MinerU Open Source License*。
- **根因定位**：中文二手教程普遍滞后且互相搬运旧信息，单靠中文关键词负面搜索易被过时事实误导。
- **修改动作**：在 `skill/SKILL.md` Step 2 新增「一手优先覆盖」规则——二手社区帖与近 6–12 个月官方仓库/Context7 冲突时，一律以官方一手源为准。

---

## 2026-12-09 · 收紧 Tier 1 至极简双核，全量社区纳入 Tier 2 用 Eval 筛选
- **纠偏与决策**：收紧信源准入门槛——Tier 1 核心白名单仅保留最硬的一手基石（**GitHub + Context7**）；将 Reddit、X、Linux.do、知乎、小红书、抖音等全部移入 Tier 2 待评估候选池，并补齐 6 个遗漏的高潜力站点（Hugging Face、B站、即刻、少数派、Stack Overflow、DeepWiki/一线官方工程博客），统一按分组 Eval 用真实数据决定谁能晋升 Tier 1。
- **同步动作**：已联动更新 [SPEC.md](SPEC.md)、[skill/references/sources.md](skill/references/sources.md)、[skill/SKILL.md](skill/SKILL.md) 与 [evals/cases.md](evals/cases.md)。

---

## 2026-12-09 · 完成 15 平台 Tier 2 信源筛选 Eval，发现「登录墙回退污染」现象
- **实测结果**：完整评估 15 个候选平台，详情见 [evals/source-eval.md](evals/source-eval.md)。
  - **高分胜出（6/6 分）**：Reddit、Hacker News、Hugging Face、一线官方工程博客、V2EX、即刻、少数派（普通搜索均可稳定直达一手内容且提供显著增量）。
  - **关键架构发现（登录墙回退污染）**：X、Linux.do、知乎、小红书、抖音、B站 在无登录 `search_web` 下本站命中全为 0，且强行 `site:` 检索会诱发搜索引擎静默回退到 CSDN 和营销站。这 6 站应单列为「增强通道专享源（仅挂载 `ego-browser` / Open CLI 时启用）」。
  - **建议淘汰**：Stack Overflow（3/6，偏局部报 bug）、Indie Hackers / PH（2/6，0 命中且与 Reddit/即刻高度重合）。

---

## 2026-12-09 · `ego-browser` + `douyin-open-cli` 补测 6 大登录态/视频平台
- **纠偏视角**：不因无登录搜索引擎进不去就提前把高价值社区降级单列，先用本机 `ego-browser` 和 `douyin-open-cli`（v1.0.12）实测真实水准。
- **补测结论**：
  - **全部达到 Tier 1 水准（5 个）**：**X**（21 小时前一手 Agent Loop 分享）、**知乎**（登录后直通，自带 17–20 篇站内引用的直答摘要与高赞血泪长文）、**B站**（5.5 万播 2026 OCR 横评与懒人包实操）、**小红书**（1–3 天前独立开发真实踩坑与冷启动）、**抖音**（直通抓出精确 `video_id` + 摘要）。
  - **`douyin-open-cli` 测评**：安装丝滑，但目前仅支持查自己作品/收藏及按 `video-id` 抽口播全文，**不支持全站关键词搜索与评论区**；最佳用法是 `ego-browser` 搜出 `video_id` 后交给 CLI 秒抽口播稿。
  - **暂留 Tier 2 观察（1 个）**：**Linux.do**（实测确认其公开标签页和具体帖子免登录可读，但站内 `/search` 强制跳登录且 Google/Bing `site:linux.do` 均 0 收录，无账号时无法按关键词定向找方案，待有账号解锁站内搜索后再晋升）。
- **最终拍板落盘**：确立 14 个平权 Tier 1 核心白名单（在「检索方式」列标明 `Web Search` / `MCP` / `需 ego-browser` / `ego-browser + douyin-open-cli`，无浏览器时直接跳过需浏览器站点防回退污染）；`Linux.do` 暂留 Tier 2；正式移除 Stack Overflow 与 Indie Hackers / Product Hunt。已同步更新 `sources.md`、`SKILL.md` 与 `SPEC.md`。

---

## 2026-12-09 · 本地挂载验证与 10 题完整 Eval 对比绿灯（附 T7 BadCase 反哺）
- **本地挂载**：通过 Directory Junction 将 `.agents/skills/ai-solution` 指向 `projects/ai-solution/skill`（零副本、单一真相源），YAML 与路径校验通过。
- **10 题量化对比**（详见 [evals/results.md](evals/results.md)）：
  - **裸 AI（干净隔离子会话）**：平均 **3.50 / 8.00**（总分 35/80）；
  - **挂载 `ai-solution`**：平均 **7.90 / 8.00**（总分 79/80），综合提升 **+125.7%**（剔除联网信源维度后纯决策净提升 **+68.6%**），0 个 Fatal BadCase，达绿灯标准。
- **本轮抓到的真实 BadCase（`T7`）**：在「1 天简历 Demo 托管」题上，Skill 仅检索英文 GitHub + Hugging Face Spaces，漏掉了裸 AI 提醒的“国内面试官直连可能打不开 HF Spaces → 优先魔搭创空间”本土网络约束。
- **复利修复**：已在 [skill/SKILL.md](skill/SKILL.md) Step 1 补入“中文提问涉及在线托管/外部服务时，默认将国内网络直连可用性列为隐含约束”。

---

## 2026-12-09 · 全局 Skill 挂载修复 & 专业反偏见 Eval v0.2 深度复盘
- **新会话无法识别 Skill 排错**：根因是父工作区无 `.git` 导致工作区向上发现失效，且本机其他生效 Skill 均挂在全局 `~/.gemini/config/skills/`。已将 `SKILL.md` frontmatter 改为单行 `description`，并挂载至全局 `skills/ai-solution`。
- **Dogfooding 反思 Eval v0.1 虚高**：用 `ai-solution` 检索 Anthropic《Demystifying evals for AI agents》、Hamel Husain 与 Reddit 实践后，定位 v0.1 四大偏见（无联网不公平对照、模板词耦合 Rubric、同模型自评与位置偏见、量表虚高）。
- **Eval v0.2 实测真相**（详见 [evals/results.md](evals/results.md)）：
  - 公平联网 Baseline 严格断言通过率 **32.0% (16/50)** vs `ai-solution` **86.0% (43/50)**；换位双盲 10 题 0 翻转。
  - **揪出两大真短板**：① **A4 可核验性仅 4/10 通过**（6 题把社区信源泛写成“V2EX 6 帖 / 少数派 3 篇长文 / Reddit 版块名”缺精确标题/URL/帖号，被严苛裁判一刀切为 `Fail/Unknown`）；② `T1 / T3 / T4` 过度精简导致漏掉用户原题中的并发参数、`freeze_support()`、`max_loops` 等局部深度。
  - 已生成纯原文零批注的 [evals/blind-review.md](evals/blind-review.md) 待用户亲自盲选校准。

---

## 2026-12-09 · 人类盲选 3/3 对齐、`@poteto` 瘦身审计与 v0.1 正式封版
- **人类盲选校准**：用户在不知身份前提下盲选 `T1 / T4 / G2` 结果为 `Y / X / Y`，对应 `ai-solution` **3 / 3（100%）** 与换位双盲裁判一致（并诚实记录“结构辨识度高”的风格效应备注）。
- **`@poteto` 瘦身审计与短板修复**：合并 [skill/SKILL.md](skill/SKILL.md) 重复红线与闸门，篇幅从 56 行精炼至 **43 行（-23%）**，同时硬补入「禁止泛化摘要引用、强制精确可定位锚点」与「最小落地第一步覆盖原题约束参数」两条铁律。
- **回归验证与封版**：对原 `A4 Fail` 题 `T3` 执行回归抽测，精准锚定 `r0x0r/pywebview` 与 `pyinstaller/pyinstaller` 并补齐 `freeze_support()`、禁用 UPX 与动态端口 `0`，验证瘦身后不掉分且 A4 缺陷修复；已更新项目与总仓 `README.md`，`ai-solution` v0.1 正式达 `SPEC.md` 全部绿灯验收标准。

---

## 2026-12-10 · 全量 18 信源 10 分严苛重评（纳入 YouTube）& `+Context7` 三阶消融实测
- **信源去虚高重评**（详见 [evals/source-eval.md](evals/source-eval.md)）：
  - 纠偏此前遗漏 YouTube 的思维盲区，双通道（Web Search + `ego-browser`）实测 YouTube，在 `G2` 挖出 Obsidian Sync 忽略 `.dotfiles` 与同步盘损坏本地 SQLite 向量库的新避坑点，实测 **7/10（A 级海外视频横评源）**；
  - 用 5 维 10 分严苛标尺重评全部 18 个历史/新增信息源，打破此前清一色 6/6 的假高潮，清晰拉开 **S 级（9–10 分，5 个）/ A 级（7–8 分，8 个含 YouTube）/ B 级专项（6 分，小红书、抖音）/ 观察（Linux.do 6/10，S5=0 卡在搜索权限）/ 淘汰（≤4 分，2 个）**。
- **`+Context7` 三阶消融实测（5 题 · 零批注正反换位双盲）**（详见 [evals/results.md](evals/results.md)）：
  - **关键事实纠偏**：真实调 Context7 拉取 MinerU 4.0 官方文档时，发现 `mineru>=4.0` 已改为 `Python >=3.11` 与 `mineru[full]` / `mineru-kit parse`，当场纠偏了此前被旧社区帖误导的 `Python 3.10` / `mineru[all]` 写法；
  - **三阶数据**：默认联网 **40% (10/25)** → 默认联网 + Context7 **64% (16/25, +24 pt)** → `ai-solution` v0.3 **88% (22/25, 再 +24 pt)**；零批注正反换位 0 翻转，最终 **`4 胜 / 1 平（T1 打平） / 0 负`**；
  - **产品定位实证**：用数据彻底划清边界——Context7 管「选定库后的最新 API（How）」，`ai-solution` 管「未知新轮子选型 + 官方文档不说的社区踩坑/风控/协议预警（What & Why not）」。
- **最终同步落盘**：用户确认 18 平台 10 分梯度重评方案，已正式更新 `skill/references/sources.md`（5 S + 8 A 含 YouTube + 2 B 场景限定）并同步对齐 `SKILL.md`、`SPEC.md`、项目及总仓 `README.md`（全局 Junction 实时生效）。
- **严肃一致性体检排错（2026-12-10 补录）**：体检发现全局 `~/.gemini/config/skills/ai-solution` 曾退化为普通静态旧目录（停留在 12-09 旧版），导致新会话未吃到最新 37 行 `SKILL.md` 与 S/A/B 路由表；后实测进一步确认 **Antigravity 扫描 `~/.gemini/config/skills/` 时不识别 Windows Junction**，最终改为**实目录复制同步 + SHA256 校验**，已同步纠偏 `AGENTS.md` 硬门禁与 `README.md` 安装命令，并对齐 `SPEC.md`、`cases.md` 与 `source-eval.md`。

---

## 2026-12-10 · 15 题扩库泛化复测（Eval A）+ 10 题大样本 `+Context7` 消融（Eval B）与面试讲稿沉淀
- **Eval A（信息源泛化复测）**：扩增 5 道全新跨领域盲区题（`T8` 全栈流式、`T9` 16GB 本地 Tool Calling、`T10` Agent 代码隔离、`G4` 笔记本购机、`G5` AI PM 作品集），跨 S/A/B 三梯队 7 组复测与原 10 分评级 **100% 吻合，零过拟合漂移**（B站 77.4 万播 `BV1tCxk6PE9R`、小红书 1695/735 赞求职帖精准印证场景限定价值）。
- **Eval B（10 题大样本 `+Context7` 零批注正反换位双盲）**：合并前后两批 10 题 / 50 项原子断言（0 翻转），强对照（默认联网 + Context7）严格通过率 **60.0% (30/50)** vs `ai-solution` **92.0% (46/50, +32.0 pt)**，最终 **`8 胜 / 2 平（T1 & T10 高共识已知工具题打平） / 0 负`**；新 5 题 A4 精确可核验通过率由 40% 跃升至 **80%**。
- **作品集复盘沉淀**：已在本机作品集总仓 `docs/ai-solution-interview-retro.md`（非公开目录）落盘 AI PM 面试 1 页纸复盘讲稿（含 STAR 简历句与高频追问弹药库）。

---

## 2026-12-21 · 定位收紧与两层信源重构（封版收尾）
- **遇到的问题 / BadCase**：
  1. v0.1 的 S/A 10 分评级掺杂了 AI 抓取效率（S5）与链接格式（S2）等工具视角指标，导致 X、Linux.do 被压低/踢出，且按 S/A 尊卑路由诱发单一信源盲从与教条拍板；
  2. 中途一度尝试泛化到“万物通用问答”并重跑开放题 Eval，但复盘发现泛生活/理财/职场观点题并非 `ai-solution` 的锋利定位，果断回退至 GitHub `a2ce7e6` 重新收口。
- **核心设计定案**：
  1. **定位精准收紧**：只聚焦 **AI / 技术 / 软硬件实操 / 工程方法论** 的具体难题，核心就是去高信噪比社区找大神已跑通的成熟解法、现成仓库与同环境成功案例（防重复造轮子 + 破除时效与单源盲从）。
  2. **两层信源架构（极简去冗余）**：
     - **第一层 · 一轮讨论场（仅留 7 个）**：X (Twitter)、Reddit、Hacker News、GitHub、Linux.do、V2EX、B站/YouTube；彻底删掉所有候补社区，淘汰低信噪比的小红书与抖音；
     - **第二层 · 二次到达点**：官方工程博客、官方文档、Hugging Face、论文等不再列为社区源，顺着一轮讨论线索按需核验；**Context7** 归入此层作为锁定代码库后的必调官方 API 核验工具。
  3. **三组控制变量实战验证（`cases-v2.md` / `results-v2.md`）**：摒弃提前脑补死法/预期锚点，用 6 道 2026 当下大白话新题做 **组 1 裸自然提问 vs 组 2 手动加“社区” vs 组 3 新版 `ai-solution`** 正反换位双盲评判（D1–D4，0 翻转）：
     - 组 1（裸提问）：**`9/24 (37.5%)`**（D2 分歧边界 0/6、D3 二次核验 0/6）；
     - 组 2（手动加“社区”）：**`11/24 (45.8%, +8.3 pt)`**（D1 命中解法升至 6/6，但 D3 二次核验仍为 0/6，暴露仅靠加词仍会照搬过时安装器与不存在的内置命令）；
     - 组 3（新版 `ai-solution`）：**`24/24 (100.0%, 相对加“社区”净增 +54.2 pt)`**，6 题正反排位 6/6 全胜，实证两层架构（评论区打假 + Context7 实查最新 API）的不可替代性。
  4. **全局同步绿灯**：已同步覆盖至 `~/.gemini/config/skills/ai-solution/` 并校验 `SKILL.md` 与 `references/sources.md` SHA256 一致，项目正式收尾。
- **人类复核抓出的真实 BadCase 与两轮盲测反哺（最终收口）**：
  - **BadCase 1（确认偏误漏掉 `ego-lite`）**：创作者复核 `Q6` 指出组 3 漏掉了 2026 爆火的开源人机协同浏览器 `citrolabs/ego-lite`（而两位 AI 裁判仍判 4/4 满分）。查脚本日志定位物理根因：组 3 起手直接用脑中已知老名字拼 `OR` 搜（`"patchright OR camoufox OR browser-use"`），把新物种挡在了门外。随后实测改为**纯痛点词开放发现**（一个工具名都不带），Linux.do 第 2 条与 X 前 4 条（833 赞横评）立刻自然浮出 `ego-lite` 及 `OpenCLI`、`Slipwing`、`BrowserOS` 等新路线。
  - **BadCase 2（语义分叉 + 擅自硬加 `AI` 词漏掉 `link-downloader`）**：创作者盲测「通过一个链接获取视频内容」，因原题存在“下原片文件 vs 转文字/给 AI 看”两层语义，且搜词擅自夹带 `AI` 限定词，漏掉了 1,885★ 的全能下载神器 `MoyerZhang-Claude/link-downloader`。
  - **最终反哺落盘至 `SKILL.md`**：新增 ① **条件化轻量对齐（0–1 轮，上限 2 轮）**——目标明确直接搜，有明显语义分叉先快速对齐；② **第一轮纯痛点词开放发现（禁预设老方案名 `OR` 框死）**；③ **禁擅自给中性需求硬塞 `AI` 限定词**。同步全局目录校验 SHA256 一致并推送至 GitHub。

---

## BadCase & 迭代记录模板（后续追加）
- **日期**：
- **遇到的问题 / BadCase**：
- **根因定位**：
- **修改动作与效果对比**：
