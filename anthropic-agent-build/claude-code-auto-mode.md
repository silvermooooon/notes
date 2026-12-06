# 我们如何打造 Claude Code 自动模式：更安全地跳过权限确认

## 来源

- **原文标题**：How we built Claude Code auto mode: a safer way to skip permissions
- **中文译标题**：我们如何打造 Claude Code 自动模式：更安全地跳过权限确认
- **作者/出处**：Anthropic
- **发布日期**：2026-03-25
- **来源链接**：[https://www.anthropic.com/research/claude-code-auto-mode](https://www.anthropic.com/research/claude-code-auto-mode)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

Claude Code 默认逐步审批会安全但易 **approval fatigue**（文称约 93% 会被点过）；沙箱安全但维护成本高；`--dangerously-skip-permissions` 零摩擦但不安全。**Auto mode** 用基于模型的分类器代劳审批：拦住与用户意图不符的危险动作，其余放行。

## 核心观点 / 方法

### 两层防御

1. **输入层**：服务端 prompt-injection probe 扫描工具输出（读文件、网页、壳输出等），可疑则在进入上下文前加警告，要求锚定用户原意。
2. **行动层**：分类器审查拟执行的高风险动作，危险则阻断并迫使改安全路径；最关键决策仍可回人审。

### 设计动机

内部事故日志显示「过eager」比「恶意」更常见。目标是夹在「全手动」与「全开」之间的可维护中间态。

## 对构建 Agent 的实践含义

- Always-on / 编码 agent：复制「读侧注入探针 + 写侧动作分类」结构。
- 不要把 skip-permissions 当默认生产配置。

## 限制与前提

- 分类器会有漏报/误报；需持续评测。
- 启用步骤见官方 docs。
