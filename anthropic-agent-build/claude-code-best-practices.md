# Claude Code：智能体式编程最佳实践

## 来源

- **原文标题**：Claude Code: Best practices for agentic coding
- **中文译标题**：Claude Code：智能体式编程最佳实践
- **作者/出处**：Anthropic
- **发布日期**：2025-04-18
- **来源链接**：[https://www.anthropic.com/research/claude-code-best-practices](https://www.anthropic.com/research/claude-code-best-practices)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

该博客曾系统整理 Claude Code 的 agentic coding 用法，但页面已声明：**内容迁至官方文档，博客不再维护**。本笔记保留历史坐标与主题地图，日常操作请以 docs 现行「Best practices」为准。

## 核心观点 / 方法（主题地图）

原系列通常覆盖这些实践簇（名称以现行文档为准）：

1. **项目记忆**：`CLAUDE.md` / 规则文件写清环境、命令、规范与禁忌。
2. **权限与安全**：默认确认、沙箱、何时允许更宽自主。
3. **工作流**：探索 → 计划 → 实现 → 验证 → 提交；大改动先计划。
4. **测试驱动**：先写或先约定失败用例，再让 agent 改到绿。
5. **扩展**：MCP、斜杠命令、子 agent、hooks。
6. **长任务**：进度文件、拆分 scope、避免一次性「做完整个产品」。

## 对构建 Agent 的实践含义

- 团队内部链接应指向 **docs**，博客只作考古与引用历史。
- 组织级采用仍可参考 scaling-agentic-coding 文的落地方法（试点、`CLAUDE.md` 治理、度量）。

## 限制与前提

- 命令、UI、默认权限可能已变；任何复制粘贴的旧命令都需在现行文档核实。
