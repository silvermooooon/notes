# 推出计算机使用、新版 Claude 3.5 Sonnet 与 Claude 3.5 Haiku

## 来源

- **原文标题**：Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku
- **中文译标题**：推出计算机使用、新版 Claude 3.5 Sonnet 与 Claude 3.5 Haiku
- **作者/出处**：Anthropic
- **发布日期**：2024-10-22
- **来源链接**：[https://www.anthropic.com/news/3-5-models-and-computer-use](https://www.anthropic.com/news/3-5-models-and-computer-use)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

同日三项发布：升级版 Claude 3.5 Sonnet、新模型 Claude 3.5 Haiku，以及公开测试的 **computer use**——模型可根据截图发出键鼠类动作，操作并非为 API 设计的软件。这是 GUI agent 进入主产品叙事的起点。

## 核心观点 / 方法

### Computer use

- 形态：截图进模型 → 返回动作工具调用 → 宿主执行 → 再截图。
- 价值：覆盖遗留桌面/网页流程，无需先造 API。
- 安全：强调提示注入与误操作风险；建议隔离环境、人类监督、限制账户权限。

### 模型侧

文中给出当时编码与 agent 工作流相关的评测进步（具体数字见原文）。Haiku 定位更低延迟/成本的快速路径。

## 对构建 Agent 的实践含义

- 把「无 API 系统」纳入 agent 路线图时，computer use 是合法选项，但要从第一天设计沙箱。
- 后续必读：developing-computer-use、2026 computer/browser 最佳实践、dispatch。

## 限制与前提

- 2024 beta；多动作/轮次、browser 结构定位、HIPAA 资格等为后续演进。
