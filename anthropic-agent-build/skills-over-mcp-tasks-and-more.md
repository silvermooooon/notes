# MCP 服务器现可随 Claude 分发 Skills、运行任务等更多能力

## 来源

- **原文标题**：MCP servers can now ship skills, run tasks, and more with Claude
- **中文译标题**：MCP 服务器现可随 Claude 分发 Skills、运行任务等更多能力
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2026-11-24
- **来源链接**：[https://claude.com/resources/articles/skills-over-mcp-tasks-and-more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

MCP 持续演进：Claude 上 **Skills over MCP** 进入公开测试，服务器可随工具一起发布 Skills；**Tasks** 与 **Elicitation** 正式可用，文件上传能力在推进。目标是让 Claude 与 server 的协作更接近「与另一 agent 共事」——可学习、可委派、可交换输入与文件。

## 核心观点 / 方法

### Skills over MCP

工具名/描述只说明「能做什么」，不说明「某类用例怎么做」。Server 发布 Skills 后：

- 按需加载，省上下文；
- 与 server 同版本更新，用户无需另装；
- 可含最佳实践、多步流程、甚至按账号/组织定制的 playbook。

文中举例：Shopify 店面端到端、HubSpot 上手、Atlassian 组织上下文分析、Carta 股权文书等。

### Tasks / Elicitation / Files

支撑更长、更互动的工作：任务状态、中途向用户要输入（表单或 URL 流）、以及文件交换（滚动上线）。具体 API 以文档为准。

## 对构建 Agent 的实践含义

- MCP 提供方应把「工具 + Skill」当一套交付物。
- Agent 平台侧要能发现并渐进加载远端 Skills。

## 限制与前提

- Skills over MCP 当时为 public beta；兼容客户端集合会变。
