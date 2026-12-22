# ai-solution · SPEC.md（v0.2 两层信源定型版）

> 本文档为 `ai-solution` 的当前唯一真相源（Single Source of Truth）。

## 1. 目标与定位
聚焦 **AI / 技术 / 软硬件实操 / 工程方法论** 的具体难题，去一轮高信噪比社区检索大神已验证的成熟解法、现成开源方案与实操成功案例，核心解决两件事：
1. **防重复造轮子 / 防盲目折腾**：优先找到社区已经跑通的现成工具、绕过路径或同环境成功案例；
2. **破除对话 AI 时效差与单源盲从**：不凭旧记忆拍脑袋，也不因 S/A 尊卑或单一官方说法一言堂拍板。
*(不做泛生活、情感或宏观人生鸡汤问答。)*

## 2. 形态与触发边界
- **形态**：纯 Markdown 跨 Agent Skill（零代码脚本依赖、零 API Key，兼容 Antigravity / Claude Code / Codex / Cursor，复用宿主检索、`ego-browser` 与 Context7 MCP）。
- **触发**：显式主动触发（用户提及 `ai-solution` 或要求按该社区验真协议查大神解法时激活）；不拦截基础语法问答与纯闲聊。

## 3. 核心架构：两层信源 + 反教条思辨协议
1. **第一层 · 一轮讨论场（核心社区池 · 仅 7 个，取消 S/A 尊卑与抓取难度扣分）**：
   - `X (Twitter)`、`Reddit`、`Hacker News`、`GitHub`（开源查重 + Issues/Discussions 实测）、`Linux.do`、`V2EX`、`B站 / YouTube`（实机演示 + 评论区/弹幕核验当前是否有效）。
   - 复杂问题跨 **≥2 个**讨论场交叉取证，重点看高赞与评论区活人“亲测可用 / 已失效”反馈；有 `ego-browser` 时主动直达核验，无浏览器时禁拿普通搜索强拼 `site:` 防回退污染。
2. **第二层 · 二次到达点（不列为社区源，顺线索核验）**：
   - **Context7（落地必调工具）**：一旦锁定具体开源库或框架，保持调用 Context7 核验最新可用官方文档、安装命令与 API。
   - **顺藤摸瓜原文核验**：一线官方工程博客（Anthropic/OpenAI/Vercel 等）、官方文档、Hugging Face 模型卡/榜单、论文原文等，仅顺着一轮讨论线索按需直达核实细节。
3. **淘汰黑名单**：小红书、抖音、Stack Overflow、Indie Hackers / PH、CSDN / 百度经验 / SEO 内容农场与洗稿清单文。
4. **条件化轻量对齐与开放发现防盲区**：目标清晰时 0 轮直接开搜，存在明显语义分叉时最多 1–2 轮极简对齐；第一轮仅用痛点/场景词开放发现（禁止起手预设老方案名拼 `OR` 框死，禁止擅自给中性需求硬加 `AI` 限定词）。
5. **诚实反映收敛度（反双重教条）**：存在真实路线分歧或已知坑/失效边界时如实摊开讲清适用前提；现实高度收敛时直给清晰落地，不硬凑假分歧。

## 4. 产物结构
```text
projects/ai-solution/
├── SPEC.md                 # 当前规范（唯一真相源）
├── AGENTS.md               # 极简开发红线与全局实目录同步门禁
├── LOG.md                  # 迭代决策与 BadCase 复盘日志
├── RESEARCH.md             # 早期竞品切面调研
├── LICENSE                 # MIT 开源协议
├── README.md               # 英文主门面
├── README_zh.md            # 中文完整文档
├── skills/                 # 符合 skills.sh 标准的分发目录（与全局实目录 SHA256 一致）
│   └── ai-solution/
│       ├── SKILL.md        # 精简 3 步社区验真与决策协议
│       └── references/
│           └── sources.md  # 两层信源规范（7 核心讨论场 + 二次到达/Context7）
└── evals/
    ├── cases-v2.md         # 6 道 2026 大白话实战考题 + 三组控制变量 + D1–D4 断言
    ├── results-v2.md       # 三组对照（裸提问/加社区/ai-solution）正反双盲评测报告
    ├── blind-review-v2.md  # 人类金标准纯原文匿名盲评卷（Q1/Q4/Q6）
    └── (cases.md / source-eval.md / results.md / blind-review.md 为 v0.1 历史档案)
```
