# Anthropic / Claude：Agent 构建相关阅读笔记

本目录是对 Anthropic 与 Claude 官方文章的**中文阅读笔记**，按「怎么构建 / 协议与能力 / 评测安全」三组整理，共 **50** 篇。

**不是原文转载。** 笔记用自己的话重述结构、论点与做法，便于直接打开查阅；完整正文请打开各篇文内的「来源链接」。若需引用原文，请以官方页面为准。

> 说明：仓库根目录可能已有你自己的 `building-always-on-agents/` 等笔记；本目录另有一篇整理稿 [`building-always-on-agents.md`](building-always-on-agents.md)，互不覆盖。本目录路径为 `anthropic-agent-build/`，与根目录现有笔记并行。

精选自 Anthropic / Claude 官方技术文章（整理于 2026-12-06）。组内按日期从新到旧。

---

## 怎么构建：方法、架构与工程实践

- 2026-11-13 | [构建始终在线的智能体](building-always-on-agents.md) | [原文](https://claude.com/resources/articles/building-always-on-agents)
- 2026-11-06 | [智能体记忆的组成要素](components-of-agent-memory.md) | [原文](https://www.anthropic.com/research/components-of-agent-memory)
- 2026-08-20 | [用计算机使用、Skills API 与 Files API 构建生产级智能体](computer-use-skills-api-files-api.md) | [原文](https://claude.com/resources/articles/computer-use-skills-api-files-api)
- 2026-08-13 | [新兴多智能体系统中的模式与问题](multiagent-systems.md) | [原文](https://www.anthropic.com/research/multiagent-systems)
- 2026-04-22 | [用 MCP 构建能触达生产系统的智能体](building-agents-that-reach-production-systems-with-mcp.md) | [原文](https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp)
- 2026-04-08 | [扩展托管智能体：将“大脑”与“双手”解耦](managed-agents.md) | [原文](https://www.anthropic.com/research/managed-agents)
- 2026-03-24 | [面向长时应用开发的 Harness 设计](harness-design-long-running-apps.md) | [原文](https://www.anthropic.com/research/harness-design-long-running-apps)
- 2026-03-23 | [面向科学计算的长时运行 Claude](long-running-claude.md) | [原文](https://www.anthropic.com/research/long-running-claude)
- 2026-03-05 | [Skills 说明：Skills 与提示、Projects、MCP 及子智能体的比较](skills-explained.md) | [原文](https://claude.com/resources/articles/skills-explained)
- 2026-02-05 | [用一组并行 Claude 构建 C 编译器](building-c-compiler.md) | [原文](https://www.anthropic.com/research/building-c-compiler)
- 2025-11-26 | [面向长时运行智能体的有效 Harness](effective-harnesses-for-long-running-agents.md) | [原文](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- 2025-10-30 | [智能体式编程入门](introduction-to-agentic-coding.md) | [原文](https://claude.com/resources/articles/introduction-to-agentic-coding)
- 2025-10-15 | [如何在工程组织中规模化智能体式编程](scaling-agentic-coding.md) | [原文](https://claude.com/resources/articles/scaling-agentic-coding)
- 2025-09-29 | [面向 AI 智能体的有效上下文工程](effective-context-engineering-for-ai-agents.md) | [原文](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- 2025-09-29 | [用 Claude Agent SDK 构建智能体](building-agents-with-the-claude-agent-sdk.md) | [原文](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)
- 2025-09-11 | [为智能体编写高效工具——也借助智能体](writing-tools-for-agents.md) | [原文](https://www.anthropic.com/research/writing-tools-for-agents)
- 2025-06-13 | [我们如何构建多智能体研究系统](multi-agent-research-system.md) | [原文](https://www.anthropic.com/research/multi-agent-research-system)
- 2025-05-22 | [Anthropic API 上构建智能体的新能力](agent-capabilities-api.md) | [原文](https://claude.com/resources/articles/agent-capabilities-api)
- 2025-04-18 | [Claude Code：智能体式编程最佳实践](claude-code-best-practices.md) | [原文](https://www.anthropic.com/research/claude-code-best-practices)
- 2025-03-20 | [“think” 工具：让 Claude 在复杂工具调用中停下思考](claude-think-tool.md) | [原文](https://www.anthropic.com/research/claude-think-tool)
- 2024-12-19 | [构建高效智能体](building-effective-agents.md) | [原文](https://www.anthropic.com/research/building-effective-agents)

## 协议与能力：MCP、Skills、工具调用、计算机使用

- 2026-11-24 | [MCP 服务器现可随 Claude 分发 Skills、运行任务等更多能力](skills-over-mcp-tasks-and-more.md) | [原文](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)
- 2026-10-22 | [向 Agentic AI Foundation 捐赠 Agent Skills](donating-agent-skills-to-the-agentic-ai-foundation.md) | [原文](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)
- 2026-05-13 | [用 Claude 进行计算机与浏览器使用的最佳实践](best-practices-for-computer-and-browser-use-with-claude.md) | [原文](https://claude.com/resources/articles/best-practices-for-computer-and-browser-use-with-claude)
- 2026-03-23 | [让 Claude 在你的电脑上工作](dispatch-and-computer-use.md) | [原文](https://claude.com/resources/articles/dispatch-and-computer-use)
- 2025-12-19 | [用 Skills 与 MCP 服务器扩展 Claude 的能力](extending-claude-capabilities-with-skills-mcp-servers.md) | [原文](https://claude.com/resources/articles/extending-claude-capabilities-with-skills-mcp-servers)
- 2025-12-09 | [捐赠模型上下文协议（MCP）并成立 Agentic AI Foundation](donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation.md) | [原文](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation)
- 2025-11-24 | [Claude 开发者平台推出高级工具调用](advanced-tool-use.md) | [原文](https://www.anthropic.com/research/advanced-tool-use)
- 2025-11-04 | [基于 MCP 的代码执行：构建更高效的智能体](code-execution-with-mcp.md) | [原文](https://www.anthropic.com/research/code-execution-with-mcp)
- 2025-10-31 | [什么是模型上下文协议？把 AI 连接到你的世界](what-is-model-context-protocol.md) | [原文](https://claude.com/resources/articles/what-is-model-context-protocol)
- 2025-10-16 | [用 Agent Skills 为智能体装备真实世界能力](equipping-agents-for-the-real-world-with-agent-skills.md) | [原文](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)
- 2025-10-16 | [推出 Agent Skills](skills.md) | [原文](https://claude.com/resources/articles/skills)
- 2025-09-11 | [为 Claude 带来记忆](memory.md) | [原文](https://claude.com/resources/articles/memory)
- 2025-06-26 | [Desktop Extensions：为 Claude Desktop 一键安装 MCP 服务器](desktop-extensions.md) | [原文](https://www.anthropic.com/research/desktop-extensions)
- 2025-06-18 | [Claude Code 中的远程 MCP 支持](claude-code-remote-mcp.md) | [原文](https://claude.com/resources/articles/claude-code-remote-mcp)
- 2024-11-25 | [推出模型上下文协议（MCP）](model-context-protocol.md) | [原文](https://www.anthropic.com/news/model-context-protocol)
- 2024-10-22 | [推出计算机使用、新版 Claude 3.5 Sonnet 与 Claude 3.5 Haiku](3-5-models-and-computer-use.md) | [原文](https://www.anthropic.com/news/3-5-models-and-computer-use)
- 2024-10-22 | [开发计算机使用模型](developing-computer-use.md) | [原文](https://www.anthropic.com/news/developing-computer-use)
- 2024-09-19 | [推出上下文检索（Contextual Retrieval）](contextual-retrieval.md) | [原文](https://www.anthropic.com/research/contextual-retrieval)
- 2024-05-30 | [Claude 现可使用工具](tool-use-ga.md) | [原文](https://claude.com/resources/articles/tool-use-ga)

## 评测、安全与权限：构建时需要一并考虑

- 2026-12-03 | [用蜜标（honeytoken）约束 AI 智能体](honeytokens.md) | [原文](https://www.anthropic.com/research/honeytokens)
- 2026-04-09 | [实践中的可信智能体](trustworthy-agents.md) | [原文](https://www.anthropic.com/research/trustworthy-agents)
- 2026-03-25 | [我们如何打造 Claude Code 自动模式：更安全地跳过权限确认](claude-code-auto-mode.md) | [原文](https://www.anthropic.com/research/claude-code-auto-mode)
- 2026-02-18 | [实践中衡量 AI 智能体自主性](measuring-agent-autonomy.md) | [原文](https://www.anthropic.com/research/measuring-agent-autonomy)
- 2026-02-05 | [量化智能体编程评测中的基础设施噪声](infrastructure-noise.md) | [原文](https://www.anthropic.com/research/infrastructure-noise)
- 2026-01-09 | [揭开 AI 智能体评测的面纱](demystifying-evals-for-ai-agents.md) | [原文](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- 2025-10-20 | [超越权限提示：让 Claude Code 更安全、更自主](claude-code-sandboxing.md) | [原文](https://www.anthropic.com/research/claude-code-sandboxing)
- 2025-08-04 | [我们开发安全可信智能体的框架](our-framework-for-developing-safe-and-trustworthy-agents.md) | [原文](https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents)
- 2025-06-20 | [智能体未对齐：大语言模型如何可能成为内部威胁](agentic-misalignment.md) | [原文](https://www.anthropic.com/research/agentic-misalignment)
- 2025-06-16 | [SHADE-Arena：评估大语言模型智能体中的破坏与监控](shade-arena-sabotage-monitoring.md) | [原文](https://www.anthropic.com/research/shade-arena-sabotage-monitoring)
