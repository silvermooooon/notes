# 扩展托管智能体：将“大脑”与“双手”解耦

## 来源

- **原文标题**：Scaling Managed Agents: Decoupling the brain from the hands
- **中文译标题**：扩展托管智能体：将“大脑”与“双手”解耦
- **作者/出处**：Anthropic
- **发布日期**：2026-04-08
- **来源链接**：[https://www.anthropic.com/research/managed-agents](https://www.anthropic.com/research/managed-agents)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

Harness 编码的是「模型暂时做不到的假设」，但模型一进步，这些假设会过期（例如曾为 context anxiety 加的 reset，在更新模型上变死重）。Claude Managed Agents 把 agent 虚拟化为可互换的 **session / harness / sandbox** 接口，目标是像操作系统抽象硬件一样，让实现可换而接口稳定。

## 核心观点 / 方法

### 不要养「宠物」容器

早期把 session、harness、sandbox 塞进同一容器：文件编辑快，但容器挂了就丢会话；调试要进含用户数据的壳；且假设「工作负载都在容器旁」，难以安全连客户 VPC。

### 解耦 brain / hands / session

- **Harness（脑侧循环）**：调 Claude、把工具调用路由出去；对 sandbox 像对普通工具：`execute(name, input) → string`。容器挂了 = 工具错误，可再 `provision`。
- **Session**：追加写事件日志；harness 挂了可用 `wake(sessionId)` + `getSession` 从最后事件恢复。
- **Sandbox（双手）**：执行代码/改文件；**凭证不进 sandbox**。Git 在初始化时注入 remote；MCP 经 proxy 从 vault 取 token。

### Session ≠ 上下文窗口

长任务会超过窗口。Compaction / memory / trimming 都是不可逆取舍。Managed Agents 把可恢复上下文存在 session 日志；`getEvents()` 可切片回看。Harness 负责任意上下文工程（含缓存友好排布），session 只保证耐久与可询问。

### 多脑多手

- 脑不在容器里 → 不需要沙箱的会话可先开推理，TTFT 显著下降；扩「多脑」= 起多个无状态 harness。
- 每只「手」都是同一 execute 接口：容器、手机、模拟器对 harness 无差别；脑之间还可传递 hands。

## 对构建 Agent 的实践含义

- 自建平台时优先拆：事件日志、编排循环、执行环境、凭证代理。
- Harness 策略应可随模型换代删减，不要和状态存储焊死。
- 安全边界用结构解决（token 不可达），少依赖「模型不会乱用窄权限」。

## 限制与前提

- Managed Agents 是「元 harness」：对未来具体 harness 保持开放，意见主要落在接口形状。
- 文中性能数字来自其架构演进，自建时需自行测量。
