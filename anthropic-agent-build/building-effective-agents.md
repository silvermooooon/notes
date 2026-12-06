# 构建高效智能体

## 来源

- **原文标题**：Building effective agents
- **中文译标题**：构建高效智能体
- **作者/出处**：Anthropic
- **发布日期**：2024-12-19
- **来源链接**：[https://www.anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

Anthropic 早期（且仍常被引用）的 agent 构建总论：最成功的落地往往不是重框架，而是**简单可组合模式**。区分 **workflows**（预定义代码路径编排 LLM/工具）与 **agents**（模型动态决定过程与工具）。文首注明工具版图已变，现行思路见 Managed Agents。

## 核心观点 / 方法

### 何时上 agent

先找最简方案；许多任务优化单次 LLM + 检索/示例就够。Agentic 用延迟与成本换表现。流程固定 → workflow；要灵活规模化决策 → agent。

### 框架

可用 Agent SDK 等，但抽象层会挡调试、诱使过度复杂。建议先直打 LLM API；用框架则必须读懂底层。

### 积木与工作流模式

- **增强 LLM**：检索、工具、记忆（可经 MCP）。
- **Prompt chaining**：串行子任务 + 程序化门闩。
- **Routing**：分类后分流到专用提示/模型/工具。
- **Parallelization**：分段并行或投票。
- **Orchestrator-workers**：中心拆活、工人执行。
- **Evaluator-optimizer**：生成–评价循环。
- **自主 agent**：模型在循环中自驱工具直到完成；要有停止条件与监督。

### 工具 = ACI

像打磨 HCI 一样打磨 agent-computer interface：格式贴近自然语言、少强制计数/转义负担、参数名与描述让「初级同事」也一眼会用、用 workbench 测误用并 poka-yoke（如强制绝对路径）。

## 对构建 Agent 的实践含义

- 架构评审先问「这是 workflow 还是 agent」，再选模式。
- 2026 年仍适用的内核：简单组合、工具工效、先测再加复杂度；托管与长跑细节看后续研究文。

## 限制与前提

- 2024-12 文；框架名单与产品名已过时。
- 附录领域案例（客服、代码等）是当时客户观察。
