# ai-solution · 开工前调研报告（2026-12-07）

> 本报告回答开工前的两个核心问题：
> 1. 市面上有没有与 `ai-solution` 相似的项目？各自优缺点是什么？我们还有必要做吗？
> 2. 在 2026 年的 Agent 时代，新手如何规范搭建一个项目？（结合 GitHub / Reddit / HN / X 一手讨论）

---

## 一、竞品与相似项目调研：有没有必要重复造轮子？

市面上确实已经出现了高度相关的开源项目，但它们分散在 **3 个不同切面**，没有任何一个完整覆盖你的完整痛点。

### 1. 社区实时检索类（最接近“去社区看大神怎么解”）

| 项目 | 核心机制 | 优点 | 致命短板（点评） |
| :--- | :--- | :--- | :--- |
| **[`mvanhorn/last30days-skill`](https://github.com/mvanhorn/last30days-skill)**<br>（X / GitHub 爆火，支持 Claude Code / Codex / Antigravity） | 并行搜索过去 30 天内 Reddit、X、HN、YouTube、GitHub、arXiv 等十几个平台，用内置 Judge Agent 按点赞/互动度打分并输出带引用的简报 | 信源极广、自带互动热度过滤、跨 Agent 通用（`npx skills add`） | **定位是“近 30 天热点/舆情情报猎手”，不是“工程/产品已验证解法库”**。很多经典、经过实战检验的架构/方案/库并不在近 30 天热搜里；且输出偏“资讯摘要”，缺少“方案可行性对比 + 结合当前项目做取舍”的闭环。 |
| **Exa MCP / Tavily MCP** | 面向 Agent 的语义/全网搜索 API | 检索干净、无 SEO 垃圾、易集成 | **纯检索管道，无方法论与信源偏好**。AI 拿去搜还是经常偷懒搜一两句泛词，不会主动去比对 GitHub Star/Issue 踩坑记录、HN/Reddit 真实吐槽。 |

### 2. “防重复造轮子”类 Skill（最接近“别自己瞎写”）

| 项目 | 核心机制 | 优点 | 致命短板（点评） |
| :--- | :--- | :--- | :--- |
| **[`Ai-Eastern/reuse-before-build`](https://github.com/Ai-Eastern/reuse-before-build)** | 写代码前强制检查本地代码、标准库与依赖，按 **Take（直接用）/ Borrow（改造）/ Build（只写缺失部分）** 决策 | 决策模型非常清晰，能有效阻止 AI 重复造工具函数 | **只偏重代码库复用**，不覆盖“产品/架构方案级”的社区调研与踩坑验证。 |
| **[`iagochavarry/who-built-this-before-me`](https://github.com/iagochavarry/who-built-this-before-me)** | 当你说“我想做一个 X”时，自动搜 GitHub / npm / PyPI / 讨论区，查是否已有现成工具、有没有死掉的 repo 可 fork、前人为何失败 | 非常贴合“立项前防撞车/防重复造轮子” | **偏重“立项查重”**，缺少“已有成熟方案如何拆解落地到我当前问题”以及“个人信源/大神清单沉淀”。 |
| **[`ShanedevPro/dont-reinvent-the-wheel-skill`](https://github.com/ShanedevPro/dont-reinvent-the-wheel-skill)** | 纯 `SKILL.md` 提示词规范，要求 Agent 先找成熟开源库/官方 API 再写自定义代码 | 零依赖、即插即用 | **纯 Prompt 约束，缺乏硬性检索流程和评测验证**，模型一偷懒就会跳过或随便搜一条敷衍。 |

### 3. 文档与代码库理解类（最接近“不凭记忆瞎编”）

| 项目 | 核心机制 | 优点 | 致命短板（点评） |
| :--- | :--- | :--- | :--- |
| **Context7 MCP** | 实时拉取指定版本框架/库的官方文档 | 解决 API 幻觉与版本过时的行业标配 | 只管“已知某个库怎么用”，不管“遇到一个模糊问题应该选什么方案/什么库”。 |
| **DeepWiki** | 给公开 GitHub 仓库生成结构化 Wiki 与问答 | 读懂陌生开源项目极快 | 需要你先知道要看哪个仓库。 |

---

### 核心结论：要不要做 `ai-solution`？

**结论：不要做“大而全的全网爬虫搜索工具”（那是重复造 `last30days` / `Exa` 的轮子）；但非常值得做 `ai-solution`——定位成「方案决策与社区验真工作流（Solution Verification Skill + 评测集）」。**

你的差异化切入点（同时也是极佳的 AI PM 作品集叙事）：
1. **站在巨人肩膀上组合，而不是造底层搜索引擎**：底层直接复用已有搜索能力（Web Search / GitHub / Reddit / HN / X / Context7），把精力放在**“决策协议 + 信源分级 + 踩坑验真 + 效果可评测”**。
2. **解决现有工具没打通的最后一公里**：
   - `last30days` 只管“最近 30 天热点”；
   - `who-built-this-before-me` 只管“立项查重”；
   - `dont-reinvent-the-wheel` 只是口头叮嘱。
   - 真正缺的是一个**面向“复杂问题求解”的结构化验真协议**：强制 AI 先拆解问题 → 去分级高信噪比社区（GitHub 高星/Issue 踩坑、HN/Reddit 实战帖、X 一线实践者、中文 V2EX）找 **2–3 个已被实战验证的解法** → 对比优劣与避坑点 → 结合用户约束给出**最小可行方案（Take / Borrow / Build）**，并附带真实证据链接。
3. **AI PM 作品集核心杀手锏（加分项）**：加上 **Eval 对比评测**（拿 10–15 个真实棘手问题，对比“裸 AI 回答” vs “挂载 `ai-solution` 后回答”在可行性、踩坑预判、代码简洁度上的量化提升），这在 AI PM 面试里比纯写一个脚本硬核十倍。

---

## 二、Agent 时代如何规范搭建一个项目？（2026 最新社区共识，含 X 一手讨论）

综合 **X（Twitter）**（Lauren `@poteto` 2026-12-04 两万赞热帖、Boris Cherny、Andrej Karpathy、Matt Pocock 等）、**GitHub**（`spec-kit`、`openspec`、`superpowers`）、**Reddit / HN** 的最新实战，2026 年的共识已经经历了两代演进：
- **2025 上半场**：从“盲目 Vibe Coding”进化到 **Spec-Driven Development（先写 Spec 再写代码）+ `AGENTS.md` / `CLAUDE.md`**。
- **2026 下半场（最新演进，X 上 2026-12 热议）**：反思“Markdown 文档膨胀”，强调**“能用代码/类型/Linter/测试硬约束的，绝不写成散文规则；文档越短越好，且必须用真实任务验证它真的有效”**。

### 1. X（Twitter）一手代表观点摘录
- **Lauren (`@poteto`, 2026-12-03/04, 2万+赞)**：代码库里大部分非结构化文本（冗长的 `AGENTS.md`、rules、架构文档）其实是负担，实测甚至会损害模型表现；应该把约束尽可能转化为**可执行代码、强类型、Linter 和自动化测试**，只保留被实证有效的极简文字。
- **Karpathy Coding Rules（衍生单文件 `CLAUDE.md` 在 GitHub 破 192k Star）**：LLM 写代码有固定坏毛病——过度工程、无视现有代码模式、乱加没要求的依赖。必须用简洁的负向约束压住它（先陈述假设、写最小可行代码、遇到过度复杂主动反驳）。
- **Boris Cherny（Claude Code 作者）**：
  1. 复杂任务必先走 **Plan Mode**，对齐蓝图再一次性落地；
  2. **纠错复利循环**：每次 AI 犯错，立刻让它更新 `AGENTS.md` / `CLAUDE.md`（或加一条测试/Lint），确保不犯第二次；
  3. **自验证闭环**：必须给 AI 一条能自己跑的验证命令（单测 / Lint / 类型检查），让它自己修到全绿再汇报。
- **Matt Pocock**：动工前先让 Agent **反向采访你（Grilling Session）**，把模糊需求、边界条件全拷打清楚并落成精简 Spec，再开一个**干净的新会话**去实现（避免上下文污染）。

### 2. 主流开源规范框架速览（新手别全上，按需选）
- **GitHub `spec-kit` / `OpenSpec`**：管 **What（做什么）**，把需求变更写成结构化 Spec。
- **`Superpowers`（Jesse Vincent）**：管 **How（怎么写）**，强制头脑风暴、TDD、Git Worktree 隔离。
- **`BMAD-METHOD`**：模拟整个企业研发团队的多 Agent 敏捷框架（**新手和个人 MVP 千万别用，太重**）。

### 3. 给新手的「Agent 时代最小规范项目骨架」（直接套用）

个人项目/作品集 MVP **千万不要过度设计**，保持下面这个轻量、高信噪比的骨架就是 2026 年最标准的做法：

```text
projects/ai-solution/
├── README.md           # 给人类看：解决什么痛点、怎么用、效果对比（作品集门面）
├── AGENTS.md           # 给 AI 看（严格 < 80 行）：技术栈、精确运行/测试命令、目录边界、红线禁区
├── SPEC.md             # 当前阶段唯一真相源：目标、核心流程、明确不做什么（Out of Scope）、验收标准
├── LOG.md              # 决策与 BadCase 复盘（防 AI 反复推翻旧决策，也是面试素材）
├── src/                # 核心源码 / Skill 文件（如 SKILL.md + 脚本）
└── evals/              # 测试集与效果对比（硬验证闭环：输入案例 + 验收断言/评分表）
```

### 4. 新手落地 4 条铁律
1. **先访谈定 `SPEC.md`，再写一行代码**：明确“第一期做什么、坚决砍掉什么、怎么算验收通过”。
2. **`AGENTS.md` 短而硬，绝不写废话**：只放精确命令（如 `uv run pytest`）、技术栈版本和硬红线；能靠 `ruff` / `pytest` / 类型检查拦住的，不靠嘴说。
3. **每完成一个阶段，开新会话 + 跑验证命令**：防止上下文膨胀导致 AI 失忆或漂移。
4. **把踩坑变成规则或测试**：每次 AI 翻车，记录进 `LOG.md`，然后把教训固化成一条测试或 `AGENTS.md` 里的一行红线。
