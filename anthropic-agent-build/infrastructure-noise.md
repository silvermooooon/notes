# 量化智能体编程评测中的基础设施噪声

## 来源

- **原文标题**：Quantifying infrastructure noise in agentic coding evals
- **中文译标题**：量化智能体编程评测中的基础设施噪声
- **作者/出处**：Anthropic
- **发布日期**：2026-02-05
- **来源链接**：[https://www.anthropic.com/research/infrastructure-noise](https://www.anthropic.com/research/infrastructure-noise)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

SWE-bench / Terminal-Bench 等 agentic coding 榜单常以几个百分点分胜负，但 **基础设施配置差** 本身就能制造同等甚至更大的分差。Terminal-Bench 2.0 上资源最宽与最紧设置可差约 6 个百分点。Agentic eval 的运行时是解题组成部分，不是被动容器。

## 核心观点 / 方法

- 指定每任务 CPU/RAM ≠ 一致执行；K8s 把规格当硬顶时，瞬时尖峰会杀死容器，产生与模型无关的失败。
- 资源从「够稳定」加到「很宽裕」：前段主要降 infra 噪声；超过某倍数后开始**改变题目难度**（允许重依赖/暴力策略）。
- 紧限额奖励精简策略；宽限额奖励会榨资源的策略——都应测，但需在分数旁写明设定，否则不可比。

## 对构建 Agent 的实践含义

- 内部榜单必须固定并公开：CPU/RAM/超时/网络/重试策略。
- 区分「infra 失败」与「模型失败」再算分。
- 跨实验室比分前先对齐执行环境。

## 限制与前提

- 实验在其 GKE 设置上；其他编排器噪声形态可能不同。
