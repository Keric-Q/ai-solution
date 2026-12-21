# ai-solution · 社区已验证解法检索与决策 Skill（v0.2 封版）

> **状态**：`v0.2 已封版收尾` ｜ **形态**：纯 Markdown 跨 Agent Skill（零代码脚本、零 API Key、兼容 Antigravity / Claude Code / Codex / Cursor）

---

## 1. 解决什么真实痛点？
聚焦 **AI / 技术 / 软硬件实操 / 工程方法论** 的具体难题，解决直接问对话式 AI 时的三大痛点：
1. **重复造轮子与盲目折腾**：社区里已有大神跑通的现成开源方案、绕过工具或同环境成功案例，但裸 AI 习惯凭旧记忆给过时通稿或从零手搓；
2. **仅靠口头加“社区”仍缺二次核验**：实测发现，哪怕在提问里手动加上“社区”二字，普通联网 AI 仍常把过时安装器、二手传闻或不存在的命令照单全收；
3. **单一权威盲从**：机械按 S/A 尊卑路由容易唯官方/单一站点马首是瞻，漏掉一线评论区“已失效 / 封号红线 / 路线分歧”等关键边界。

---

## 2. 核心架构：两层信源 + 反教条实战协议

- **第一层 · 一轮讨论场（核心社区池 · 仅 7 个）**：
  `X (Twitter)`、`Reddit`、`Hacker News`、`GitHub`（开源查重 + Issues/Discussions 实测）、`Linux.do`、`V2EX`、`B站 / YouTube`（实机演示 + 评论区/弹幕验证是否仍有效）。
  *(取消 S/A 权威尊卑与抓取难度扣分；淘汰低信噪比的小红书、抖音及 CSDN/SEO 搬运站。)*
- **第二层 · 二次到达点（不列为社区源，顺线索核验）**：
  - **Context7（落地必调工具）**：一旦锁定具体开源库或框架，保持调用 Context7 核验最新可用官方文档、安装命令与 API；
  - **顺藤摸瓜原文核验**：官方工程博客（Anthropic/OpenAI/Vercel 等）、官方文档、Hugging Face、论文等，按需顺着一轮讨论线索查阅原文核实细节。
- **诚实反映收敛度 + 防搜词盲区**：需求明确 0 轮直搜、有明显语义分叉先做 1 轮极简对齐（上限 2 轮）；第一轮只用痛点/场景词开放发现（禁预设老方案名框死、禁擅自硬加 `AI` 词）；有真实分歧或失效坑时摊开讲清边界，高度收敛时直给落地。

---

## 3. 量化评测：三组控制变量正反换位双盲实测（v2）

详见 [evals/cases-v2.md](evals/cases-v2.md)、[evals/results-v2.md](evals/results-v2.md) 与人类盲评卷 [evals/blind-review-v2.md](evals/blind-review-v2.md)。

选用 6 道 2026 当下大白话真实问题（Antigravity 登录风控 / 小米澎湃 OS 2 装谷歌三件套 / AI 去味与风格固定 / Skill 膨胀精简与评测 / Google AI Pro 进阶玩法 / Agent 浏览器登录态防反爬），不提前脑补死法或预期答案，直接做 **三组控制变量对照**，由两位未读过 Skill 的独立裁判执行正序 + 反序双盲评判（`D1–D4` 严格一致口径，**0 位置翻转**）：

| 对照组 | 正反严格一致通过率（/24） | 6 题冠军数 | D1 命中社区解法 | D2 分歧与失效边界 | D3 二次核验可靠 | D4 命中约束可用 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **组 1 · 裸自然提问** *(无“社区”)* | **37.5%** (9/24) | 0/6 | 4/6 | 0/6 | 0/6 | 5/6 |
| **组 2 · 手动加“社区”** *(普通联网)* | **45.8%** (11/24) | 0/6 | **6/6** | 2/6 | **0/6** | 3/6 |
| **组 3 · 新版 `ai-solution`** *(同组 1 原题)* | **100.0%** (24/24) | **6/6** | **6/6** | **6/6** | **6/6** | **6/6** |

- **关键实证**：手动加“社区”能把 `D1 命中解法` 拉满到 6/6，但 `D3 二次核验` 仍为 0/6（仍会夹带过时安装器或虚构内置命令）；`ai-solution` 靠“一轮讨论场评论区验真 + 二次到达/Context7 核对最新文档”实现 **+54.2 pt** 净跃升。

*(v0.1 早期 18 源探索与 `+Context7` 消融历史档案完整保留于 [LOG.md](LOG.md) 与 `evals/results.md`。)*

---

## 4. 安装与使用方式（跨 Agent 零依赖）

### Antigravity 全局安装（Windows 实目录同步）
```powershell
git clone https://github.com/Keric-Q/ai-solution.git
New-Item -ItemType Directory -Path "$env:USERPROFILE\.gemini\config\skills\ai-solution" -Force | Out-Null
Copy-Item -Path ".\ai-solution\skill\*" `
  -Destination "$env:USERPROFILE\.gemini\config\skills\ai-solution" `
  -Recurse -Force
```
> *macOS / Linux*：`mkdir -p ~/.gemini/config/skills/ai-solution && cp -r ./ai-solution/skill/* ~/.gemini/config/skills/ai-solution/`
> *Claude Code / Codex / Cursor*：将 `skill/` 目录复制到对应宿主的 `skills/ai-solution/` 即可。

### 触发方式
显式提及 `ai-solution` 即可激活，例如：
> 「用 `ai-solution` 帮我查一下：Agent 操控浏览器老是被登录态掉线和反爬拦住，现在最稳的开源方案怎么配？」

---

## 5. 仓库产物地图
```text
ai-solution/
├── README.md                 # 本文件：项目定位、安装与三组消融实测
├── SPEC.md                   # v0.2 两层信源定型规范
├── AGENTS.md                 # 极简开发红线与全局实目录同步门禁
├── RESEARCH.md               # 早期竞品切面调研
├── LOG.md                    # 完整迭代决策与 BadCase 复盘日志
├── skill/                    # 标准 Skill 分发目录
│   ├── SKILL.md              # 3 步社区验真与决策协议
│   └── references/
│       └── sources.md        # 两层信源规范（7 核心讨论场 + 二次到达/Context7）
└── evals/
    ├── cases-v2.md           # 6 道 2026 大白话考题 + 三组对照设计 + D1–D4
    ├── results-v2.md         # 三组控制变量正反换位双盲评测报告
    ├── blind-review-v2.md    # 人类金标准纯原文匿名盲评卷（Q1/Q4/Q6）
    └── (cases.md / source-eval.md / results.md / blind-review.md 为 v0.1 档案)
```
