# Anthropic API 上构建智能体的新能力

## 来源

- **原文标题**：New capabilities for building agents on the Anthropic API
- **中文译标题**：Anthropic API 上构建智能体的新能力
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2025-05-22
- **来源链接**：[https://claude.com/resources/articles/agent-capabilities-api](https://claude.com/resources/articles/agent-capabilities-api)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

平台产品文：在 Anthropic API / Claude Platform 上集中推出（或 GA）一组面向 agent 构建的能力，把「聊天补全」推进到「可执行、可持有文件、可接工具与计算机」的闭环。具体清单以该日公告与当时 changelog 为准，并与后续 Skills API、Files API、computer use GA 等衔接。

## 核心观点 / 方法

### 平台化方向

- 将代码执行、文件、工具调用、（逐步）计算机使用视为一等能力，而不是应用层临时胶水。
- 降低自建沙箱与存储的成本，让团队聚焦业务工作流与评测。
- 与 Messages API、后来的 Agent SDK / Managed Agents 同一产品叙事。

### 阅读与落地时建议核对

- 哪些能力 GA / beta、区域与速率限制；
- HIPAA 等合规附件是否覆盖某工具；
- 与 MCP、Skills 的组合方式是否已在文档示例中给出。

## 对构建 Agent 的实践含义

- 新项目先画能力矩阵对照 Platform，避免重复造执行环境。
- 公告文信息密度低于 research 长文：实施以 docs + cookbook 为准，本笔记只作索引与定位。

## 限制与前提

- 抽取正文偏短；若需精确 API 名称与参数，必须打开来源链接与现行文档，勿仅依赖本笔记。
