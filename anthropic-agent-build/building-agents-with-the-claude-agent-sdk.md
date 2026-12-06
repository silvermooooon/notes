# 用 Claude Agent SDK 构建智能体

## 来源

- **原文标题**：Building agents with the Claude Agent SDK
- **中文译标题**：用 Claude Agent SDK 构建智能体
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2025-09-29
- **来源链接**：[https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

原 Claude Code SDK 更名为 **Claude Agent SDK**：同一套「给 Claude 一台电脑」的 harness，可支撑金融、助理、客服、深度研究等非编码 agent。核心循环：**收集上下文 → 行动 → 校验 → 重复**。

## 核心观点 / 方法

### 设计原则

程序员日常工具（找文件、编辑、lint、运行、调试）经终端交给模型后，同样工具面也能做 CSV/可视化/指标等通用数字工作。

### 收集上下文

- **Agentic search + 文件系统**：目录结构本身即上下文工程；大文件用 grep/tail 等由模型决定加载方式。
- **语义搜索**：更快但更糊、难维护；建议先 agentic search，有速度/多样性需求再加。
- **Subagents**：并行 + 隔离上下文，只把相关摘要交回编排者。
- **Compaction**：临近上限自动摘要，避免硬撞墙。

### 行动

- **Tools**：主动作，须刻意设计（见 writing tools 文）。
- **Bash/脚本**：通用灵活度（如下载 PDF 再解析）。
- **代码生成**：精确、可组合；文件创作类能力常靠写 Python 生成 Office 文档。
- **MCP**：标准化接入 Slack/GitHub 等，少写胶水与 OAuth。

### 校验

- 规则/lint（强类型反馈优于弱反馈）。
- 视觉反馈（截图/渲染，可经 Playwright 类 MCP）。
- LLM-as-judge：模糊准则时可用，但鲁棒性与延迟差，适合「多一点性能就值」的场景。

### 改进提问清单

误解任务？→ 改搜索 API 结构。反复失败？→ 工具层加形式规则。无法自愈？→ 给更有用/更有创意的工具。加功能后不稳？→ 按真实用量建 eval 集。

## 对构建 Agent 的实践含义

- 新产品 agent 先实现完整「搜集–行动–校验」环，再堆业务工具。
- SDK 迁移按官方 migrate 指南；能力以当前文档为准。

## 限制与前提

- 文章偏最佳实践总览；权限、沙箱、托管见安全与 Managed Agents 专题。
