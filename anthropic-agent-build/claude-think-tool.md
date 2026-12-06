# “think” 工具：让 Claude 在复杂工具调用中停下思考

## 来源

- **原文标题**：The "think" tool: Enabling Claude to stop and think in complex tool use situations
- **中文译标题**：“think” 工具：让 Claude 在复杂工具调用中停下思考
- **作者/出处**：Anthropic
- **发布日期**：2025-03-20
- **来源链接**：[https://www.anthropic.com/research/claude-think-tool](https://www.anthropic.com/research/claude-think-tool)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

介绍名为 **think** 的工具：在已经开始生成/调用工具的过程中，给模型一个「停下来想一想」的专用槽位，处理新看到的工具结果或政策约束。它与 **extended thinking**（回应开始前的深度规划）不同。

## 核心观点 / 方法

### 何时用 think tool

- 长工具链、多步对话，需要根据**新外部信息**再推理。
- 政策密集、顺序决策、错了代价高的环境。

### 何时用 extended thinking

- 简单/非顺序工具调用，或编码/数学/物理等不以复杂工具结果为中心的任务。
- 需要在行动前做更全面的计划。

### 实现提示

- 把 think 做成普通工具：模型可写入推理草稿；内容通常不给终端用户看，但利于策略遵守与调试。
- 用基准验证收益；过度使用会加延迟与成本。
- 文首更新提示：extended thinking 已增强，部分场景官方更推荐后者——以页面更新说明为准。

## 对构建 Agent 的实践含义

- 工具环里显式留「思考步」可降胡乱连调；与 ACI 设计一致。
- 在评测中对比：无思考 / think tool / extended thinking。

## 限制与前提

- 推理深度通常弱于 extended thinking；不是替代关系。
- 产品默认是否暴露该工具随 API 版本变化。
