# ai-solution · 分级信源路由表与质量过滤规范（v2）

> 供 `SKILL.md` 按需读取。基于 18 平台 10 分严苛重评（见 `evals/source-eval.md`）定型：优先近 **6–12 个月**一手实践，按 **S / A / B** 梯度路由，零脚本依赖。

---

## 1. 时效与防污染基线
- **时间窗口**：技术与 AI 领域默认优先检索 **近 6–12 个月**一手实践；经典长期项目须核查近 6–12 个月活跃度（Commit / Release / 社区反馈）。
- **防回退污染红线**：凡下表标注 `需 ego-browser` 的站点，若宿主未挂载浏览器工具则**直接跳过**、改查同领域 `Web Search` 可直达的高分站点；**严禁用普通搜索对登录墙站点做 `site:` 硬搜**（实测会触发引擎静默回退至 CSDN/营销站）。

---

## 2. S 级 · 核心硬基石（9–10 分 · 5 个，优先路由）

| 得分 | 信源 | 站点 / 工具 | 检索方式 | 擅长领域与提取重点 |
| :---: | :--- | :--- | :--- | :--- |
| **10** | **GitHub** | `github.com` | `Web Search` | 开源轮子查重、Star/近 6–12 月活跃度、License、高赞 Issues/Discussions |
| **9** | **Reddit** | `reddit.com` | `Web Search` | AI/Agent 生产选型、架构后悔复盘、独立开发（`r/LocalLLaMA`, `r/webdev`, `r/SaaS` 等） |
| **9** | **Context7** | MCP 文档工具 | `MCP`（宿主可用时） | 锁定具体库/框架后的最新官方文档、安装命令与 API 核验（杜绝旧帖误导） |
| **9** | **Hugging Face** | `huggingface.co` | `Web Search` | 开源 AI 模型、OCR/Embedding 基准榜单（如 OmniDocBench）与模型卡硬信号 |
| **9** | **一线官方工程博客** | `anthropic.com` / `vercel.com` 等 | `Web Search` | 前沿 Agent 架构范式与官方工程最佳实践（零噪声权威源） |

---

## 3. A 级 · 主力与专线源（7–8 分 · 8 个，按领域交叉印证）

| 得分 | 信源 | 站点 / 工具 | 检索方式 | 擅长领域与提取重点 |
| :---: | :--- | :--- | :--- | :--- |
| **8** | **Hacker News** | `news.ycombinator.com` | `Web Search` | 反营销一线工程反思、开源基准指针、商业/权重双协议预警 |
| **8** | **即刻** | `okjike.com` | `Web Search` | 国内 AI 产品经理、独立开发冷启动、出海支付风控与续费实战复盘 |
| **8** | **V2EX** | `v2ex.com` | `Web Search` | 国内开发者选型、出海收款/提现风控、国内直连部署与本土协作 |
| **8** | **少数派** | `sspai.com` | `Web Search` | 中文效率工具、跨端知识库同步与软硬件长期使用避坑长文 |
| **8** | **X (Twitter)** | `x.com` | `需 ego-browser`（已登录） | 小时级 AI 前沿工作流、开源作者与一线工程师最新实测（滤除引流营销号） |
| **8** | **知乎** | `zhihu.com` | `需 ego-browser`（已登录） | 站内直答聚合 + 高赞深度技术对比、国内生态与血泪复盘长文 |
| **8** | **B站 (Bilibili)** | `bilibili.com` | `需 ego-browser` | 中文硬核实机横评（带精确 `BV号`/播放量/日期）、部署懒人包与评论纠错 |
| **7** | **YouTube** | `youtube.com` | `Web Search` + `ego-browser` | 海外实机 Benchmark 横评与冷门工程实操坑（直出 `watch?v=`，滤培训/标题党） |

---

## 4. B 级 · 场景限定源（6 分 · 2 个，不进技术架构默认路由）

| 得分 | 信源 | 站点 / 工具 | 检索方式 | 限定触发场景与过滤注意 |
| :---: | :--- | :--- | :--- | :--- |
| **6** | **小红书** | `xiaohongshu.com` | `需 ego-browser`（已登录） | **仅限产品冷启动、零预算获客与通用消费/工具复盘**（严滤夸大标题党与软广） |
| **6** | **抖音** | `douyin.com` | `ego-browser` + 可选 `douyin-open-cli` | **仅限热点工具速览与本地化实操**；抓 `video_id` 后可用 CLI `video text` 抽口播 |

### 按领域快速组合路由（每次精选 2–3 个 S/A 源，必要时补 B 级）
- **AI / Agent / 模型与工具选型**：GitHub + Hugging Face / 一线工程博客 + Reddit / HN +（有浏览器加 **X / B站 / YouTube / 知乎**，落地必核 **Context7**）
- **软件架构 / 工程 / 国内出海开发**：GitHub + V2EX + 即刻 + Reddit +（有浏览器加 **知乎**，落地必核 **Context7**）
- **产品冷启动 / 增长 / 独立开发**：即刻 + Reddit +（有浏览器加 **小红书 [B] / X**）
- **效率工具 / 跨端软件 / 通用决策**：少数派 + Reddit + YouTube +（有浏览器加 **小红书 [B] / B站 / 抖音 [B]**）

---

## 5. 观察项与质量过滤

- **观察项（暂不路由）**：**Linux.do**（`6/10`，`S5=0`）——社区内容硬且帖子免登录可读，但站内 `/search` 锁邀请制登录且外部引擎 0 索引；待具备账号解锁站内搜索后晋升 A 级。
- **强制过滤 / 降权**：无实测依据的 `Top 10 Best X` 清单文、CSDN/百家号搬运帖、Stack Overflow 机翻镜像站、AI 洗稿营销号、无第三方印证的厂商软广，以及快迭代领域超 12 个月停更且非稳定完结项目。
- **条件化负面检索词**（仅触发 `SKILL.md` 步骤 3 时使用）：
  - 英文：`"<方案>" (issues OR gotchas OR limitations OR "migrated away from" OR alternatives)`
  - 中文：`"<方案>" (避坑 OR 踩坑 OR 缺点 OR 劝退 OR 替代)`
