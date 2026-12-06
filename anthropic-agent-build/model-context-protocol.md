# 推出模型上下文协议（MCP）

## 来源

- **原文标题**：Introducing the Model Context Protocol
- **中文译标题**：推出模型上下文协议（MCP）
- **作者/出处**：Anthropic
- **发布日期**：2024-11-25
- **来源链接**：[https://www.anthropic.com/news/model-context-protocol](https://www.anthropic.com/news/model-context-protocol)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

MCP 开源发布稿：用统一协议连接 AI 应用与外部数据/工具，替代「每个模型应用 × 每个数据源」的定制集成。这是后续远程 MCP、Desktop Extensions、MCP Apps、Skills over MCP 与捐赠 AAIF 的起点。

## 核心观点 / 方法

### 问题

Agent 要有用就必须接到真实系统，但私有集成不可扩展，生态碎片化。

### 方案形状

- **MCP Client**（如 Claude Desktop）：代表宿主应用，发现并调用能力。
- **MCP Server**：封装某一数据源或工具面（文件系统、GitHub、Slack、数据库等），按协议暴露 resources / tools / prompts 等原语。
- 提供规范与多语言 SDK，社区可贡献 server。

### 早期定位

被形容为 AI 上下文的通用插槽：一次实现，多客户端复用。发布时已有示例 server 与本地开发路径。

## 对构建 Agent 的实践含义

- 新连接优先查是否已有 MCP server / 能否薄封装，避免再造私有 RPC。
- 读此文后应继续读：生产 MCP 集成模式、code execution with MCP、AAIF 捐赠与 Skills 分发。

## 限制与前提

- 2024-11 功能子集远小于今日；auth、远程传输、Apps、Elicitation 等是后续规格。以现行 spec 为实施依据。
