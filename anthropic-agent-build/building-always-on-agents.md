# 构建始终在线的智能体

## 来源

- **原文标题**：Building always-on agents
- **中文译标题**：构建始终在线的智能体
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2026-11-13
- **来源链接**：[https://claude.com/resources/articles/building-always-on-agents](https://claude.com/resources/articles/building-always-on-agents)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

Always-on agent 给人的体验是「一直在线、会主动做事」，但实现上并不是进程永不休眠：多数时间在睡，被事件唤醒后跑一段 **run**，落盘后再睡。文章拆解支撑这种体验的五个原语，以及如何用 Messages API / Agent SDK 自建，或借助 Claude Managed Agents 托管其中难做的部分。

## 核心观点 / 方法

### 运行模型：run × session 循环

- **Run**：收到事件 → 完成任务 → 保存发生了什么。
- **Session**：该段工作里的消息与工具调用 transcript。
- 用户侧「始终在线」= 这个循环无限重复；工程侧则是事件驱动 + 短 run。

### 五个原语

1. **Event inbox（事件收件箱）**  
   不要让 webhook / 定时任务 / 后台作业各自直接调起 agent。统一写入持久 inbox（常用 DB 表），由 worker 拉取。好处：去重、崩溃可重试、避免并发跑互相踩踏。实践建议：handler 快速 ACK；inbox 为真相源；同一 inbox 同时只一个活跃 worker；尽量把积压事件 batch 进一次 run。

2. **Timers（定时器）**  
   分两类：agent 自设的 **follow-up**（例如等回复超时再催），以及固定周期的 **schedule**（日报等）。定时器存在单独 store；scheduler 到点后往 inbox 塞事件，而不是自己开 run。

3. **Memory（记忆）**  
   跨多次断裂的 run 靠记忆续上。推荐按文件/目录语义落到对象存储或 DB。原则：**只存查不回来的东西**；外部系统里已有的内容存指针。典型内容：用户指令（每次 run 加载）、用户笔记（可只加载索引）、已对用户说过的话、任务进度文件。还可加 **dreaming**：空闲时回顾会话、整理/纠错记忆。

4. **Permissions（权限）**  
   无人值守 + 持有用户权限 = 最高风险面。模式包括：凭证走代理注入、不进 sandbox；**auto mode** 用分类器拦高危动作；**deferred tool call** 把需审批的调用挂起、结束本 run，用户答复作为新事件再 resume。

5. **Outbox（发件箱）**  
   Always-on 不在前台流式「想完整条推理链」，而是交付结果。可选正式 outbox + dispatcher 做节流与失败恢复；消息过密/过稀都要用 eval 调。宜从偏安静开始，再逐步「赚」用户注意力。

### 拼在一起

Inbox 事件 → worker 开 run（新/旧 session）→ 加载记忆 → 在权限边界内行动 → 更新记忆 → 推 outbox。Run 可设 timer；用户回复再进 inbox，形成闭环。

### Managed Agents 路径

托管可覆盖记忆同步与版本、brain/hands/session 解耦带来的可靠性，以及 vault + 权限策略。仍常需自建 follow-up timer、inbox、以及按需的 outbox。

## 对构建 Agent 的实践含义

- 做「主动型」产品时，先画这五块，而不是只加 system prompt「请主动一点」。
- 并发与幂等应落在 inbox/worker，而不是塞进模型循环。
- 记忆与权限从第一天就按「无人值守」设计；否则 later 很难补。

## 限制与前提

- 文章默认讲 custom build；Managed Agents 能力会随产品迭代变化。
- Outbox / 主动推送的「合适量」高度依赖产品场景，需自建 eval。
