# 用 Skills 与 MCP 服务器扩展 Claude 的能力

## 来源

- **原文标题**：Extending Claude’s capabilities with skills and MCP servers
- **中文译标题**：用 Skills 与 MCP 服务器扩展 Claude 的能力
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2025-12-19
- **来源链接**：[https://claude.com/resources/articles/extending-claude-capabilities-with-skills-mcp-servers](https://claude.com/resources/articles/extending-claude-capabilities-with-skills-mcp-servers)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

回答「Skills 与 MCP 怎么配合」：MCP 负责接到第三方工具；Skills 教 Claude **怎么用得好**。两者组合才能按团队工作流产出一致结果，而不是「有连接却乱猜」。

## 核心观点 / 方法

### 五金店类比

MCP = 货架上的材料与工具；Skill = 店员教你修柜子的流程与选料。

### 组合收益

- **发现**：先查哪类来源写进 Skill，减少乱搜。
- **编排**：多步顺序固定，避免先排版再发现缺数据。
- **表现**：定义「完成」的结构、粒度、语气。

架构上可组合：一个 Skill 编排多个 MCP；一个 MCP 支撑很多 Skill。

### 边界

MCP 内可含通用用法提示，应保持通用；Skill 负责跨服务流程与呈现。避免 MCP「返回 JSON」与 Skill「必须 markdown 表」打架。

### 案例

- 金融可比公司估值 Skill + 行情类 MCP。
- Notion Meeting Intelligence Skill + Notion MCP。

还可插件化捆绑多 Skill 与多 MCP（如数据插件）。

## 对构建 Agent 的实践含义

- 集成路线图拆成「连接」与「玩法」两条 backlog。
- 冲突指令审查列入发布检查单。

## 限制与前提

- Agent Skills 后续成为开放标准；细节见捐赠与标准站。
