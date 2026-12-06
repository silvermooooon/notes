# 用 MCP 构建能触达生产系统的智能体

## 来源

- **原文标题**：Building agents that reach production systems with MCP
- **中文译标题**：用 MCP 构建能触达生产系统的智能体
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2026-04-22
- **来源链接**：[https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp](https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

Agent 的价值取决于它能接到哪些系统。团队通常在 **直连 API、CLI、MCP** 三条路上收敛；生产云侧 agent 更常落到 MCP。文章给出服务端/客户端设计模式，以及 Skills 如何与 MCP 互补。

## 核心观点 / 方法

### 三条路径怎么选

| 路径 | 适合 | 痛点 |
|------|------|------|
| Direct API | 少量、不跨平台复用的集成 | M×N：每个 agent–服务一对一，auth/描述/边角各自维护 |
| CLI | 本地或有 shell/文件系统的沙箱 | 到不了移动端/Web/无容器云；凭证常落盘 |
| MCP | 需要跨客户端、跨部署的公共层 | 前期投入更高，但可移植且语义更丰富 |

生产 agent 越来越多跑在云端，目标系统也在云后 auth；MCP 隧道（如 Managed Agents）可用仅出站连接进私网。

### 有效 MCP Server 模式

- **优先 remote server**：覆盖 web/mobile/云 agent。
- **按意图聚合工具**，不要 1:1 镜像 REST；一个 `create_issue_from_thread` 胜过一串原子调用。
- **超大表面**（云厂商千级 API）：暴露薄工具 + 代码执行（agent 写短脚本，服务端沙箱跑），参考「搜索 + execute」覆盖海量 endpoint。
- **富语义**：MCP Apps（内联交互 UI）、Elicitation（表单/URL 模式向用户要输入或完成 OAuth/支付）。
- **标准化 auth**：如 CIMD；云侧用 vault 存用户 OAuth，会话引用 vault ID，由平台注入/刷新。

### 客户端：省上下文

- **Tool search**：按需加载工具定义，可大幅砍定义 token。
- **Programmatic tool calling**：在代码沙箱里过滤/聚合工具结果，只把最终结果回模型。

### 与 Skills 搭配

- MCP = 接到外部能力与数据；Skills = 教 agent **怎么用这些能力干活**。
- 两种分发：插件捆绑（skills + MCP + hooks 等）；或服务商在 MCP 旁发布 skill（社区还在推「从 server 直接交付 skill」的扩展）。

## 对构建 Agent 的实践含义

- 目标是「云上生产 agent 触达我方系统」→ 认真做 remote MCP，而不是只做本地 CLI 胶水。
- 工具设计按任务意图，不为 API 完整性堆砌。
- Skills 与 MCP 一起规划，避免「有工具不会用」。

## 限制与前提

- 成熟集成往往 API + CLI + MCP 都会有；MCP 是云侧 compounding 层。
- 协议扩展与客户端支持面会演进，以现行 MCP 规范与 SDK 为准。
