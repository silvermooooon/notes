# 我们开发安全可信智能体的框架

## 来源

- **原文标题**：Our framework for developing safe and trustworthy agents
- **中文译标题**：我们开发安全可信智能体的框架
- **作者/出处**：Anthropic
- **发布日期**：2025-08-04
- **来源链接**：[https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents](https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

公开可信 agent 开发框架的五原则：**保持人类控制、对齐人类价值与预期、保障交互安全、行为透明、保护隐私**。面向从助手走向自主协作者的产品形态（Claude Code 及客户自建 agent）。

## 核心观点 / 方法

- 自主程度应可按场景调节，混合内置与可定制监督。
- 透明要避免过载：如 Claude Code 待办清单式进度，允许中途改计划。
- 对齐问题包含「目标追求中的副作用」；安全包含注入与工具滥用；隐私含连接数据与记忆。
- 后续实践篇（Trustworthy agents in practice）细化产品映射。

## 对构建 Agent 的实践含义

- 立项时用五原则做威胁建模与 UX 检查单。
- 对外承诺与内部事故复盘共用同一框架语言。

## 限制与前提

- 原则性新闻稿；操作细则分散在沙箱、auto mode、评测等文。
