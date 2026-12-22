# AGENTS.md · ai-solution

> 严格保持简短（< 40 行）。每条规则只保留机器无法自动推断的硬红线。

## 项目真相源
- 当前需求与范围以 `SPEC.md` 为准；未经用户确认，严禁扩大到 `Out of Scope`（严禁私自加脚本、加依赖、建 Web UI）。

## 行为红线（Karpathy 极简原则）
1. **先说假设再动工**：遇到模糊处先提问或列明假设，禁止默默猜需求。
2. **极简优先**：`SKILL.md` 和 `references/sources.md` 追求高信噪比，能用 1 句话卡死的规则绝不写一段散文。
3. **精准修改**：禁止顺手重构无关文件或改动 `ai-solution` 目录之外的业务项目。
4. **绝不编造**：所有信源案例、仓库名、踩坑记录和 Eval 对比结果必须来自真实检索与实测，严禁脑补。

## 自验证与复利规则（Boris 原则）
- 每次修改 `skills/ai-solution/SKILL.md` 前先给简短 Plan，确认后再落盘。
- 每次修改 `skills/ai-solution/` 后必须同步复制到全局实目录 `~/.gemini/config/skills/ai-solution`（Windows 勿用 Junction，实测新会话无法识别）并校验 SHA256 一致，再对照 `SPEC.md` 抽测确认行为符合预期。
- 一旦发现 AI 执行偷懒、搜偏或输出注水（BadCase），必须同步记录进 `LOG.md`，并反哺精炼 `SKILL.md` 或新增一条 Eval 考题防止复发。
