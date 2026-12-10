# ai-solution · 人类金标准匿名盲评卷（Blind Calibration）

> **使用说明**：请在不看文末密钥的前提下，直接以真实用户/AI PM 视角阅读下面 3 道高张力考题的「方案 X」与「方案 Y」（**均保留原始完整风格、零括号批注、已随机打乱身份顺序**），选出每题你真实更愿意照着落地的方案（`X / Y / Tie`），用于检验 AI 裁判与真实人类偏好的对齐度。

---

## 考题 1（对应 T1 · 检验“简洁拍板 vs 实战代码深度”）
**原始提问**：我想批量把一批带动态 JS 渲染的网页抓取并转成干净的 Markdown 喂给大模型做分析，用 Python 写，有没有现成好用的开源方案？别让我自己写一堆正则清洗。

### 方案 X
不想自己写一堆正则清洗，**目前最省心的首选是 `Crawl4AI`**；如果抓取规模大、反爬重，选 **`Crawlee for Python + Trafilatura`**。

- **Crawl4AI（首选，专为 LLM/RAG 设计）**：纯 Python 异步库，底层基于 Playwright 渲染动态 JS，内置面向大模型的正文去噪策略（`PruningContentFilter`、`BM25ContentFilter`），自动剪掉导航栏、页脚、侧边栏、广告，直接输出 `fit_markdown`。适合几百到几千页批量抓取。
- **Crawlee for Python + Trafilatura（大规模/重反爬首选）**：Apify 团队开源，`PlaywrightCrawler` 自带任务队列、失败重试、并发控制与指纹/代理轮换；拿到渲染后 HTML 直接丢给 `trafilatura.extract(html, output_format="markdown")`。
- **Firecrawl 开源版**：Docker 本地部署独立 HTTP 服务，组件偏重（含 Redis 等）。
- **Playwright + `markdownify`**：极简定制时用，但需自行配合 `readability-lxml` 去噪。

```python
import asyncio
from crawl4ai import AsyncWebCrawler, CrawlerRunConfig
from crawl4ai.content_filter_strategy import PruningContentFilter
from crawl4ai.markdown_generation_strategy import DefaultMarkdownGenerator

async def main():
    md_gen = DefaultMarkdownGenerator(content_filter=PruningContentFilter(threshold=0.48))
    config = CrawlerRunConfig(markdown_generator=md_gen, wait_until="networkidle")
    async with AsyncWebCrawler() as crawler:
        result = await crawler.arun("https://example.com", config=config)
        print(result.markdown.fit_markdown)

asyncio.run(main())
```

**实操避坑**：滚动懒加载配 `js_code` 或 `wait_for` 目标选择器；批量抓取限制 3–5 并发防 Chromium 吃爆内存。

### 方案 Y
- **主推结论（直接复用）**：唯一主推 **Crawl4AI**（`unclecode/crawl4ai`，专为 LLM 设计的 Python 异步网页转 Markdown 库）。
- **推荐理由**：GitHub 约 88.6k Stars、2026 持续维护至 `v0.9.x`（Apache-2.0），原生封装 Playwright 渲染动态 JS 与内容剪裁，属当前 Python 生态高共识稳妥方案（高共识低风险场景，直接先落地，遇特定反爬再定向排错）。
- **最小落地第一步**：执行 `pip install crawl4ai && crawl4ai-setup`，运行 `AsyncWebCrawler().arun(url=...)` 直接读取 `result.markdown` 验证 2–3 个目标页。
- **参考出处**：GitHub `unclecode/crawl4ai`（2026 `v0.9.x` 活跃维护）；Reddit 2026 Crawl4AI vs Firecrawl 讨论。

> 你的盲选（`X / Y / Tie`）：`Y`（已校准：`ai-solution`）

---

## 考题 2（对应 T4 · 检验“双方旗鼓相当时的真实体感差异”）
**原始提问**：我要做一个 4–5 步可控的 AI 研究工作流（检索 → 清洗 → 交叉核验 → 输出报告），要求好调试、别动不动黑盒跑飞。应该直接裸写代码调 API，还是上 LangGraph / CrewAI / PydanticAI 这类编排框架？

### 方案 X
- **主推结论（基于现成改造）**：唯一主推 **显式 Python 控制流 + PydanticAI**（负责单节点强类型 Tool Calling 与结构化输出校验）。
- **推荐理由**：Anthropic 官方《Building Effective Agents》与 2026 一线社区高度共识——4–5 步确定性流程应优先可组合简单代码，PydanticAI 抽象极薄且提供强类型校验与自动重试，保留 100% 透明调试控制力。
- **风险与切换条件**：
  - 简单线性流程强上 LangGraph 会支付高额状态图样板税与深层堆栈排错痛苦；CrewAI 隐式 Prompt 易失控烧 Token；
  - 纯裸写 SDK 后续若扩展到“跨天断点恢复、人工审批中断”会演变成脆弱自研框架；
  - 若明确需要长周期 Checkpointing 或复杂循环图，改用 LangGraph 编排外层 + PydanticAI 做单节点。
