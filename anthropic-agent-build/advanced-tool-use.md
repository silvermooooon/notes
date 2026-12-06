# Claude 开发者平台推出高级工具调用

## 来源

- **原文标题**：Introducing advanced tool use on the Claude Developer Platform
- **中文译标题**：Claude 开发者平台推出高级工具调用
- **作者/出处**：Anthropic
- **发布日期**：2025-11-24
- **来源链接**：[https://www.anthropic.com/research/advanced-tool-use](https://www.anthropic.com/research/advanced-tool-use)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

面对成百上千工具的 agent，发布三项能力：**Tool Search Tool**（按需发现工具）、**Programmatic Tool Calling**（在代码执行环境中编排工具）、**Tool Use Examples**（用示例教正确用法，而不只靠 JSON Schema）。

## 核心观点 / 方法

### Tool Search

- 痛点：多 MCP 时定义可占 5万–10万+ token；近名工具易选错。
- 做法：多数工具 `defer_loading: true`，先只见搜索工具 + 少数常驻工具；搜到再展开完整定义。
- 据文中内部数据可大幅降 token（例：约 85%），并提升大工具库上的正确率；不破坏对 system/核心工具的 prompt cache。
- 适合：定义 >10K token、多服务器、选错率高；工具很少且每轮都用则收益有限。

### Programmatic Tool Calling

- 痛点：中间结果灌进上下文；每调一次工具一轮推理。
- 做法：模型写 Python，在沙箱里循环/过滤/聚合，只把最终输出回模型（如预算合规检查例子）。
- 收益：token、延迟、编排准确性；Excel 类「上千行」场景为例。

### Tool Use Examples

Schema 说不清可选参数组合与约定；用通用示例格式示范正确调用。

## 对构建 Agent 的实践含义

- 工具一多就上 defer + search；编排逻辑能下沉代码就不要用自然语言反复拧。
- 为每个复杂工具准备「好例子」资产。

## 限制与前提

- 搜索多一步有延迟；需权衡。
- 代码执行要沙箱与配额。
