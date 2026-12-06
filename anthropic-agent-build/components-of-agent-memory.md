# 智能体记忆的组成要素

## 来源

- **原文标题**：The components of agent memory
- **中文译标题**：智能体记忆的组成要素
- **作者/出处**：Anthropic
- **发布日期**：2026-11-06
- **来源链接**：[https://www.anthropic.com/research/components-of-agent-memory](https://www.anthropic.com/research/components-of-agent-memory)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

把「agent memory」定义为：来自经验（与用户交互、任务过程）并跨 session 保留、可供后续读取的知识——区别于改权重、单次对话 in-context learning，以及 compaction。文章用人类海马体巩固作类比，提出 **session 日志打标 / 写 memory notes** 与离线 **dreaming** 的分工，并用 CL-Bench、Pokémon 等评测说明各组件贡献。

## 核心观点 / 方法

### Memory 是对未来需求的预测

写下一条规则 = 预测未来 session 还会用到。好的记忆不是「什么都存」，而是存 **游戏/环境本身不会每步再告诉你的东西**（策略、已验证规则、陷阱），对可从当前状态直接读出的信息存档反而有害。

### 在线：salience 与 notes

- 会话中可给重要事件打标，或写入 memory store（如笔记文件夹）。
- 模型对 salience 的判断随能力提升：旧模型易「什么都记」导致目录爆炸、过期信息干扰；新模型倾向少而精的文件与全局索引。

### 离线：dreaming

参考 sleep-time compute：在交互间隙用算力回放日志，纠错、合并笔记、生成新表示、预加载未来 session 可能需要的内容。Dreaming 是维护记忆卫生的主要机制之一，但有成本，需按变更频率/访问热度调 cadence。

### 评测中的学习闭环

在 CL-Bench 类任务上，能「关闭学习环」的模型会：记录失败 → 提出假设 → 验证 → 写成带证据的规则。较弱模型停在零散猜测。有记忆的系统相对无状态基线有明显收益。

### 表示 vs 搜索

可用 wiki 式结构化表示 + transcript 搜索组合。表示需持续算力维护，否则错误与幻觉会累积。

## 对构建 Agent 的实践含义

- Always-on / 长任务 agent：区分「运行日志」与「可复用记忆」；不要把完整 transcript 当唯一记忆。
- 引导模型写「规则 + 如何知道其为真 + 已知陷阱」，而不是流水账。
- 安排 dreaming 作业修漂移；对易变信息提高回顾优先级。

## 限制与前提

- 没有模型能完美预知未来需要什么；salience 总会有漏与误。
- Dreaming 与维护表示都消耗算力，全量持续校验通常不现实。
- 文中评测与模型代号随时间变化，读笔记时应回看原文图表与最新模型行为。
