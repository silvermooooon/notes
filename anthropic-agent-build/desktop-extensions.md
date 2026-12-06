# Desktop Extensions：为 Claude Desktop 一键安装 MCP 服务器

## 来源

- **原文标题**：Desktop Extensions: One-click MCP server installation for Claude Desktop
- **中文译标题**：Desktop Extensions：为 Claude Desktop 一键安装 MCP 服务器
- **作者/出处**：Anthropic
- **发布日期**：2025-06-26
- **来源链接**：[https://www.anthropic.com/research/desktop-extensions](https://www.anthropic.com/research/desktop-extensions)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

降低非专业用户安装本地 MCP 的门槛：把 server 打成 **Desktop Extension** 包，在 Claude Desktop 内一键安装。文件扩展名后续改为 **`.mcpb`（MCP Bundle）**，替代早期 `.dxt`（旧包兼容策略见原文更新）。

## 核心观点 / 方法

### 问题

本地 MCP 常要求用户自备 Node/Python、装依赖、改配置——阻碍普及。

### 方案

- 扩展包捆绑运行时所需与清单元数据；
- Desktop 负责安装、启用、权限展示与更新通道；
- 开发者按打包规范分发；用户侧接近「装插件」。

### 注意

仍需审权限与网络访问；恶意扩展与恶意 Skill 同类风险。桌面本地路径与「远程 MCP + OAuth」是互补而非互斥。

## 对构建 Agent 的实践含义

- 面向桌面知识工作者：优先提供 mcpb/扩展；面向云 agent：优先 remote server。
- 发布清单含权限说明与签名/来源策略。

## 限制与前提

- 仅覆盖 Desktop 分发形态；规范细节见开发者文档。
