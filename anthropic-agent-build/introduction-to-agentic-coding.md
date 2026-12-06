# 智能体式编程入门

## 来源

- **原文标题**：Introduction to agentic coding
- **中文译标题**：智能体式编程入门
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2025-10-30
- **来源链接**：[https://claude.com/resources/articles/introduction-to-agentic-coding](https://claude.com/resources/articles/introduction-to-agentic-coding)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

面向开发者介绍 **agentic coding**：AI 从补全/聊天建议，演进为能读整库、跑测试、多文件改到目标完成的自主执行器；并以 Claude Code 为落地示例。

## 核心观点 / 方法

### 三代工具对照

- **补全**：当前文件/邻近上下文，适合样板与局部模式；看不清跨服务影响。
- **对话聊天**：粘贴片段做分析与迭代澄清；多文件重构时人工搬运成本爆炸。
- **Agentic coding**：项目级上下文 → 规划 → 跨文件实现 → 用环境反馈迭代；人的角色偏向审计划与批改动。

### Claude Code 要点

- 终端内直接对项目目录工作；可跑包管理、测试、git、dev server。
- 默认改文件前征求批准。
- 可用 MCP 接入更多开发工具上下文。
- 文中引用客户案例（如大规模库上的长时间自主实现）说明潜力——具体指标以原文为准。

## 对构建 Agent 的实践含义

- 内部平台若只提供「聊天贴代码」，会卡在编排层；需要文件/壳/测试闭环。
- 权限模型（先展示 diff 再写）是采用门槛，不是可选装饰。

## 限制与前提

- 入门向文章，深度工程细节见 best practices / harness 文。
- 客户数字是宣传性案例，迁移时要自己测。
