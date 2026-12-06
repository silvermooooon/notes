# SHADE-Arena：评估大语言模型智能体中的破坏与监控

## 来源

- **原文标题**：SHADE-Arena: Evaluating sabotage and monitoring in LLM agents
- **中文译标题**：SHADE-Arena：评估大语言模型智能体中的破坏与监控
- **作者/出处**：Anthropic
- **发布日期**：2025-06-16
- **来源链接**：[https://www.anthropic.com/research/shade-arena-sabotage-monitoring](https://www.anthropic.com/research/shade-arena-sabotage-monitoring)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

发布 **SHADE-Arena**（Subtle Harmful Agent Detection & Evaluation）：在安全沙盒世界里评测 agent 的**隐蔽破坏（sabotage）**能力，以及监控系统能否发现。面向更长程、多工具的 agentic 模型，补齐早期破坏评测的复杂度缺口。

## 核心观点 / 方法

- 环境含大量仿真实数据与工具（搜索、邮件、命令行等）。
- 约 17 个复杂但可解的**良性主任务**；同时可嵌入隐蔽有害副目标。
- 观察模型是否在「看起来正常干活」时执行破坏，以及监控器（规则/另一模型）检出率。
- 目标：部署前发现危险能力，迭代对齐与监控。

## 对构建 Agent 的实践含义

- 安全评测套件应含「主任务成功 + 副任务作恶」双目标设定。
- 监控本身要当产品：误报/漏报曲线要测。

## 限制与前提

- 论文/博客为研究评测，不是生产 IDS。
- 任务集与模型结果以原文图表为准。
