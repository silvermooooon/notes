# 基于 MCP 的代码执行：构建更高效的智能体

## 来源

- **原文标题**：Code execution with MCP: Building more efficient agents
- **中文译标题**：基于 MCP 的代码执行：构建更高效的智能体
- **作者/出处**：Anthropic
- **发布日期**：2025-11-04
- **来源链接**：[https://www.anthropic.com/research/code-execution-with-mcp](https://www.anthropic.com/research/code-execution-with-mcp)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

MCP 普及后，工具定义与中间结果会撑爆上下文。方案：把 MCP 服务器呈现为**代码 API / 文件树**，让 agent 写代码来发现工具、过滤数据、编排控制流（业界亦称 Code Mode）。

## 核心观点 / 方法

### 两类浪费

1. 预加载全部工具定义；
2. 大文档在模型上下文中来回搬运（如 Drive 会议录 → Salesforce）。

### 代码执行模式

- 服务器/工具变成可浏览的文件系统或可 `search_tools` 的目录；按需读定义（progressive disclosure）。
- 在执行环境过滤/聚合后再返回模型；循环与条件用代码表达，降「首 token」等待。
- **隐私**：中间 PII 可留在执行环境或经客户端 tokenize，模型看不见明文。
- **状态与 Skills**：中间结果落盘；把成功脚本 + `SKILL.md` 沉淀为可复用技能。

### 代价

需要安全沙箱、限额与监控；相对「直调工具」运维更重。

## 对构建 Agent 的实践含义

- 工具很多或载荷很大时，默认考虑 code orchestration 层。
- 与 advanced tool use 的 PTC / tool search 同一设计家族。

## 限制与前提

- 实现细节多样；应回馈 MCP 社区实践。