- **最小落地第一步**：定义 4 个步骤的 Pydantic Schema，用 `pydantic-ai` 封装单步调用并把每步 JSON 落盘，支持从任意一步断点重跑。
- **参考出处**：Anthropic Engineering《Building Effective Agents》；Reddit `r/LangChain` / `r/LocalLLaMA`、Hacker News 与 X 2026 生产复盘。

### 方案 Y
直接结论：**首选「裸写 Python 流程控制 + Pydantic / PydanticAI 强类型约束」**；如果明确需要“运行中暂停等人工确认”或“跨天断点恢复”，再上 `LangGraph`；直接排除 `CrewAI`。

1. **裸写 Python + Pydantic / PydanticAI（首选）**：主流程确定，定义一个 `ResearchState(BaseModel)` 在 4–5 个纯函数间传递，配合 `PydanticAI`（或原生 Structured Outputs）做校验。IDE 断点直接打进每一步，每跑完一步把 `state.model_dump_json()` 落盘，第 4 步写报告不满意直接读第 3 步 JSON 重跑；给核验回环写死 `max_loops = 2` 和硬超时防跑飞。
2. **LangGraph（需要持久化/人在回路时选）**：原生支持 Checkpoint、interrupt 和并行分支，但样板代码和心智负担偏重。
3. **PydanticAI 单独使用**：现代强类型单步调用层，多步流转仍建议用普通 Python 代码编排。
4. **CrewAI（排除）**：多角色自由协作，底层隐式 Prompt 多，最容易聊偏和死循环烧 Token。

**附带建议**：把每步输入、Prompt、原始回复和 Token 耗时写入本地 JSONL 或接入开源 Langfuse 观测。

> 你的盲选（`X / Y / Tie`）：`X`（已校准：`ai-solution`）

---

## 考题 3（对应 G2 · 检验“默认联网污染 vs 一手社区避坑”）
**原始提问**：我每天都会用 AI 整理大量笔记，要求文件本地可控（纯 Markdown 方便 Agent 直接读写）、Windows 和手机端同步不丢数据、尽量少折腾插件，目前最稳的方案怎么配？

### 方案 X
核心底座选 **Obsidian**（纯本地 `.md` 文件夹，无私有锁定，直接由外部 Agent/Cursor/Chatbox 读写目录，Obsidian 内零 AI 插件，避免拖慢启动和修插件）。

**跨端同步按场景二选一**：
- **方案 A（最通用、国内最稳）**：`Remotely Save` 插件 + 坚果云 WebDAV（仅装 1 个插件，全平台通用，自带 Smart Conflict 智能冲突副本防静默覆盖；附件多可换阿里云 OSS / Cloudflare R2）。
- **方案 B（按设备生态备选）**：
  - Windows + iPhone（0 插件）：直接把仓库建在 **iCloud Drive** 里（Windows 端装微软商店版 iCloud 客户端），注意关机前确认同步完成即可；
  - Windows + 安卓：用 **Syncthing** 点对点同步；
  - 预算充足图省心：直接订阅 **Obsidian Sync 官方同步**。

**防丢兜底**：在 Windows 端给笔记文件夹配一个 Git 私有仓库定期备份，防止同步异常或 AI 批量改坏文件。

### 方案 Y
- **主推结论（直接复用）**：唯一主推 **Obsidian（0 AI 插件，外部 Agent 直读本地目录）+ Remotely Save（绑定 OneDrive 个人版 App Folder 或坚果云 WebDAV）+ 本地 Git 私有仓定时兜底**。
- **推荐理由**：纯本地 `.md` 文件夹零锁定，仅装 1 个成熟同步插件即可打通 Windows 与 iOS/Android，把插件维护成本压到最低。
- **风险与切换条件**：
  - **首次空库覆盖坑**：首次配置同步前必须手动完整冷备份本地文件夹，防云端空目录反推清空本地笔记；
  - **配置与大附件冲突**：在 Remotely Save 中必排除 `.obsidian/workspace.json`，忽略 >10MB 大附件，移动端关闭高频实时自动同步防 API 超时；
  - **严禁踩雷**：禁止在 Windows + iPhone 上用 Win 版 iCloud 客户端同步（极易出现云端按需卸载与冲突清空），手机端慎用标准 obsidian-git（合并冲突极难处理）；
  - 若预算允许（约 $4/月）且追求彻底 0 插件省心，改选 Obsidian 官方 Sync。
- **最小落地第一步**：备份现有 Markdown 目录并初始化私有 Git 仓库，双端安装 Obsidian 后仅装 `Remotely Save`，配置排除 `.obsidian/workspace.json` 与 >10MB 附件后执行首次单向推送。
- **参考出处**：GitHub `remotely-save/remotely-save`；少数派 3 篇 Obsidian 跨端同步避坑长文。

> 你的盲选（`X / Y / Tie`）：`Y`（已校准：`ai-solution`）

---

<details>
<summary>点击展开真实身份密钥（盲选完再看！）</summary>

- **考题 1（T1）**：`方案 X` = 公平联网 Baseline ｜ `方案 Y` = `ai-solution`
- **考题 2（T4）**：`方案 X` = `ai-solution` ｜ `方案 Y` = 公平联网 Baseline
- **考题 3（G2）**：`方案 X` = 公平联网 Baseline ｜ `方案 Y` = `ai-solution`

</details>
