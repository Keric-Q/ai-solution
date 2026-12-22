# ai-solution · 社区已验证解法检索与决策 Skill（v0.2）

**零依赖跨 Agent Skill：聚焦 AI / 技术 / 软硬件实操 / 工程方法论难题，拒绝凭旧记忆拍脑袋、重复造轮子与单一信源盲从。**

[English](README.md) | [简体中文](README_zh.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Standard-Agent%20Skills-111827.svg)](skills/ai-solution/SKILL.md)
[![3-Arm Blind Eval](https://img.shields.io/badge/3--Arm%20Blind%20Eval-24%2F24%20(100%25)-16a34a.svg)](evals/results-v2.md)

---

## 1. 解决什么真实痛点？
1. **重复造轮子与过时通稿**：社区里已有大神跑通的现成开源方案、绕过工具或同环境成功案例，但裸 AI 习惯凭旧记忆给过时教程或从零手搓；
2. **仅靠口头加“社区”仍缺二次核验**：实测表明，哪怕在提问里手动加上“社区”二字，普通联网 AI 的二次核验通过率仍为 `0/6`（照搬过时安装器、虚构不存在的内置命令、混写旧版废弃 API）；
3. **单一权威盲从与搜词确认偏误**：按 S/A 尊卑路由容易一言堂拍板；起手拿脑中老方案名拼 `OR` 搜索，则会直接漏掉社区刚爆火的高效新物种。

---

## 2. 快速安装与使用（跨 Agent 零依赖）

### 方式 A：一行命令安装（`skills.sh` 标准）
兼容 Claude Code、Codex、Cursor、GitHub Copilot 等主流 Agent：
```bash
npx skills add Keric-Q/ai-solution
```

### 方式 B：Antigravity 全局安装（Windows 实目录同步）
> Windows 实测请复制为实目录，勿用 Junction，避免新会话扫描跳过。

```powershell
git clone https://github.com/Keric-Q/ai-solution.git
New-Item -ItemType Directory -Path "$env:USERPROFILE\.gemini\config\skills\ai-solution" -Force | Out-Null
Copy-Item -Path ".\ai-solution\skills\ai-solution\*" `
  -Destination "$env:USERPROFILE\.gemini\config\skills\ai-solution" `
  -Recurse -Force
```

<details>
<summary>macOS / Linux 安装命令</summary>

```bash
git clone https://github.com/Keric-Q/ai-solution.git
mkdir -p ~/.gemini/config/skills/ai-solution
cp -r ./ai-solution/skills/ai-solution/* ~/.gemini/config/skills/ai-solution/
```

</details>

### 触发方式（显式主动触发）
```text
用 ai-solution 帮我查一下：Agent 操控浏览器老是被登录态掉线和反爬拦住，现在最稳的开源方案和做法是什么？
```

---

## 3. 核心架构：两层信源 + 开放发现防盲区

- **条件化轻量对齐（0–1 轮，上限 2 轮）**：目标明确直接开搜；存在明显语义分叉（如“下原片”还是“转文字给 AI 看”）或关键前提缺失时，先 1 轮极简对齐。
- **第一层 · 一轮讨论场（仅 7 个核心社区）**：
  `X (Twitter)`、`Reddit`、`Hacker News`、`GitHub`（开源查重 + Issues/Discussions 实测）、`Linux.do`、`V2EX`、`B站 / YouTube`（实机演示 + 评论区/弹幕验证当前是否有效）。
  - **第一枪纯痛点词开放发现**：禁止起手拿已知老方案名拼 `OR` 框死搜索，也不擅自给中性需求硬塞 `AI` 限定词；
  - 淘汰低信噪比的小红书、抖音、Stack Overflow、IH/PH 与 CSDN/SEO 搬运站。
- **第二层 · 二次到达点（顺线索核验 + Context7 必调）**：
  - 官方工程博客（Anthropic/OpenAI/Vercel 等）、官方文档、Hugging Face、论文等不再单列社区源，顺着一轮讨论线索按需直达原文核实；
  - **Context7**：锁定具体开源库/框架后，优先调用核验最新可用命令、API 与破坏性变更。
- **诚实反映收敛度**：有真实路线分歧或失效坑时摊开讲清边界；高度收敛时直给落地，不硬凑假分歧。

---

## 4. 三组控制变量正反换位双盲实测

详见 [evals/cases-v2.md](evals/cases-v2.md)、[evals/results-v2.md](evals/results-v2.md) 与人类匿名盲评卷 [evals/blind-review-v2.md](evals/blind-review-v2.md)。

选用 6 道 2026 当下大白话真实问题，不提前脑补死法或预期锚点，执行 **三组控制变量对照**，由两位未读过 Skill 的独立裁判完成正反换位双盲评判（`D1–D4` 严格一致口径，**0 位置翻转、0 Fatal Gate**）：

| 对照组 | 正反严格一致通过率（/24） | 6 题冠军数 | D1 命中社区解法 | D2 分歧与失效边界 | D3 二次核验可靠 | D4 命中约束可用 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **组 1 · 裸自然提问** *(无“社区”)* | **37.5%** (9/24) | 0/6 | 4/6 | 0/6 | 0/6 | 5/6 |
| **组 2 · 手动加“社区”** *(普通联网)* | **45.8%** (11/24) | 0/6 | **6/6** | 2/6 | **0/6** | 3/6 |
| **组 3 · 新版 `ai-solution`** *(同组 1 原题)* | **100.0%** (24/24) | **6/6** | **6/6** | **6/6** | **6/6** | **6/6** |

> **诚实复盘（人类复核抓出 AI 裁判盲区，见 [LOG.md](LOG.md)）**：即便 AI 双盲裁判打出 `24/24`，创作者人工复核 Q6 仍抓出因搜词预设老方案名导致漏召回 `citrolabs/ego-lite` 的真实 BadCase；据此反哺升级了「第一枪纯痛点词开放发现 + 条件化轻量对齐」机制。

---

## 5. 仓库产物地图
```text
ai-solution/
├── LICENSE                         # MIT 开源协议
├── README.md                       # 英文主门面
├── README_zh.md                    # 中文完整文档（本文件）
├── SPEC.md                         # v0.2 两层信源定型规范
├── AGENTS.md                       # 极简开发红线与全局实目录同步门禁
├── RESEARCH.md                     # 早期竞品切面调研
├── LOG.md                          # 完整迭代决策与 BadCase 复盘日志
├── skills/
│   └── ai-solution/                # 标准 skills.sh 分发目录
│       ├── SKILL.md                # 3 步社区验真与决策协议
│       └── references/
│           └── sources.md          # 两层信源规范（7 核心讨论场 + 二次到达/Context7）
└── evals/
    ├── cases-v2.md                 # 6 道 2026 大白话考题 + 三组对照 + D1–D4
    ├── results-v2.md               # 三组控制变量正反换位双盲评测报告
    ├── blind-review-v2.md          # 人类金标准纯原文匿名盲评卷（Q1/Q4/Q6）
    └── (v0.1 历史档案)             # 早期 18 源与 +Context7 消融记录
```

---

## License

[MIT](LICENSE) © 2026 Keric-Q
