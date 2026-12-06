# 面向长时应用开发的 Harness 设计

## 来源

- **原文标题**：Harness design for long-running application development
- **中文译标题**：面向长时应用开发的 Harness 设计
- **作者/出处**：Anthropic
- **发布日期**：2026-03-24
- **来源链接**：[https://www.anthropic.com/research/harness-design-long-running-apps](https://www.anthropic.com/research/harness-design-long-running-apps)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

作者把「前端设计质量」与「无人值守做完整应用」两个问题打通：在早期 frontend skill / 长跑 coding harness 触顶后，借鉴 GAN 思路引入 **生成器 + 评估器**，并把主观品味落成可打分标准；再叠 planner，形成 **planner–generator–evaluator** 三 agent，支撑数小时自主全栈开发。

## 核心观点 / 方法

### 朴素长跑为何翻车

- 上下文变满后连贯性下降；部分模型有 **context anxiety**，预感触顶就草草收工。
- **Context reset**（清空窗口 + 结构化交接）不同于 compaction（原地摘要续跑）：reset 给干净白板，但交接物必须够用。
- 仅靠「拆任务 + 交接」仍会偏轨。

### 评估器把品味变成标准

为可靠打分，先把「好设计吗」拆成可评定准则，再让 evaluator 对 generator 产出打分/反馈，形成对抗式改进环。

### 三 agent 架构

1. **Planner**：把产品规格拆成可啃块，产出结构化计划（文末附录有示例）。
2. **Generator**：按块实现。
3. **Evaluator**：按准则验收，驱动返工。

承接先前 harness 教训：可处理的 chunk + session 间结构化工件交接。

### 模型进步后要「减负再加码」

新模型落地时，重新审视 harness：拆掉不再承重的脚手架，再加以前做不到的能力。有趣组合空间会移动而不是消失。

## 对构建 Agent 的实践含义

- 长跑应用开发：单独做「品味/正确性」评估环，不要只靠生成 agent 自评。
- 对易焦虑模型优先 reset+交接；换代后 A/B 是否还能去掉。
- 把验收标准写进工件，而不是口头「做得好看点」。

## 限制与前提

- 方法在「主观设计」与「可验证正确性」两域都试过，但换领域仍需重做准则。
- 编排复杂、token 与延迟开销真实存在。
