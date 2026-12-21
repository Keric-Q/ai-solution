# ai-solution · 三组对照人类匿名盲评卷（v2）

> 抽取 3 道代表题（**Q1 Antigravity 登录风控 / Q4 Skill 膨胀精简与评判 / Q6 Agent 浏览器登录态与反爬**），每题提供 3 份匿名原文（`A / B / C`，顺序已打乱，分别对应：裸自然提问、手动加“社区”、新版 `ai-solution`）。
> 可按真实体感填写排序，发我即可开箱核对密钥。

---

## Q1 · Google Antigravity 登录卡验证或地区限制的近期解法

### 候选回复 A

Google Antigravity 登录卡在验证、提示地区限制（`not currently available in your location`）或账号不符（`not eligible`），根源通常是 **Google 账号协议归属地、当前网络出口 IP、本地客户端流量接管方式** 三者不一致，或者本地 OAuth 授权缓存卡死了。按下面四步逐一排查，基本都能跑通：

### 1. 先对齐账号归属地（最核心）
Antigravity 不仅校验当前 IP（支持美、日等地区，**香港、澳门不支持**），还会强校验 Google 账号底层的服务条款地区（ToS Country）和付款资料地区：
- **检查归属地**：登录账号后打开 [Google 服务条款](https://policies.google.com/terms) 查看页面显示的国家/地区，再打开 `pay.google.com` → **Settings** 检查 **Country/Region**，如果名下有中国大陆、香港等不支持地区的旧付款资料，先把闲置资料关掉。
- **申请改区或直接换号**：如果账号归属地不对，去官方 [Country Association Form](https://policies.google.com/country-association-form) 提交转区申请，理由选 `Other reason`，简述需要使用 Gemini / Antigravity 等开发者工具。注意转区一般要等几小时到几天且一年有次数限制；急用的话直接换一个原生美区/日区的**个人 `@gmail.com` 账号**更省事（Google Workspace / 企业账号容易触发管理员资格限制）。

### 2. 代理必须开 TUN / Service 全局模式，避免分流
Antigravity 客户端在本地做底层令牌交换时，很多请求不走系统浏览器的 HTTP 代理，如果浏览器走代理、桌面客户端/终端走直连（split-routing），会直接被 Google 风控拦截或卡死在 `Setting Up Your Account`：
- 在 Clash / Mihomo / v2rayN 等工具里开启 **TUN 模式**（虚拟网卡）或 **Service 模式**，确保浏览器与客户端共享同一个支持地区的出口 IP。
- 尽量避开被严重标记的机房 IP，容易反复弹高级验证或直接 403。

### 3. 卡在二次验证 / 国内手机号发不出海外验证短信
如果提示 `Further action is required` 或要求扫码向海外短号发短信（`+86` 号码通常发不出去）：
- 保持客户端停在验证界面别关，在电脑或手机浏览器手动打开 [g.co/verifyaccount](https://g.co/verifyaccount)，登录同一账号并直接批准本次设备登录，切回客户端后一般会自动刷新通过。
- 后续建议把账号 2FA 从短信验证换成验证器 App（如 Google Authenticator），减少验证码卡死的概率。

### 4. 浏览器授权成功但客户端一直转圈（`Waiting for login...`）
这通常是本地回环回调（`127.0.0.1`）被拦或旧 OAuth token 损坏导致的：
1. 确认系统防火墙或安全软件没有拦截本地回环端口。
2. 打开 [Google 第三方连接页面](https://myaccount.google.com/connections)，找到 **Google Antigravity**（或 Google Cloud Code）并撤销访问权限。
3. 彻底退出客户端，删掉本地配置与缓存目录：
   - **Windows**：`%APPDATA%\Antigravity` 和 `%USERPROFILE%\.gemini`
   - **macOS**：`~/.gemini` 和 `~/Library/Application Support/Antigravity`
   - **Linux**：`~/.gemini` 和 `~/.config/Antigravity`
4. 打开浏览器**无痕模式**，只登录那一个目标个人账号；重新启动 Antigravity，按 `Ctrl+Shift+P`（Mac 为 `Cmd+Shift+P`）执行 `Antigravity: Reset Onboarding`，全程保持 TUN 模式完成登录即可。

---

### 候选回复 B

从 GitHub、Reddit、Linux.Do 及开发者博客的大量实测反馈来看，Google Antigravity 登录卡在验证、无限转圈（`Setting Up Your Account`）或弹出地区限制（`Your current account is not eligible` / `403`），本质上是 **“Google 账号底层归属地校验” + “网络出口不一致” + “本地 OAuth 回调被拦”** 三重因素叠加导致的。按社区实测通过率从高到低，建议依次排查：

### 1. 先查并修正 Google 账号“底层协议归属地”（解决地区限制的根源）
很多用户以为挂上美区/日区节点就行，但社区实测证实：**Antigravity 校验的是 Google 账号底层的协议所属国家/地区（Country Association）和付款档案，而不只是当前 IP**——哪怕开通了 Google One AI 会员，只要底层归属地在中国大陆或中国香港，照样会报 `not eligible` 或 `403`。

1. **查看当前账号归属地**：登录账号后访问 `https://policies.google.com/terms`，看页面标题下方显示的国家/地区版本。如果显示 China 或 Hong Kong，必须处理。
2. **提交官方转区表单**：访问 `https://policies.google.com/country-association-form`，目标地区选支持区（如 `United States`），理由填写开发/测试需使用美区开发者工具及早期预览功能（如 Google Antigravity / Gemini）。社区反馈一般 **30 分钟到数小时** 会收到审核通过邮件。
3. **清理冲突的付款档案与基础资料**：
   - 前往 `https://pay.google.com/` → **Settings**，关闭或删除不支持地区的旧付款资料，只保留支持地区（如美区）。
   - 检查账号生日，确保已设置且年满 **18 周岁**（未设置生日或未成年标记会直接触发地区合规拦截）。
   - 确认使用的是**个人账号（`@gmail.com`）**，组织管理的 Google Workspace 企业/教育账号常因未配置管理员配额而被拒。
4. **最快替代路径**：若不想等老号转区，直接在干净的美区网络环境下新注册一个纯个人 Google 账号，社区实测通常可直接通过资格校验。

### 2. 解决网络与 IP 不一致（IP Mismatch）
Antigravity 桌面端后台的 `language_server` 进程往往不走普通浏览器的系统 HTTP/SOCKS5 代理，导致“浏览器是美区 IP、后台进程漏出本地 IP”而被拦截或卡死：
- **开启代理的 TUN 模式（虚拟网卡）**：强制接管全部系统级流量，确保浏览器与后台 `language_server` 出口一致。
- **切干净节点、避开香港和廉价机房 IP**：切到低拥堵的美区/日区节点，避免被 Google 重点风控的数据中心 IP。
- **放行回环流量 & 检查 MTU**：部分代理开启 TUN 后会顺带劫持 `127.0.0.1` / `localhost` 导致本地回调失败，需确保回环地址直连；若走多层加密隧道卡在 TLS 握手，可适当调低网络 MTU。

### 3. 解决浏览器授权成功但客户端一直转圈（OAuth 回调卡死）
1. **先激活开发者条款（高频隐藏坑）**：新号或从未用过 Google 开发者服务的账号，后台可能因未同意条款抛异常并终止本地回调监听。先在浏览器用**同一个账号**打开 `https://aistudio.google.com` 或 `https://console.cloud.google.com`，点完所有服务条款和引导弹窗后，重启 Antigravity 再登录。
2. **消除多账号与浏览器拦截冲突**：
   - 浏览器中退掉多余的 Google 账号，只保留当前要登录的这一个（macOS 同时检查“系统设置 → 互联网账户”避免多号冲突）。
   - 隐私强化浏览器（Brave、Vivaldi、严格版 Firefox）或广告拦截/强制 HTTPS 扩展可能截断 `https://` 到 `http://localhost:<port>` 的本地回调。建议临时把默认浏览器切为标准 **Chrome / Edge** 并用**无痕窗口**完成登录；若用 Safari，需在“设置 → 安全性”中取消勾选“通过 HTTP 连接网站前发出警告”。
3. **彻底清理损坏的本地授权缓存**：
   - 完全关闭 Antigravity（Linux/macOS 可在终端执行 `pkill antigravity` 与 `pkill -f language_server` 清理残留进程）。
   - 前往 `https://myaccount.google.com/connections`，移除 Google Antigravity / Google Cloud Code 的第三方授权。
   - 删除本地配置与缓存目录：
     - **Windows**：`%APPDATA%\Antigravity` 和 `%USERPROFILE%\.gemini`
     - **macOS**：`~/.gemini` 和 `~/Library/Application Support/Antigravity`
     - **Linux**：`~/.gemini` 和 `~/.config/Antigravity`
   - 重启客户端并用无痕窗口重新授权。

> **风险提示**：社区（如 GitHub / Linux.Do / dev.to）也有人通过修改本地 `gaxios.js` 关闭 TLS 校验或使用第三方二进制补丁工具（如 Antigravity Cleaner）绕过检测，但这涉及篡改客户端或降低网络安全防护，存在安全与封号风险，强烈建议优先走完上述官方合规与网络排障流程。

---

### 候选回复 C

：Google Antigravity 登录老是卡在谷歌验证或地区限制进不去，最近有没有人试通的解决办法？

### 核心判断
- **现实收敛度：中高（原因已高度定位为 4 类独立卡点，但「403 扫码发短信死循环」仍有明显设备/账号个体差异，无 100% 通用银弹）**。
- **主干结论**：挂美国/日本代理甚至全局 TUN 仍进不去，**90% 不是代理没生效，而是 Google 账号底层「服务条款关联国家/地区」被标成中国（节点“送中”）或触发了未成年/风控二次验证**；必须先按症状分诊（地区限制 / 扫码验证 / 年龄 403 / 本地 OAuth 回调），且**严禁使用第三方 Token 代理或中转工具绕过**（近期封号高发）。

### 分歧、坑与失效边界
1. **「网页 Gemini 正常 ≠ Antigravity 能用」**（Linux.do `topic/3318905` 2026-12-07 实测）：Antigravity 校验的是账号底层的 **Terms of Service Country Association**（`policies.google.com/terms`），而非当前代理 IP。哪怕一直用家宽，只要中间沾过被污染节点，账号归属地就可能被静默改成中国（Linux.do `topic/3218188`）。
   - **社区分歧**：关于 `country-association-form` 改区频次，Linux.do 评论区存在分歧——部分人称“一年只能改一次”，也有实测用户（`topic/3218188` #5）表示近期改过多次，关键在于**账号有正常使用痕迹、理由如实写使用 VPN/开发需求**。
2. **「403 扫码验证要求向 `244444` 等海外短号发短信」的真实边界**：
   - 国内 `+86` 卡几乎不可能发成功海外短代码；
   - Linux.do 高赞突破帖（`topic/2954707`，30 赞，活跃至 2026-12-10）给出**绕过短信通道实测法**：把账号绑定的 SIM 卡插进装有 GMS 的安卓机，**手机与电脑同 IP/同国家**，相机扫码后**务必选「用 Google Play 服务打开」而不是浏览器**（或登录 Google App / YouTube App 扫码跳转验证）。
   - **评论区翻车边界**：同一帖 #7/#8 与 `topic/3128046` 明确反馈，部分人出现**“手机端提示 `you are now verified`，但电脑端仍报 `Something went wrong` / IDE 继续要验证”**，或“换多台设备后提示设备验证次数过多”。此时继续死磕扫码无效，已有实测用户（`topic/3128046` #6/#7）通过登录 `https://console.cloud.google.com` 打开 **Cloud Shell** 触发验证成功解卡。
3. **隐蔽坑：疑似未成年账号 403**（Linux.do `topic/1382068`，22 赞）：新号或学生号若只剩网页 Gemini 能用，AI Studio / CLI / Antigravity 全报 403，大概率是被标记为未完成成人验证，补做一次 Google 年龄验证即可复活。
4. **封号红线**（X `@rezoundous`，1,238 赞 / 359 回复，引用官方条款）：官方允许直接用浏览器原生登录 Antigravity；**复制/反代 OAuth Token（如 OpenClaw/OpenCode 桥接）、多号轮询、或把 Antigravity 套在外部 Agent harness 里跑自动化**均明确触碰 ToS 红线，近期封号率极高。

### 直接可用的下一步（按症状分诊执行）
1. **排地区限制（`not available in your location`）**：
   - 先用目标账号打开 `https://policies.google.com/terms`，确认底部显示的国家/地区是否为支持区（如 United States / Japan）。
   - 若显示 China，先固定一个干净海外节点，再打开 `https://policies.google.com/country-association-form` 提交归属地变更申请（同时去 `https://pay.google.com` 设置页删掉旧的非支持区支付资料，并去 `https://aistudio.google.com` 手动点过一次开发者条款）。
2. **排 403 扫码发短信死循环**：
   - 优先确保账号已绑定 **2FA / Passkey**，避免退化到高风控短信挑战；
   - 触发二维码后：手机与电脑走**同一出口 IP** → 在手机上先登录好 **Google App** 或 **YouTube App**（含 GMS）→ 用 Google App 内置相机扫码，或系统扫码后**强制选「Google Play 服务」打开链接**；
   - 若已报「设备验证次数过多」，停手防锁死，转去浏览器登录 `https://console.cloud.google.com` 启动一次 **Cloud Shell** 完成环境验证再回 IDE 重试；若伴随 AI Studio 也 403，先补做 Google 年龄验证。
3. **排本地客户端无限转圈 / OAuth 回调丢失**：
   - 代理开启 **TUN 模式**（确保桌面客户端与默认浏览器走同一条线路，macOS 需确保 `com.apple.WebKit.Networking.xpc` 走代理），并检查本地防火墙/hosts 是否拦了 `localhost` 回调；
   - 去 `myaccount.google.com` → 第三方应用与服务，撤销旧的 Antigravity 授权；
   - 清理本地缓存目录：Windows 删除 `%APPDATA%\Antigravity` 和 `%USERPROFILE%\.gemini`（macOS 为 `~/Library/Application Support/Antigravity` 和 `~/.gemini`），重启 Antigravity 后用**纯净无痕窗口仅登录目标个人 `@gmail.com`**（避开受策略限制的 Workspace 教育/企业号）重新授权。

### 可核验出处
- **Linux.do（实地核验）**：
  - [Antigravity桌面应用登录google账号提示地区不可用](https://linux.do/t/topic/3318905)（2026-12-07，19 帖）
  - [关于谷歌账号关联地区的问题](https://linux.do/t/topic/3218188)（2026-11-21，8 帖）
  - [【小白鼠略成功】Antigravity 403 扫码验证成功](https://linux.do/t/topic/2954707)（2026-09-26，活跃至 2026-12-10，30 赞 / 1,616 浏览）
  - [【解决】登录antigravity验证成功后，还是提示不能使用](https://linux.do/t/topic/3128046)（2026-11-05，活跃至 2026-12-10，10 赞）
  - [谷歌pro账号cli或者antigravity出现403可能做一遍年龄验证就好了！](https://linux.do/t/topic/1382068)（2025-12-31，22 赞）
- **X（实地核验）**：
  - `@rezoundous`（2026-11-29，1,238 赞 / 359 回复）：https://x.com/rezoundous/status/2126989865623699735（附二次核验锚点：`https://antigravity.google/terms/`、`https://antigravity.google/docs/faq/`、`https://github.com/google-gemini/gemini-cli/discussions/20632`）
  - `@Oicai777`（2026-12-18）：https://x.com/Oicai777/status/2133816184034492828
- **Reddit & V2EX** `[搜索摘要]`：本地缓存目录清除、`pay.google.com` 支付资料清理、macOS WebKit 代理与 `localhost` 回调排查。

---

> **【盲评打卡 · Q1】** 排序（最好 → 最差）：`__ > __ > __` ｜ 一句话理由：

---

## Q4 · Claude Code / Antigravity Skill 与 rules 越装越乱如何精简与评判

### 候选回复 A

装太多 Skill 和 Rules 反而让 AI 变笨、忘规则、乱触发，这是社区实测里最常见的问题，核心原因有三点：**常驻上下文膨胀导致注意力衰减（Context Bloat & Attention Decay）**、**Skill 描述宽泛或重叠引发路由冲突**，以及**试图用“软文字提示”去替代“硬程序约束”**。

目前实测最有效的精简架构与评估方法如下：

### 一、先搞清加载机制，把规则放回“该去的地方”

| 配置类型 | 加载时机 | 上下文开销 | 应该放什么 |
| :--- | :--- | :--- | :--- |
| **根目录 `CLAUDE.md` / 全局 Rules** | 每次会话启动 100% 加载 | 极高（全程常驻） | 只放**每个会话都必须遵守的不变量**（安全禁忌、核心架构红线、常用构建命令） |
| **子目录 `CLAUDE.md`** | 只在触碰该目录文件时加载 | 低 | Monorepo 下单个子包/微服务的局部规范 |
| **路径规则（`.claude/rules/`）** | 仅在操作匹配 `paths:` 的文件时加载 | 中（条件触发） | 特定目录或后缀的约束（如 `src/api/**/*.ts` 的 Zod 校验规则） |
| **Skills（`.claude/skills/`）** | 启动仅加载名称和简短描述，命中才读正文 | 低（按需懒加载） | 多步骤垂直工作流（发布清单、数据库迁移、特定领域 SOP） |

### 二、实测有效的 5 条精简策略

1. **把根 `CLAUDE.md` / 常驻 Rules 砍到 200 行以内**
   不要直接提交 `/init` 自动生成的一大坨内容；凡是 AI 看一眼 `package.json`、目录树就能自己知道的信息全删掉；只针对某个单一功能或模块的细则，一律移出全局 Rules。实测把非通用规则剥离后，基线上下文能降 40% 以上，指令遵循率明显回升。
2. **给规则加上 `paths:` 作用域，拆小巨型 Skill**
   目录专属规范写进 `.claude/rules/` 并用 frontmatter 指定 `paths:`；单个 Skill 正文尽量压在 1000–2000 Token 内，太大就按领域拆开，否则一旦误触发会瞬间污染整轮上下文。
3. **重写 Skill 的 `description`，封住危险自动触发**
   很多乱触发是因为 `description` 写得像空泛的广告语。要改成**精准路由触发条件**（例如明确写“仅在创建新 React 组件或修改状态管理时激活”）。涉及发布、删库等带副作用的流程，在 frontmatter 里加 `disable-model-invocation: true`，只允许你手动斜杠调用。
4. **“绝不能例外”的规则别写 Rules，改用 Hooks 硬执行**
   对话一长、压缩一跑，文字规则的遵循度必然衰减。像“禁止推送 `main`”“每次改完必须过 ESLint / pytest”这类零容忍红线，直接配 Claude Code Hooks，在文件 Edit/Write 后用脚本确定性执行。
5. **控好会话历史与扫描噪声**
   配好 `.claudeignore` 排除 `node_modules`、构建产物、大日志和 SQL 文件；平时用 `/context` 看一眼指令占了多少空间；每完成一个阶段（如从调研转入写代码）就主动 `/compact`（带上焦点提示如 `/compact Focus on implementing auth middleware next`）或 `/clear`，别等上下文塞到 95% 再压。

### 三、怎么判断哪些 Skill 真有用？（四问审计法 + 保留红线）

定期对已装的 Skill 和插件跑一遍盘点，用四个问题筛：
1. **能力测试**：这件事现在的底座模型是不是不用教也能做好了？很多给旧模型准备的“思维步骤拐杖”和“写干净代码/保持简洁”类行为规则，现在纯属浪费 Token，直接删。
2. **使用频率测试**：最近到底触发过几次？可以用 `/plugin stats` 或社区的日志分析工具（如 `skillreaper`）查调用率，长期 0 调用却每轮都占描述 Token 的僵尸 Skill 直接清理；如果一个大插件包里你只用其中一两个，干脆卸掉整包，把有用的那一两个抽成独立小 Skill。
3. **重叠冲突测试**：同类功能（比如同时装了三四个代码审查或前端排版 Skill）必然让模型打架，合并成一个权威版本，其余删掉。
4. **临时补丁排查**：几个月前为了绕开某个旧版本小 bug 写的规则，问题不在了就赶紧撤。

**真正值得留下的只有三类**：
- 封装了具体仓库脚本、部署命令或本地独有流程的 Skill；
- 沉淀了团队/项目非公开业务逻辑、私有 API 映射等模型不可能猜到的知识；
- 不可妥协的安全与架构边界。

---

### 候选回复 B

：给 Claude Code / Antigravity 装了一堆 Skill 和 rules，感觉越装 AI 越容易忘规则或乱触发，有没有人实测过怎么精简、怎么判断哪些 Skill 真有用？

### 核心判断
- **现实收敛度：极高（底层预算截断机制 + 社区实测完全吻合——“规则越写越长，遵守率反而断崖下跌”已被官方与一线重度用户共同证实）**。
- **主干结论（Build 精简分层 + Take 官方硬控机制 + 实测淘汰制）**：忘规则与乱触发不是玄学，而是**（1）规则/Skill 清单撞上了硬性字符或 Token 预算被静默截断/降级**，叠加**（2）注意力稀释（Context Rot）**与**（3）Skill `description` 写得过泛导致分类误触发**。真正稳的做法是把规则拆成 **4 层**（硬拦截给 Hook/Linter、路径规则按需载、长流程进 Skill 且带防误触开关、常驻 `CLAUDE.md`/`AGENTS.md` 压到 60–100 行内），并用 **A/B 实测 + 触发集评估**淘汰负收益 Skill。

### 底层硬机制核验（为什么越装越忘/乱触发？）
通过 **Context7 核验 Claude Code 官方文档**与**查阅 Antigravity 官方自定义系统文档**，两侧都有明确硬上限：
1. **Claude Code（Context7 `/websites/code_claude` 核验）**：
   - **Skill 清单总字符预算**：动态缩放为上下文窗口的 **1%**（默认兜底 **8,000 字符**，由 `skillListingBudgetFraction` / `SLASH_COMMAND_TOOL_CHAR_BUDGET` 控制），单个 Skill 的 `description + when_to_use` 上限 **1,536 字符**（`skillListingMaxDescChars`）。装太多 Skill 会直接把后面的描述截断，导致该触发的不触发、靠前的乱触发。
   - **按需规则截断**：子目录 `CLAUDE.md` 与按路径加载的 `.claude/rules/` 单文件超过 40,000 字符（200K 上下文）时，Claude 只会收到开头加一段截断提示，尾部规则等于没看。
2. **Antigravity（官方 `agy-customizations/docs/rules.md` 核验）**：
   - **单文件上限 24 KB（24,000 字节）**：超限直接按行截断；
   - **常驻规则总预算 20,000 tokens（`defaultRulesBudget`）**：超过预算后，常驻/全局规则会被**直接降级为文件路径指针**（不再内联进上下文，除非 Agent 主动去读）——这就是 Antigravity 装一堆规则后突然“失忆”的直接原因！

### 分歧、坑与失效边界
1. **「把每次 AI 犯错都追加进 `CLAUDE.md`」是最常见反模式**（X `@Voxyz_ai` 261 赞 / 61 回复 + `@JoMorency` 450 赞，2026-12）：
   - `@Voxyz_ai` 一针见血：**“写在自然语言里的规则一定会在长会话中被跳过；同一条规则写成 ESLint、`ast-grep`、类型检查或 CI/Hook，每次违规都会硬性阻断。”**
   - `@JoMorency` 引用 Anthropic 38 分钟 Claude Code 官方指南指出：当年给旧模型写的满屏 `IMPORTANT / MUST` 过度约束，反而会束缚新模型判断力、让输出变差。
2. **「大部分热门社区 Skill 实测可能是负收益」**（Reddit `r/ClaudeCode` + `skill-creator` 评估 `[搜索摘要]`）：
   - 社区基准实测发现，很多随手装的“大而全 Skill”不仅白烧 Token，还因与模型本身能力冲突导致任务通过率下降；
   - Linux.do 实测（`topic/2166382`）还暴露了另一面：**False Negative（漏触发）**——人看着觉得该用 Skill，Agent 却无视并自己单干。
3. **社区实践分歧**：Linux.do 部分极客选择在 `CLAUDE.md` 里强约束“先扫描所有 Skill 再输出扫描结果”，但更主流的工程派反对增加每轮扫描废话，主张**优化 `description` 精确边界 + 高风险/低频 Skill 彻底关闭自动触发（只允许手动 `/skill-name`）**。

### 直接可用的下一步（精简 + 评测 4 步落地）
1. **四象限瘦身审计（先把常驻文件砍到 ≤60–100 行，绝对不超过 200 行）**：
   - 把现有 `CLAUDE.md` / `GEMINI.md` / `AGENTS.md` 喂给 AI 做逐行审计，按唯一金标准分类——*“删掉这一行，AI 会不会在当前仓库里犯实质性错误？”*：
     - **DELETE（删）**：大模型本来就知道的编程常识（如“写干净代码/加注释”）、旧模型时代的 `MUST/IMPORTANT` 废话、过期补丁；
     - **MOVE TO HOOK / LINTER（硬约束出清）**：格式化、类型检查、禁 push main、跑测试等确定性约束全部移出 Markdown。Claude Code 在 `.claude/settings.json` 配 `PreToolUse` / `Stop` Hook，**脚本用 `exit 2` 阻断并把报错打到 `stderr`**（Context7 核验：`exit 2` 才会真正拦住并回灌原因给 Claude）：
       ```json
       {
         "hooks": {
           "Stop": [{ "hooks": [{ "type": "command", "command": "pnpm tsc --noEmit 1>&2 || exit 2" }] }]
         }
       }
       ```
     - **MOVE TO PATH-SCOPED RULES（按路径/决策加载）**：
       - Claude Code 拆进 `.claude/rules/*.md`，用 YAML `paths:` frontmatter 限定仅在读写对应目录时注入：
         ```yaml
         ---
         paths:
           - "src/api/**/*.ts"
         ---
         ```
       - Antigravity 把非全局规则改成 `trigger: model_decision` 而非 `always_on`，防止爆掉 20,000 token `defaultRulesBudget`；
     - **MOVE TO SKILLS（多步流程渐进式披露）**：超过 3 步的工作流放进 `skills/<name>/SKILL.md`，重资料拆进 `references/`。
2. **治乱触发（精准控路由）**：
   - **副作用/低频 Skill 锁死手动触发**：Claude Code 在 `SKILL.md` frontmatter 加 `disable-model-invocation: true`（Context7 核验：不显式输入 `/name` 时系统直接阻断自动调用），低优先级 Skill 在 `skillOverrides` 设为 `"name-only"` 省出 1% 清单预算；
   - **改写 `description`**：用第三人称写清**正边界（何时用）+ 负边界（何时不用）**，核心触发词放最前（防 1,536 字符截断）。
3. **判断哪些 Skill 真有用（别靠感觉，用「3 个实测法」）**：
   - **A/B 对照测试（`skill-creator` 评估法）**：抽 5–10 条你真实干活的 Prompt，开两个干净会话分别跑 **With Skill vs. Without Skill**，对比**一次通过率、人工返工次数、Token 与轮次开销**；通过率没明显提升或反而啰嗦的直接卸载；
   - **触发分类集测试**：写 10 条“应该触发” + 10 条“绝不该触发”的边界 Prompt，统计 Recall（漏触发）和 Precision（误触发），持续改 `description` 直到双高；
   - **Canary 金丝雀检测 + Git 版本化**：在常驻规则里留一个极简金丝雀标记（检测长会话何时开始 Context Rot，一旦失效立即 `/clear` 或写 `handoff.md` 开新会话），并把 `~/.claude` / `~/.gemini/config` 纳入本地 Git，随时 `git diff` 回滚配置漂移。

### 可核验出处
- **X（实地核验）**：
  - `@JoMorency`（2026-12-18，450 赞 / 31 回复）：https://x.com/JoMorency/status/2133889515450249706
  - `@Voxyz_ai`（2026-12-11，261 赞 / 61 回复）：https://x.com/Voxyz_ai/status/2131373441362067825
- **Linux.do（实地核验）**：
  - [「开源」是时候精简你的 AGENTS.md 了! By渐进式披露](https://linux.do/t/topic/2263095)（2026-05-28，145 赞，关联 `Caph-dev/agents-progressive-disclosure`，78 Stars）
  - [抛砖引玉：我的CLAUDE.md编写实践，从Claude Skills里学到的分层架构思路](https://linux.do/t/topic/1250179)（2025-12-02，130 赞，实践 HumanLayer《Writing a good CLAUDE.md》）
  - [Claude Code - 精简你上下文(CLAUDE.md & MCP & output-style)](https://linux.do/t/topic/1173647)（2025-11-15 至 2026-04-24，135 帖）
  - [目前使用的 CLAUDE.md](https://linux.do/t/topic/2166382)（2026-05-13，18 赞）
- **Reddit (`r/ClaudeCode`, `r/ClaudeAI`) & Hacker News** `[搜索摘要]`：Canary 金丝雀测试、200 行内阈值、`KEEP/CUT/MOVE` 审计、`skill-creator` 触发分类与 A/B 基准实测。
- **二次核验（Context7 + 官方内置文档）**：
  - Context7 `/websites/code_claude`（`https://code.claude.com/docs/en/memory`、`skills`、`best-practices`、`env-vars`、`settings-reference`）
  - Antigravity 官方自定义文档（`agy-customizations/docs/rules.md` 与 `skills.md`）

---

### 候选回复 C

这在 Claude Code 和各类 Agent IDE 社区（`r/ClaudeCode`、GitHub、技术博客）被称为 **“规则膨胀陷阱（Rule Bloat）”与“上下文腐化（Context Rot）”**：每踩一次坑就往 `CLAUDE.md` 或 rules 里补一条，同时装了几十个 Skill 和 MCP。一旦规则超过约 **50 条或 120–200 行（~30KB）**，再加上开局就被塞进上下文的几十个 Skill 描述，模型会出现典型的“中间遗忘（lost-in-the-middle）”、注意力稀释与缓存失效，结果就是规则越装越不听话。

社区目前跑通的精简与评估方法论，核心原则是：**用确定性的工程机制替代概率性的 Prompt，并用数据与基准测试淘汰“凭感觉有用”的 Skill。**

### 一、怎么精简：四步收敛法

#### 1. “能用脚本/Hook 硬拦的，全部删出规则文件”（Deterministic > Probabilistic）
凡是 AI 经常忘、但计算机可以 100% 确定性检查的事项——比如代码格式化（Prettier）、禁止修改 `.env`/敏感文件、禁止直推 `main`、改完自动跑 lint——**不要在 rules 里苦口婆心反复强调，直接迁到 Hooks**。例如在 `.claude/settings.json` 中配置 `PreToolUse` / `PostToolUse` 钩子自动拦截或格式化，既 100% 执行又彻底省下宝贵上下文。

#### 2. 三层分流 + “Claude 自己能推断吗”瘦身测试
- **全局层（`CLAUDE.md` 严控精简）**：社区普遍建议压到 **50 行左右**（至少不超过 120–200 行）。采用**“Can Claude Find It?”原则**——凡是 Agent 扫一眼 `package.json` 或目录结构就能自己知道的信息全部删掉，只留它*无法自行推断*的架构硬不变量与雷区；关键约束放顶部/底部结构化列表，别埋在长段落里。
- **目录作用域层（`.claude/rules/`）**：只针对前端、测试或某子模块生效的规范，做成 path-scoped rules，只有触及对应路径时才加载，避免全局污染。
- **按需技能层（Skills 懒加载）**：把低频专项工作流（如数据库迁移、发布清单）从全局规则剥离成独立 `SKILL.md`；同时用 `/mcp` 断开当前任务用不到的 MCP 服务器，切换大任务时果断 `/clear` 清空历史上下文。

#### 3. 重写 `SKILL.md` Frontmatter，治好“乱触发”
乱触发九成是因为多个 Skill 的 `description` 写得太宽泛且互相重叠。社区最佳实践是把触发边界写死，并收紧工具权限：
- **明确正向触发（Trigger）+ 负向刹车（Brake）**：例如把“用于处理数据库和代码迁移”改成 `ONLY use this skill when explicitly migrating PostgreSQL schemas with Prisma. Do NOT use for general SQL queries or normal bug fixes.`
- **限制 `allowed-tools`**：在 Frontmatter 中限定该 Skill 允许调用的工具集合，防止误触发后越权乱操作。

---

### 二、怎么判断哪些 Skill 和规则“真有用”？（社区实测评估手段）

#### 1. 先查“调用率”和“Token 账单”（清理僵尸资产）
- **内置诊断命令**：在 Claude Code 里用 `/context` 查看每轮开局中系统指令、MCP、`CLAUDE.md` 和记忆分别烧了多少 Token；使用内置的 `/skill-doctor` 找出跨会话几乎零调用的僵尸 Skill。
- **社区开源清理工具**：Reddit 和 GitHub 上出现了专门审计本地会话日志的工具（如 **`skillreaper`** / **`reap`**），通过扫描历史记录里的真实 `tool_use` 命中次数，自动识别从未被唤醒的 Skill，并将其安全移至可逆的隔离目录（quarantine）；也有团队用类似 `trim-claude-md` 的审计脚本定期清理常被忽略的条目。
- **简单人工淘汰线**：连续 5 次以上相关会话从未命中、或与新版本模型原生能力重叠（如模型自身已稳定掌握的基础编程规范）的规则，直接归档。

#### 2. 用“硬题离线 A/B 评估”验证真实增益（告别玄学）
社区发现很多 Skill 属于“感觉有用，实则只涨 Token 不涨质量”，靠谱的验证做法有三招：
1. **历史已合并 PR 回放（最贴近真实项目）**：从自己仓库已合并的 PR 中挑 **5–10 个有难度的真实 Bug/重构任务**，对比“不加载该 Skill / 精简版规则”与“加载该 Skill”两次运行结果，直接用现成的 CI、单测和 Lint 通过率 + Token 消耗做量化对比。
2. **避开“100% vs 100% 陷阱”**：评测题不能太简单，否则基线模型和加了 Skill 的模型都能满分，测不出差异；必须选基线模型平时容易翻车的边界场景（冷门规范、复杂跨文件状态、严格架构约束）。
3. **自动化盲测与变异测试**：可用社区开源基准工具如 **`SkillBenchmark`** 跑 YAML 任务矩阵并由独立 LLM 按评分表盲评；针对“怎么写单测”类规则，则可用 **Stryker** 或 **`mutmut`** 跑变异测试，把产出一堆废测试的臃肿规则连同垃圾测试一起砍掉。

---

> **【盲评打卡 · Q4】** 排序（最好 → 最差）：`__ > __ > __` ｜ 一句话理由：

---

## Q6 · AI Agent 自动操作浏览器防登录态掉线与反爬的开源方案

### 候选回复 A

：想让 AI Agent 自动操作浏览器干活，但老是被网站登录态掉线或者反爬拦住，现在实测最稳的开源方案和做法是什么？

### 核心判断
- **现实收敛度：中（工程共识已明确“必须分层选型，没有一把通吃所有反爬与登录场景的万能锤”）**。
- **主干结论（Take 成熟分层栈，坚决淘汰原生 Playwright + `playwright-stealth`）**：
  - **核心铁律**：**永远不要让 LLM 每次从零登录**（必触发 2FA/风控），必须用「**一次人工登录 + 持久化 Profile / 接管你本机真实已登录 Chrome**」；
  - **按场景 3 档选型**：
    1. **本机日常办公/复用你自己已登录网站（最稳、最不易掉线）**：`ChromeDevTools/chrome-devtools-mcp`（`--autoConnect`）或 `microsoft/playwright-mcp`（`--extension`）或 `vercel-labs/agent-browser`（`--profile` / `--auto-connect`），或 Python Agent 框架 `browser-use` 1.0 的 `Browser('chrome')`；
    2. **自建隔离持久态 + 过常规 Cloudflare/Akamai（纯开源零鉴权）**：`Kaliiiiiiiiii-Vinyzu/patchright`（CDP 级无痕补丁 Playwright）配 `launch_persistent_context` + 真实 Chrome；
    3. **严苛指纹审计 / DataDome / Cloudflare Turnstile 硬盾**：`daijro/camoucat`（**原 `daijro/camoufox` 已更名**，C++ 源码级魔改 Firefox）或 `CloakHQ/CloakBrowser`（C++ 源码级魔改 Chromium，但**注意隐藏 License Key 门槛**）。

### 分歧、坑与失效边界（全部经 GitHub + Context7 二次核验）
1. **为什么普通 Playwright / `playwright-stealth` 必挂？**（Reddit `r/webscraping` + HN `[搜索摘要]`）：
   - 现代反爬（Cloudflare / DataDome / Akamai）在 **CDP 协议层（如 `Runtime.enable` 泄漏）** 与 TLS/JA4 指纹层抓自动化，纯 JS 注入的 `playwright-stealth` 早已失效。
2. **2026 必避的 5 个版本/隐藏大坑（Context7 二次核验实锤，旧教程全过时）**：
   - **坑 1：`browser-use` 1.0 重大破坏性变更**：Context7 核验 `browser-use/browser-use` 源码与 `MIGRATING.md` 显示，旧帖里满天飞的 `BrowserSession`、`BrowserProfile`、`storage_state`、`profile_directory` **在 1.0 已全部移除并直接报错**！且默认 `Browser()` 现在会连付费云端（Browser Use Cloud），本地运行必须显式传 `'chrome'` 或 `'chromium'`。
   - **坑 2：Chrome 136+ 拒绝在默认用户目录开远程调试**：直接拿系统默认 Chrome Profile 路径喂给 `--user-data-dir` 会直接报错（`browser-use` 1.0 文档明确提示）；**Windows 下用 Profile 拷贝模式时必须先彻底关闭 Chrome，否则 Cookie 数据库被锁**；同时 `playwright-mcp` 的持久化目录同一时间只能被一个实例占用（多 Agent 并发会锁死，必须分不同 `--user-data-dir` 或 `--isolated`）。
   - **坑 3：`CloakHQ/CloakBrowser` 不是零门槛纯开源**：X 上 1,154 赞热帖 `@0xdierich` 吹它 36k Stars、“FREE to start”，但 Context7 核验其 README 与源码发现：**每次启动强制校验 `CLOAKBROWSER_LICENSE_KEY`**（免费 Key 需邮箱注册，且运行时挂有 `CloakBrowserLicenseError` 守卫），生产无网/纯开源审计场景慎用。
   - **坑 4：`Camoufox` 已改名且内存更重**：上游仓库 `daijro/camoufox` 已重定向更名为 **`daijro/camoucat`**（14,978 Stars，pushed `2026-12-20`）；相比 Chromium 方案内存开销更大，且 Reddit 实测在严苛企业 WAF 下需要加 `exclude_addons=[DefaultAddons.UBO]` 关掉默认 uBlock 插件防止反被识别触发 hCaptcha。
   - **坑 5：只换浏览器内核不治 IP 与行为检测**：HN 与 Reddit 共识非常一致——Patchright / Camoucat 只解决协议与指纹层；若是机房 IP 狂刷或毫秒级瞬移点击，依然秒弹盾。必须配合**干净住宅 IP + 拟人操作间隔（`humanize=True`）+ 遇到验证码/2FA 人工接管（Human Handoff）**。

### 直接可用的下一步（经 Context7 核验的 2026 最新可用命令与代码）

#### 方案 A：给 Claude Code / Cursor / Antigravity 接本机真实已登录浏览器（最稳保活）
- **选 1 · `ChromeDevTools/chrome-devtools-mcp`**（64k Stars，推荐 Chrome 144+）：先在 Chrome 地址栏打开 `chrome://inspect/#remote-debugging` 开启远程调试，再配 MCP：
  ```json
  {
    "mcpServers": {
      "chrome-devtools": {
        "command": "npx",
        "args": ["chrome-devtools-mcp@latest", "--autoConnect"]
      }
    }
  }
  ```
  *（旧版 Chrome 可改为 `--browser-url=http://127.0.0.1:9222`）*
- **选 2 · `microsoft/playwright-mcp`**（41k Stars，插件桥接已打开的 Chrome/Edge，无需折腾端口）：安装官方 Playwright Extension 后配：
  ```json
  {
    "mcpServers": {
      "playwright-extension": {
        "command": "npx",
        "args": ["@playwright/mcp@latest", "--extension"]
      }
    }
  }
  ```
  *（若要独立持久化目录而非接管主浏览器，改用 `--user-data-dir /path/to/profile`）*
- **选 3 · `vercel-labs/agent-browser`**（56k Stars，CLI 轻量低 Token）：
  ```bash
  # 持久化独立 Profile（首次人工登录，后续自动带全部 Cookie/IndexedDB）
  agent-browser --profile ~/.myapp-profile open https://example.com
  # 或连本机已调试 Chrome 导出登录态
  agent-browser --auto-connect state save ./my-auth.json
  ```

#### 方案 B：Python 写自主 AI 浏览器 Agent（`browser-use` 1.0 最新 API，已核验非旧版）
```python
from browser_use import Browser

# 方式 1：直接接管你当前开着的真 Chrome（需先开 chrome://inspect/#remote-debugging 并点 Allow）
browser = Browser('chrome')

# 方式 2：拷贝你某个 Chrome Profile 的登录态（Windows 需先关掉 Chrome 防锁库）
# browser = Browser('chrome', profile='Work')

# 方式 3：独立专用持久化目录（避开 Chrome 136+ 默认目录限制）
# browser = Browser('chromium', user_data_dir='./agent-profile')
```

#### 方案 C：需要强过反爬（Cloudflare 等）+ 持久登录态的纯代码驱动
- **首选纯开源 Chromium：`Patchright`**（Context7 核验官方最佳隐身配置——**必须 `channel="chrome"` + `headless=False` + `no_viewport=True`，且严禁自定义 headers / `user_agent`**）：
  ```bash
  pip install patchright
  patchright install chrome
  ```
  ```python
  from patchright.sync_api import sync_playwright

  with sync_playwright() as p:
      ctx = p.chromium.launch_persistent_context(
          user_data_dir="./patchright-profile",
          channel="chrome",
          headless=False,
          no_viewport=True,
          # 切勿手动加 extra_http_headers 或 user_agent
      )
      try:
          page = ctx.new_page()
          page.goto("https://example.com")
      finally:
          ctx.close()
  ```
- **高强度 WAF / 指纹硬盾备选：`Camoucat`（原 `Camoufox`）**：
  ```bash
  pip install camoufox
  camoufox fetch
  ```
  启动时传 `persistent_context=True`、`user_data_dir="./camou-profile"`、`humanize=True`（无显示器 Linux 可用 `headless="virtual"`）。
- **Chromium 源码级指纹伪造（需接受免费邮箱 License Key）**：`pip install cloakbrowser` + `launch_persistent_context("./my-profile", headless=False, humanize=True, geoip=True)`（自动在 `.cloakbrowser-seed` 锁定同一指纹种子，防止每次换指纹导致掉登录态）。

### 可核验出处
- **GitHub（2026-12-21 API 实地核验）**：
  - `browser-use/browser-use`（124,009 Stars，pushed `2026-12-16`）
  - `ChromeDevTools/chrome-devtools-mcp`（64,025 Stars，pushed `2026-12-18`）
  - `vercel-labs/agent-browser`（56,616 Stars，pushed `2026-12-21`）
  - `microsoft/playwright-mcp`（41,286 Stars，pushed `2026-12-17`）
  - `CloakHQ/CloakBrowser`（36,253 Stars，pushed `2026-12-20`）
  - `browserbase/stagehand`（26,381 Stars，pushed `2026-12-20`）
  - `daijro/camoucat`（原 `daijro/camoufox`，14,978 Stars，pushed `2026-12-20`）
  - `Kaliiiiiiiiii-Vinyzu/patchright`（5,491 Stars，pushed `2026-12-18`）/ `patchright-python`（1,628 Stars）
  - `ultrafunkamsterdam/nodriver`（5,186 Stars，pushed `2026-10-26`）
- **X（实地核验）**：
  - `@0xdierich`（2026-11-28，1,154 赞，推荐 CloakBrowser）：https://x.com/0xdierich/status/2126742338529787986
  - `@HadiATG666`（2026-12-18，确认 Camoufox 更名 Camoucat）：https://x.com/HadiATG666/status/2133851284956467205
  - `@777iiikk`（2026-12-13，185 赞，Camoufox C++ 引擎层隐身实战）：https://x.com/777iiikk/status/2132117725195780307
- **Reddit (`r/AI_Agents`, `r/webscraping`, `r/ProxyEngineering`) & Hacker News** `[搜索摘要]`：CDP `Runtime.enable` 泄漏机制、分层抗反爬架构、住宅 IP 与行为节奏、`exclude_addons=[DefaultAddons.UBO]` 避坑。
- **二次核验（Context7 MCP 实调 6 库）**：
  - `/microsoft/playwright-mcp`
  - `/chromedevtools/chrome-devtools-mcp`
  - `/vercel-labs/agent-browser`
  - `/browser-use/browser-use`
  - `/kaliiiiiiiiii-vinyzu/patchright-python`
  - `/cloakhq/cloakbrowser` & `/cloverlabsai/camoufox`

### 候选回复 B

在 GitHub 和 Reddit（`r/AI_Agents`、`r/webscraping`）上，关于 AI Agent 自动控浏览器遇到**登录态掉线**和**反爬（Cloudflare / Akamai / DataDome / 数美等）**的讨论非常密集，目前社区已经形成了一套非常清晰的**“保活策略 + 反检测引擎分层 + 人机混合”**工程共识：

### 一、登录态怎么保活？社区第一共识：别让 Agent 自己去登录！
`r/AI_Agents` 实测反馈，让 AI Agent 自己填账号密码、处理动态 2FA 和登录验证码，任务失败率高达 **40%–50%**，且极易触发账号风控。最稳妥的开源实践是 **“Human-in-the-Loop 会话继承（Session Inheritance）”**：

1. **方案 A（本地最稳）：CDP 接管日常已登录的真实 Chrome**
   - 启动本地 Chrome 时显式指定远程调试端口和独立用户目录（例如 `--remote-debugging-port=9222` 与 `--user-data-dir`）。
   - 由**人手动登录一次**、过完 2FA 和滑块验证，随后 Agent 通过 CDP（Chrome DevTools Protocol）直接附着（attach）到这个真实浏览器实例上。
   - 优势：天然继承完整 Cookie、Local Storage、第三方 OAuth 登录态以及真实用户指纹，几乎不掉线。
2. **方案 B：持久化 Profile + CDP 提取敏感 Cookie**
   - 用 Playwright 启动时固定 `user_data_dir`（`persistent_context`）持久化保存状态。
   - **关键坑点**：新版 Chrome 在 Windows 上启用了 App-Bound Cookie 加密，直接拷贝整个 Profile 目录跨环境常常失效。社区实测解法是在登录成功后，通过 CDP 的 `Storage.getCookies` 接口把包含 `HttpOnly` 的敏感 Cookie 完整导出存储，后续按需注入。

---

### 二、反爬对抗：社区实测最稳的开源底层引擎（分级回退栈）
社区实测一致指出：原生 Playwright、Puppeteer 以及官方的 **`chrome-devtools-mcp`** **没有任何原生反检测能力**，它们会暴露 `navigator.webdriver`、CDP 协议特征和无头指纹，面对 Cloudflare/Akamai 等企业级 WAF 基本秒拦。

目前社区最认可的开源反检测工具与**分级回退架构（Tiered Fallback）**如下：
1. **中度风控主力（性价比最高）—— `Patchright`**：
   - Playwright 的免检测魔改分支，API 基本无缝替换，底层修补了反爬系统用于识别自动化的 CDP 痕迹与特征。
   - 社区已出现基于它封装的轻量后台守护进程 CLI（如 `patchright-cli`），让 Claude Code / Cursor 直接通过短命令（如 `nav`、`see`、`act`）和精简元素 Ref ID 操控，既过反爬又极省 Token。
2. **异步原生 Chrome 路线 —— `Nodriver` + `nodriver-mcp`**：
   - 由知名项目 `Undetected-ChromeDriver` 原作者打造，抛弃笨重的 WebDriver 二进制，原生异步 Python 直驱 Chrome，抗检测能力很强。
   - 开源社区已有 **`nodriver-mcp`**，直接把 `nodriver` 封装为标准 MCP 服务，让 Claude / Cursor 等 Agent 开箱即用免检测浏览器绕过常见 Cloudflare 循环。
3. **重度 WAF 终极底牌 —— `Camoufox`**：
   - 基于深度魔改 Firefox 的开源反检测浏览器，在底层 C++ 层面伪造字体、Audio、Canvas、WebGL 等 Chromium 体系难以完全抹平的指纹。
   - 权衡：内存和资源开销明显高于 Chromium 系，且在 Docker 无头部署时偶有兼容折腾。因此社区推荐**按需分级调用**：普通站点用轻量抓取 → 有防护切 **Patchright** → 撞到强插页校验（`cf_interstitial`）或严苛 WAF 再升级 **Camoufox**（国内或特定场景也有人配合开源防检测内核如 **CloakBrowser** 或 `playwright-stealth`、`scrapfly/Antibot-Detector` 做指纹自检）。

---

### 三、主流开源 Agent 浏览器控制框架选型
选好底层反检测/CDP 连接后，上层驱动 Agent 的开源方案按使用习惯主要分两派：
- **通用任务自动化框架**：
  - **`Browser-Use`**（Python，高星开源框架）：自然语言驱动浏览器，原生支持通过 CDP / Playwright 接入本地已登录浏览器实例。
  - **`Stagehand`**（TypeScript）：结合传统代码的确定性与大模型语义定位，适合对稳定性要求高的工程流水线。
- **面向 Coding Agent / MCP 的新锐轻量方案**：
  - **`vercel-labs/agent-browser`**：专为 AI Agent 设计的轻量 CDP 后台守护进程 CLI，支持会话持久化并可切换本地或云浏览器。
  - **`cavaldos/agent-browser-use`**：Go 实现的开源 MCP 工具，带**实时可视化界面、人机共享控制权**（随时人工接管）与本地 Cookie 持久化。
  - **`openbrowser-ai/openbrowser-ai`**（CDP 直连 + CodeAgent 持久 Python 命名空间）与 **`vessel-browser/vessel-browser`**（面向 Agent 的持久化状态开源浏览器）。

---

### 四、社区实测必看的 3 条落地铁律
1. **CAPTCHA 不硬刚，采用“人机混合模式（Hybrid Mode）”**：截至目前，让 LLM 实时硬解复杂滑块或强图形验证码不仅烧 Token 且稳定性差。最稳做法是检测到验证拦截时让 Agent 自动暂停并发出通知，人工在可视化窗口手动点过后，Agent 无缝继续接管。
2. **严禁直接塞全量原始 HTML DOM**：网页源码动辄数万 Token，极易拖垮上下文。优先采用 **Accessibility Tree（无障碍树）** 或带短编号引用的视觉/语义快照交互。
3. **多账号/多任务务必环境隔离**：单机本地跑并发极易串 Cookie；按目标站点独立分配 `user-data-dir`，生产级高并发则建议结合容器化或远程 CDP 云浏览器（如 **Steel**、**Browserbase**）隔离指纹与会话状态。

### 候选回复 C

让 AI Agent 操浏览器老掉登录态或被 Cloudflare / Akamai / 平台风控拦截，核心原因是裸跑无头 Playwright/Selenium 每次都是空白环境（必然丢失 Cookie 并触发 2FA），而且直接暴露 `navigator.webdriver = true`、机房 IP 和模板化指纹，同时把整页几万行 HTML 喂给模型既贵又容易点错。

目前开源社区实测最稳的思路是**“持久化登录环境 / 复用真实 Chrome + 反检测与 IP 绑定 + 精简页面表示 + 人机接管兜底”**。按场景选方案最省力：

### 一、实测表现突出的开源方案

1. **偏“复用本机日常已登录 Chrome”（个人效率最高通过率）**
   - **`Panerelay`**：采用 Chrome 扩展 + 本地 Bridge 的安全桥接架构。你可以**按域名授权**（比如只放开 GitHub 或 Bilibili 的已登录态给 Agent），既直接享受本机已登录、99% 免风控的红利，又不用像开全局远程调试那样把整个浏览器裸奔暴露给 Agent。
   - **`bb-browser`**：走 CDP 接管真实 Chrome 的路线，并把高频网站封装成“站点适配器”CLI，直接调页面原生能力或精简结构，实测能把 Token 消耗压低极多，小模型也能稳跑。
2. **偏“反检测隔离 + 长期任务 + 人机协同”（多账号、监控、数据采集首选）**
   - **`BrowserAct`**：专为 Claude Code / Cursor / Gemini CLI 等 Agent 打造的浏览器 CLI/Skill 工具集，提供 `stealth`（反检测隔离）、`chrome`（复用本地登录态）、`chrome-direct` 三种模式。内置指纹伪装、TLS 轮换、静态/动态代理绑定、受保护页面提取（`stealth-extract`），最实用的是内置 **`remote-assist`**——一旦遇到手机扫码或难缠验证码，会生成临时协助链接让你手动过一下，过了之后 Agent 原会话无缝接着跑。
3. **偏“通用 Agent 编排与高稳定底座”（自研 Agent / 开发集成首选）**
   - **`browser-use/browser-use`**：Python 生态最主流的开源浏览器 Agent 框架，把 LLM 直接连上浏览器，通过传入 `user-data-dir` 挂载持久化配置并结合 Stealth 参数即可保活登录态。
   - **`@playwright/mcp`**：微软官方开源的 Playwright MCP Server，方便本地 coding agent 直接接管，支持启动参数配置持久化 Profile 保留 Cookie。
   - **Vercel `agent-browser` / `Stagehand`**：强调稳健与低幻觉。`agent-browser` 基于 Rust，通过页面 Snapshot 状态机和确定性元素引用（如 `@e1`）大幅降低大模型定位元素失败率；`Stagehand` 则主打自然语言定位与 DOM 变更自愈。

### 二、防掉线 & 抗反爬的 4 条核心工程做法

不管选上面哪个框架，落到实操都要把这四件事做扎实：

1. **用持久化目录（`user-data-dir`）+ 首次人工冷启动**
   别每次开空白会话。用 Playwright 举例，第一次以 `headless=False` 启动持久化上下文，自己手动登录并过掉首次验证，把 Cookie 和 `localStorage` 存盘，后面自动化直接挂载同一个目录：
   ```python
   from playwright.sync_api import sync_playwright

   with sync_playwright() as p:
     context = p.chromium.launch_persistent_context(
         user_data_dir="./my-agent-profile",
         headless=False,
         args=["--disable-blink-features=AutomationControlled"],
     )
     page = context.new_page()
     page.goto("https://example.com/dashboard")
     context.close()
```
2. **抹掉自动化特征（Stealth）**
   自写脚本务必配合 `playwright-stealth`（Python）或 `puppeteer-extra-plugin-stealth`（Node.js），补齐 `WebDriver`、`chrome`、`permissions` 等容易露馅的 JS 属性。
3. **IP、指纹、Cookie 长期一致（尤其上服务器跑时）**
   VPS / Docker 里的云厂商机房 IP 是反爬黑名单重灾区。做长期定时任务或多账号运营时，把加密保存的 Profile 目录与**固定住宅代理（Residential Proxy）**绑定，保证每次唤醒的设备指纹、IP 归属地和 Cookie 是一致的，能大幅降低“换设备/异地登录”触发风控的概率。
4. **必须留“人机协同接管（Human-in-the-Loop）”兜底**
   没有任何纯自动化能 100% 永不掉线或永不遇突发 2FA。生产环境一定要在检测到登录墙/验证码跳转时暂停任务，通过 Webhook / 通知发出临时远程页面或 VNC 接管链接（类似 `BrowserAct` 的 `remote-assist` 模式），人工介入点完再让 Agent 续跑，任务闭环率会高很多。

### 选型一句话总结
- **日常个人提效、操作自己已登录的站点**：优先 `Panerelay` 或 `BrowserAct` 的 `chrome` 模式；
- **多账号/长期自动采集、强反爬站点**：优先 `BrowserAct`（`stealth` 隔离 + 静态住宅代理）或自建持久化 Profile + 住宅代理 + 人机接管；
- **自己搭 Agent 工程或给 Coding Agent 配浏览器**：优先 `@playwright/mcp`、`browser-use/browser-use` 或 Vercel `agent-browser`。

> **【盲评打卡 · Q6】** 排序（最好 → 最差）：`__ > __ > __` ｜ 一句话理由：

---
