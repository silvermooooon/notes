# 什么是模型上下文协议？把 AI 连接到你的世界

## 来源

- **原文标题**：What is Model Context Protocol? Connect AI to your world
- **中文译标题**：什么是模型上下文协议？把 AI 连接到你的世界
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2025-10-31
- **来源链接**：[https://claude.com/resources/articles/what-is-model-context-protocol](https://claude.com/resources/articles/what-is-model-context-protocol)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

面向较广读者解释 MCP：为什么需要、client/server 如何分工、能接到什么、怎样开始。定位为「把 AI 接到你的世界」的统一插槽，而不是又一个专有插件格式。

## 核心观点 / 方法

### 痛点

每个助手 × 每个 SaaS/数据库 = 定制集成，难以维护与复用。

### 机制（概念层）

- **Server** 暴露工具与数据；
- **Client**（Claude、IDE agent 等）发现并调用；
- 一次实现，多宿主复用；生态含官方与社区 server。

### 典型连接

云盘、代码托管、聊天与项目工具、本地文件与开发环境、自建内部 API 的 MCP 封装。

### 安全

授权（常 OAuth）、最小权限与用户可见的连接管理由宿主与 server 共同完成。

## 对构建 Agent 的实践含义

- 对外集成先搜 MCP 目录；对内 API 优先做 remote MCP 而非一次性 webhook。
- 进阶阅读：生产 MCP 模式、code execution、advanced tool use、Skills 搭配。

## 限制与前提

- 科普向，细节以规范与 SDK 为准。
