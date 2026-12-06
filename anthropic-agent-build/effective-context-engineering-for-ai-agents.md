# 面向 AI 智能体的有效上下文工程

## 来源

- **原文标题**：Effective context engineering for AI agents
- **中文译标题**：面向 AI 智能体的有效上下文工程
- **作者/出处**：Anthropic
- **发布日期**：2025-09-29
- **来源链接**：[https://www.anthropic.com/research/effective-context-engineering-for-ai-agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

应用 AI 的重心从「写好一句 prompt」转向 **context engineering**：在推理时，如何配置进入模型的那一组 token，才最可能引出目标行为。上下文是有限资源，存在 **context rot**（窗口越大，准确取回信息越难），必须当稀缺注意力预算来编排。

## 核心观点 / 方法

### Prompt engineering ⊂ Context engineering

- Prompt engineering：优化指令（尤其 system）写法。
- Context engineering：统筹 system、工具定义、MCP、外部数据、历史消息等**整包状态**，并在多轮循环中不断精炼「下一跳该看见什么」。

### 为何对 agent 关键

Agent 循环会不断产生可能相关的新数据；全塞进窗口会稀释信号。Transformer 的全配对注意力带来 n² 关系与「注意力预算」隐喻：每多一个低信号 token 都在挤占高信号 token。

### 常见策略（原文展开的方向）

- **写好并精简**系统指令与工具描述；工具返回要高信号、低噪音（参见 writing tools 文）。
- **即时获取**：与其预塞百科，不如给文件/检索/壳，让模型 just-in-time 拉取。
- **长程维持**：compaction（摘要续跑）、note-taking/记忆文件、多 agent 分区探索；按任务选——对话流用 compaction，有里程碑的迭代开发用笔记，广搜索用多 agent。
- 目标函数一句话：**最小的高信号 token 集合，最大化期望行为概率**。

## 对构建 Agent 的实践含义

- 把「上下文预算」列入设计评审，与延迟/成本并列。
- 观测失败时先问「当时窗口里都有什么」，再改模型或 prompt。
- 模型变强后可少规定性脚手架，但稀缺上下文原则仍在。

## 限制与前提

- 不同模型 context rot 曲线不同；技巧会随模型迭代。
- 与 memory / Managed Agents session 日志等文互补，而非互斥。
