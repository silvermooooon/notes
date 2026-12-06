# 面向长时运行智能体的有效 Harness

## 来源

- **原文标题**：Effective harnesses for long-running agents
- **中文译标题**：面向长时运行智能体的有效 Harness
- **作者/出处**：Anthropic
- **发布日期**：2025-11-26
- **来源链接**：[https://www.anthropic.com/research/effective-harnesses-for-long-running-agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

长跑 agent 必须跨多个上下文窗口工作，而新窗口默认失忆。文章给出在 Claude Agent SDK 上验证过的两件套：**initializer agent** 首次搭环境，**coding agent** 之后每 session 只做增量并留下干净工件——灵感来自倒班工程师如何交接。

## 核心观点 / 方法

### 失败模式

1. **一次想做完**：做到一半上下文耗尽，下一位只能猜；compaction 也不总能交出清晰指令。
2. **过早宣告完工**：已有部分功能后，后来的实例「看看差不多了」就停。

### Initializer

首 session 专用 prompt：写 `init.sh`、进度日志（如 `claude-progress.txt`）、初始 git commit；并写出完整 **feature list**（例中 claude.ai clone 可拆 200+ 条），初始全标 failing。用 JSON 等比 Markdown 更不易被模型乱改删。强烈禁止为「好看」删测试/需求项。

### Coding agent 每班

- 一次只做一个 feature。
- 结束后环境应像可合入 main：少重大 bug、整齐、有文档。
- 用描述性 commit + 进度文件摘要；便于 git 回滚。
- **测试**：显式要求用浏览器自动化等做端到端，而不是只跑单测/curl 就标过。
- 开场固定「找北」步骤：`pwd`、读 git log 与进度、读 feature list 选最高优先未完成项；先跑基本 E2E 确认没被上一位弄坏，再开新功能。

### 开放问题

是否总用单一通才 coding agent，还是测试/QA/清理等专用 agent 更好；以及如何把 web 全栈经验推广到科研、金融建模等。

## 对构建 Agent 的实践含义

- 长跑产品：投资「环境脚手架 + 失败清单 + 每班清洁度」，比加长单次窗口更有效。
- Feature list 要机器可更新状态、人/模型难偷偷砍范围。
- E2E 工具是 harness 一等公民。

## 限制与前提

- Demo 偏全栈 web；其他领域需重做 oracle 与 feature 形态。
- 浏览器自动化与视觉仍有盲区（如某些原生 modal）。
