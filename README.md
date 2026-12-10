# notes
与 Muse 聊天整理成的文档（AI Agent 平台设计、技术笔记等）

## AI Agent 平台设计

以下文档整理自 2026-10-04 的设计讨论。按主题记录设计方向、适用边界和待确认事项，不代表已有实现。

1. [Agent Runtime SDK 与外层平台的职责边界](agent-platform/01-runtime-boundary.md)
2. [恢复语义与安全恢复点](agent-platform/02-recovery-checkpoints.md)
3. [实时事件、持久化与 SSE 重连](agent-platform/03-streaming-and-persistence.md)
4. [Redis 心跳、执行归属与接管](agent-platform/04-heartbeat-and-takeover.md)
5. [通过执行尝试隔离降低锁风险](agent-platform/05-attempt-isolation.md)——降低锁风险是明确目标；具体数据模型为待确认方案。

阅读顺序建议按上面的编号进行。其中，第四篇定义接管的需求和约束，第五篇讨论满足这些约束的一种实现方式。

## Duet VM 侧 Agent Harness

以下说明整理自近期关于 Duet 新基础架构的讨论，记录 VM 侧 Harness 的边界和交互方式，不代表已有实现。

- [Duet VM 侧 Agent Harness 设计说明](duet-vm-harness-设计说明.md)

## Anthropic / Claude Agent 构建阅读笔记

目录：[anthropic-agent-build/](anthropic-agent-build/)（50 篇中文阅读笔记 + 索引，按「怎么构建 / 协议与能力 / 评测安全」分组）。

整理自 Anthropic 与 Claude 官方文章；**不是原文转载**，完整正文请打开各篇文内来源链接。与仓库内已有的 `building-always-on-agents/`、`duet-vm-harness-设计说明.md`、`agent-platform/` 并行，不覆盖。

## 企业内部 Personal Agent 云电脑架构调研

以下文档整理自 2026-12-09 至 2026-12-10 的技术调研与企业约束讨论，梳理主流 Personal Agent 云电脑实现（Meta Muse、Grok Bot、Perplexity SPACE、Manus 等）以及 AWS / GCP、空闲挂起回收和出口凭证替换的落地推演，不代表最终实现。

- [企业内部 Personal Agent 云电脑架构调研与落地方案分析](personal-agent-cloud-computer-research.md)
