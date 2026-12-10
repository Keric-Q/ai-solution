# ai-solution · 社区已验证方案决策 Skill（v0.1）

> **状态**：`v0.1 已封版绿灯` ｜ **形态**：纯 Markdown 跨 Agent Skill（零代码脚本、零 API Key、兼容 Antigravity / Claude Code / Codex / Cursor）

---

## 1. 解决什么真实痛点？
直接问 AI 做技术选型或复杂方案决策时，存在三大高频翻车：
1. **凭旧记忆拍脑袋**：推荐过时库或已被社区淘汰的架构，甚至忽略近半年开源协议与支付风控变化；
2. **爱重复造轮子 + 甩锅多选**：动辄手搓复杂管道，或者一次性抛 3–4 个并列方案让用户自己挑；
3. **默认联网易遭 SEO 污染**：实测发现普通搜索常被 CSDN / 营销清单站污染，甚至反向把 AI 带进丢数据大雷（如误推 Windows 版 iCloud Drive 同步 Obsidian）。

**`ai-solution` 的定位**：不重复造底层爬虫/搜索引擎的轮子（见 [RESEARCH.md](RESEARCH.md) 竞品切面分析），而是把 **「近 6–12 个月实测高信噪比信源路由 + 反登录墙回退污染 + 条件化避坑（反教条）+ Take/Borrow/Build 三选一单方案拍板」** 固化为一套仅 **37 行** 的跨 Agent 标准决策协议。

---

## 2. 核心设计亮点（AI PM 产品取舍）

1. **18 平台 10 分严苛重评确立的 S/A/B 三级白名单**（见 [evals/source-eval.md](evals/source-eval.md)）
   - 先收紧基石仅留 `GitHub + Context7`，对其余平台分 A/B/C 三组实测并用 `ego-browser` + `douyin-open-cli` 补测登录态/视频平台，随后纠偏补入 **YouTube** 并以 5 维 10 分严苛标尺拉开真实梯度（**5 S 级硬基石 + 8 A 级主力含 YouTube + 2 B 级场景限定源**，打破清一色满分的虚高评价）；
   - **关键工程发现（登录墙回退污染）**：X、知乎、B站、小红书、抖音在纯 Web Search 下 0 直达且会诱发搜索引擎静默回退到 CSDN，但在 `ego-browser` 下全部达到可用水准。因此在 [sources.md](skill/references/sources.md) 中实现**按分值梯度分层 + 按通道路由防污染**（无浏览器时跳过需浏览器站点，绝不硬搜）。
2. **条件化避坑（反教条）**：高共识、近 6–12 个月高活跃且低切换成本的场景直奔落地，不为凑格式硬编负面；仅在多方案难取舍或高风险/成熟度存疑时强制执行负面检索。
3. **三选一唯一拍板**：内部交叉核验 2–3 个成熟解法，对外严格 `Take / Borrow / Build` 三选一并拍板 **1 个**唯一主推方案 + 覆盖原题硬约束的最小落地第一步。

---

## 3. 量化评测演进（主动推翻虚高自评 → 反偏见双盲实测）

详见 [evals/cases.md](evals/cases.md)、[evals/results.md](evals/results.md) 与 [evals/blind-review.md](evals/blind-review.md)：

- **v0.1 自我纠偏**：初版评测（无联网裸 AI vs 联网 Skill，主观 0–2 分自评）跑出 `3.50 → 7.90 (+125.7%)`，经 Dogfooding 自检定位四大偏见（对照组不公平、模板词耦合、自评/位置偏见、量表虚高），**主动推翻重测**。
- **v0.2 反偏见专业实测**（依据 Anthropic《Demystifying evals for AI agents》与 Hamel Husain 二元评测法）：
  - **公平对照组**：同模型开启默认联网搜索（Baseline） vs 挂载 `ai-solution`（Treatment）；
  - **严格一致口径**：10 题 × 正反换位双盲裁决（20 轮 / 100 项脱钩二元断言，换位一致 `Pass` 才计分）。

| 指标 | 公平联网 Baseline | 挂载 `ai-solution` | 变化 / 诊断 |
| :--- | :---: | :---: | :--- |
| **50 项原子断言严格通过率** | **32.0%** (16/50) | **86.0%** (43/50) | **+54.0 pt** |
| **A1 决策果断防造轮子** | 10% (1/10) | **100%** (10/10) | 彻底解决“多选甩锅” |
| **A3 风险判断恰当（反教条）** | 50% (5/10) | **100%** (10/10) | 精准拦截支付/封号/同步大雷 |
| **A4 信源精确可核验** | 0% (0/10) | **40%** (4/10) → *已定位修复* | 揪出“泛化摘要引用”短板并反哺修复 |
| **人类金标准盲选校准（3 题）** | 0 / 3 | **3 / 3（100%）** | 与换位双盲裁判完全一致 |

