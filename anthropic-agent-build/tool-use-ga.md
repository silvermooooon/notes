# Claude 现可使用工具

## 来源

- **原文标题**：Claude can now use tools
- **中文译标题**：Claude 现可使用工具
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2024-05-30
- **来源链接**：[https://claude.com/resources/articles/tool-use-ga](https://claude.com/resources/articles/tool-use-ga)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

Tool use（工具调用）在 Claude 3 模型族上正式可用，覆盖 Anthropic Messages API、Amazon Bedrock 与 Google Vertex AI。开发者定义工具集与自然语言请求，由模型选择工具；实际执行通常在应用侧完成后再把结果回灌。

## 核心观点 / 方法

### 典型用法

- 非结构化文本 → 结构化字段（发票字段等）。
- 自然语言 → 受控 API 调用（如取消订阅）。
- 经数据库/Web API 回答问题。
- 简单软件自动化，降低手填错误。
- 编排多个快速子 agent 完成细粒度任务（如会议协调）。

### 开发者体验（当时）

- 流式工具使用，降低交互等待。
- **Forced tool use**：可强制选用某工具或交由模型决定。
- 工具调用可结合图像输入。
- Opus 可在输出中带 thinking 标签，便于调试推理。
- **当时限制**：Claude 3 尚不支持并行工具调用（后续模型/API 已发展，实施前核对现行能力）。

## 对构建 Agent 的实践含义

- 这是 agent 环的最小原语；今天的 MCP / advanced tool use / computer use 都建立在「模型选工具、宿主执行」之上。
- 设计工具时仍应遵循后来 writing-tools 文的 ACI 原则，而不是只看这篇 GA 公告。

## 限制与前提

- 能力快照停留在 2024-05；并行调用、延时加载、程序化编排等见更新文章。
