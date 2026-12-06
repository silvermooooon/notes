# 用一组并行 Claude 构建 C 编译器

## 来源

- **原文标题**：Building a C compiler with a team of parallel Claudes
- **中文译标题**：用一组并行 Claude 构建 C 编译器
- **作者/出处**：Anthropic
- **发布日期**：2026-02-05
- **来源链接**：[https://www.anthropic.com/research/building-c-compiler](https://www.anthropic.com/research/building-c-compiler)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

「Agent teams」实验：多实例 Claude 在共享代码库上**无主动人工干预**地并行工作。压测任务——从零写 Rust 实现的 C 编译器并编译 Linux kernel。约 2000 次 Claude Code session、约 $20k API，产出约 10 万行、可在 x86/ARM/RISC-V 上构建 Linux 6.9 的编译器。重点不在编译器本身，而在长跑自主团队的 harness：测试如何盯梢、工作如何并行、天花板在哪。

## 核心观点 / 方法

### 单 agent 不够「一直干」

Claude Code 默认会停下来等人。作者用类 Ralph 的外层循环：做完立刻接下一件；容器里跑，不要在本机裸跑。Prompt 要求拆小、追踪进度、持续到「完美」（循环本身不结束）。

### 并行：专用容器 + git 锁

- 裸 git upstream；每 agent 一 Docker，clone 到本地 workspace，完成后 push。
- **任务锁**：在 `current_tasks/` 写文本文件占坑；git 同步逼第二个 agent 换题。
- 工作完 pull/merge/push/解锁；冲突频繁但模型通常能处理。
- 早期原型：**无编排 agent、无高级目标管理、agent 间几乎无其他通信**。

### 测试当监工

无人值守时，测试是轨道。需要能自动判定对错的 oracle；否则易「测试绿了就以为完事」。作者结合渗透测试背景，警告：完全自主开发容易在质量与安全上自欺。

### 收益与上限

并行解决「一次只能干一件」与可专业化（有人写功能、有人盯文档/质量）。天花板包括：协调开销、合并冲突、缺少人类实时质量门禁、对「看起来能过测」的过度信任。

## 对构建 Agent 的实践含义

- 大而可分解工程：git 工作区隔离 + 任务锁 + 无限续跑循环是可用最小集。
- 把预算花在可自动验证的验收上，而不是更多并行实例。
- 生产部署仍需人类核实策略；自主 ≠ 可上线。

## 限制与前提

- 研究原型；成本与失败模式需自行评估。
- 作者对「程序员部署自己从未验证过的软件」表示不安——治理问题与能力问题同等重要。