- **v0.3 `+Context7` 10 题大样本消融实测（回应“有了 Context7 还要不要 `ai-solution`？”）**：
  将考卷扩至 **15 题**（新增 5 道跨领域盲区题防过拟合，同步完成 18 信源新题泛化验证 **零漂移**），抽取 **10 道全领域代表题**（`T1/T2/T4/T5/G2` + `T8/T9/T10/G4/G5`），真实调用本机 Context7 MCP 增强对照组，执行 **100% 纯原文、零批注的正反换位双盲裁决（20 轮 / 100 项判定，0 次位置翻转）**：
  - **默认联网 + Context7（强对照）**：10 题严格通过率 **60.0%**（30/50；在 `T1 / T10` 两道高共识已知工具题上均直接追平为 `Tie`）
  - **`ai-solution`（37 行 + 15 源 S/A/B + Context7）**：10 题严格通过率 **92.0%**（46/50，**净 +32.0 pt**；新 5 题 A4 精确可核验通过率由 v0.2 的 40% 跃升至 **80%**；最终 **`8 胜 / 2 平 / 0 负`**）
  - **产品边界实证**：Context7 解决选定库后的最新 API（How）；`ai-solution` 在高风险选型、未知新轮子与非编程跨领域决策上拿下 **8/8 全胜**，而在高共识已知工具题上与强对照打平（`0 胜 2 平`），反向证明 v0.1 选择「显式主动触发」而非全量拦截的克制设计完全正确。

- **瘦身审计（`@poteto` 原则）**：[SKILL.md](skill/SKILL.md) 从初版 56 行历经两轮精炼至 **37 行（-34%）**，并在 `T3` 回归抽测与 v0.3 三阶消融中验证不掉分且修复了 `A4 Fail` 与局部深度遗漏。

---

## 4. 安装与使用方式（跨 Agent 零依赖）

### 方式 A：Antigravity 全局安装（推荐 · 实目录同步）
克隆本仓库后，将 `skill/` 复制到全局 Skills 目录（**Windows 实测请使用实目录而非 Junction**，避免新会话扫描跳过 ReparsePoint）：
```powershell
git clone https://github.com/Keric-Q/ai-solution.git
New-Item -ItemType Directory -Path "$env:USERPROFILE\.gemini\config\skills\ai-solution" -Force | Out-Null
Copy-Item -Path ".\ai-solution\skill\*" `
  -Destination "$env:USERPROFILE\.gemini\config\skills\ai-solution" `
  -Recurse -Force
```
> *macOS / Linux*：`mkdir -p ~/.gemini/config/skills/ai-solution && cp -r ./ai-solution/skill/* ~/.gemini/config/skills/ai-solution/`
> *注：若挂载到项目内 `.agents/skills/ai-solution`，需确保项目根目录已初始化 `.git` 以便工作区向上发现。*

### 方式 B：Claude Code / Codex / Cursor
将仓库内的 `skill/` 目录复制到对应宿主工具的 `skills/ai-solution/` 目录即可。

### 触发方式（v0.1 主动触发）
新开会话后，显式提及 `ai-solution` 即可激活，例如：
> 「用 `ai-solution` 帮我选一下：中文复杂表格 PDF 解析喂大模型，消费级显卡用哪个开源方案最稳？」

---

## 5. 仓库产物地图
```text
ai-solution/
├── README.md                 # 本文件：作品集门面与实测数据
├── SPEC.md                   # v0.1 唯一真相源规范
├── AGENTS.md                 # 极简开发红线与复利自验证规则
├── RESEARCH.md               # 竞品切面调研与 2026 Agent 工程共识
├── LOG.md                    # 产品决策演进与真实 BadCase 复盘日志
├── skill/                    # 可直接分发的标准 Skill 目录
│   ├── SKILL.md              # 37 行核心决策协议（已做瘦身审计）
│   └── references/
│       └── sources.md        # 15 个实测 S/A/B 分级信源路由与防污染规范
└── evals/                    # 完整可复核评测体系
    ├── cases.md              # v0.2 反偏见评测协议与 15 道实战考题
    ├── source-eval.md        # 18 平台 10 分重评 + 新 5 题泛化稳定性复测报告
    ├── results.md            # v0.2 双盲 + v0.3 (+Context7) 10 题大样本消融评测报告
    └── blind-review.md       # 人类金标准纯原文匿名盲评卷（3/3 校准）
```
