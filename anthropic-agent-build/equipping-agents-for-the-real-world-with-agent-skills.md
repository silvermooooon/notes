# 用 Agent Skills 为智能体装备真实世界能力

## 来源

- **原文标题**：Equipping agents for the real world with Agent Skills
- **中文译标题**：用 Agent Skills 为智能体装备真实世界能力
- **作者/出处**：Anthropic
- **发布日期**：2025-10-16
- **来源链接**：[https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

工程深潜：Agent Skills 如何把通才 agent（如 Claude Code）特化为可组合专才。核心是 **progressive disclosure** 与可选可执行代码。

## 核心观点 / 方法

### 解剖

- 目录 + 必填 `SKILL.md`（YAML：`name`/`description`）。
- 启动时只预加载元数据；相关时读正文；再按需读捆绑的 `forms.md` 等——上下文实际上可「无界」捆绑。
- 可附确定性脚本（如 PDF 抽表单字段），比纯生成更稳、更省 token。

### 开发建议

从评测缺口出发增量写 Skill；过大则拆文件；从 Claude 视角看 name/description 是否触发得当；让 Claude 把成功路径沉淀回 Skill。

### 安全

只装可信来源；审计脚本与外连指令，防数据外带。

### 展望

与 MCP 互补教复杂工作流；长期希望 agent 自创/自评 Skills。

## 对构建 Agent 的实践含义

- Skill 是组织程序知识的主包装格式。
- 元数据质量直接决定触发率。

## 限制与前提

- 跨产品支持面见文末；开放标准后续捐赠 AAIF。
