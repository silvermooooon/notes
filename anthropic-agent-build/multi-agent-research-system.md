# 我们如何构建多智能体研究系统

## 来源

- **原文标题**：How we built our multi-agent research system
- **中文译标题**：我们如何构建多智能体研究系统
- **作者/出处**：Anthropic
- **发布日期**：2025-06-13
- **来源链接**：[https://www.anthropic.com/research/multi-agent-research-system](https://www.anthropic.com/research/multi-agent-research-system)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

解构 Claude Research 背后的多 agent 系统：主 agent 规划与综合，子 agent 在独立上下文并行探索后压缩回传。适合 breadth-first  enumeration 类问题；内部评测相对单 agent 有大幅提升。作者强调多 agent 的价值很大程度来自**愿意花足够 token 把搜索做透**，以及压缩与关注点分离。

## 核心观点 / 方法

### 架构直觉

研究 = 压缩。子 agent 自带窗口并行探不同方向，只把高价值 token 交还 lead；不同提示/工具/轨迹降低路径依赖。类比：个体智力有限时，协调的群体更强。

### 何时划算

多独立子问题可并行（例：列出一篮子公司的董事会成员）。强耦合、必须逐步依赖的推理不一定先上多 agent。

### 工程要点

- 子 agent 专用化；返回必须摘要，禁止回灌脏全文。
- 去重、引用、预算与停止条件是一阶问题。
- 成本：token 与延迟上升；要用产品层预算显式管理。
- 内部数字（如相对 Opus 单 agent 的提升比例、BrowseComp 方差解释）以原文图表为准，外推需自测。

## 对构建 Agent 的实践含义

- 调研/尽调类产品：主从 + 并行检索是强基线。
- 先保证子任务可并行且 outcome 可合并，再加工人数。
- 与 context engineering 文一致：子上下文是控制 rot 的手段。

## 限制与前提

- 系统随产品迭代；今日 Research UI 可能与 2025-06 描述有差异。
- 多 agent 失败模式（矛盾结论、重复劳动）需单独 grader。
