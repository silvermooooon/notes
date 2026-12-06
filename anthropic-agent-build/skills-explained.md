# Skills 说明：Skills 与提示、Projects、MCP 及子智能体的比较

## 来源

- **原文标题**：Skills explained: How Skills compares to prompts, Projects, MCP, and subagents
- **中文译标题**：Skills 说明：Skills 与提示、Projects、MCP 及子智能体的比较
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2026-03-05
- **来源链接**：[https://claude.com/resources/articles/skills-explained](https://claude.com/resources/articles/skills-explained)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

对照 Claude 生态里五大积木——**Skills、prompts、Projects、subagents、MCP**——说明各自职责、何时选用、如何组合，避免「什么都塞进 system prompt」或「为每个流程造一个 subagent」。

## 核心观点 / 方法

| 积木 | 本质 | 何时用 |
|------|------|--------|
| **Prompts** | 对话中即时、易失的自然语言指示 | 一次性请求、临场细化 |
| **Skills** | 含说明/脚本/资源的文件夹；相关时才加载（progressive disclosure：先元数据约百 token，再按需全文与附件） | 要跨会话稳定复用的专长与流程（品牌规范、Excel、合规手续） |
| **Projects** | 带独立历史与知识库的工作区；可 RAG 扩容 | 某项工作的持久背景材料与项目级指令 |
| **Subagents** | 独立上下文、自定义 system、可限工具的专用助手 | 需隔离上下文、并行、或只读审查等权限隔离 |
| **MCP** | 连接外部系统的开放协议 | 访问 Drive/Slack/DB/IDE 等活数据与动作 |

### 选型启发式

- 同一段指令反复手打 → 升级为 Skill。
- 同一套背景要服务很多对话 → Project；若跨多个 Project 复制同一「怎么做」→ Skill。
- 要教「怎么做」且可移植 → Skill；要「独立执行一块活并限权」→ Subagent。
- 要接外部系统 → MCP；Skills 教如何编排这些工具完成真实工作。

### 组合

最强 agent 通常同时用：MCP 提供能力表面，Skills 提供程序知识，Subagents 做并行/隔离，Projects 承载领域语料，Prompts 做当场转向。

## 对构建 Agent 的实践含义

- 先画「知识 / 工具 / 编排 / 工作区」四象限，再映射到上述积木。
- Skill 用渐进披露控制 token；不要把百科全书塞进常驻 system prompt。

## 限制与前提

- Claude Code 里 Project 行为可能与 claude.ai 不完全相同，以产品文档为准。
- 生态命名会演进；以原文对比表与更新说明为准。
