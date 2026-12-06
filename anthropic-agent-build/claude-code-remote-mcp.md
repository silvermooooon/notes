# Claude Code 中的远程 MCP 支持

## 来源

- **原文标题**：Remote MCP support in Claude Code
- **中文译标题**：Claude Code 中的远程 MCP 支持
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2025-06-18
- **来源链接**：[https://claude.com/resources/articles/claude-code-remote-mcp](https://claude.com/resources/articles/claude-code-remote-mcp)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

宣布 Claude Code 支持连接 **远程 MCP servers**：通过供应商 URL 接入工具与数据，不必在本机维护 server 进程；并具备原生 OAuth，减少 API key 落盘。

## 核心观点 / 方法

### 价值

- 编码会话中直接拉取第三方上下文并执行动作（文中举例 Sentry 缺陷、Linear 议题）。
- 相对本地 MCP：更新、扩缩、可用性由服务方负责，开发者聚焦写代码。
- 可与 MCP 目录中的推荐 server 组合，逐步个性化开发环境。

### 安全与运维

- OAuth 一次授权后由 Claude Code 管理后续会话；
- 仍需理解该 server 暴露的工具权限面（写 issue、读仓库等）。
- 私有网络或高度定制工具可继续用本地 server；远程适合 SaaS 型集成。

## 对构建 Agent 的实践含义

- 默认集成路径：远程 MCP + OAuth；本地打包（Desktop Extensions / mcpb）服务桌面非开发者场景。
- 与「生产 agent 上云」叙事一致：凭证与连接应可离开开发者笔记本。

## 限制与前提

- 公告较短；具体 CLI 子命令与配置键以现行 Claude Code 文档为准。
