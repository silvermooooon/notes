# 为 Claude 带来记忆

## 来源

- **原文标题**：Bringing memory to Claude
- **中文译标题**：为 Claude 带来记忆
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2025-09-11
- **来源链接**：[https://claude.com/resources/articles/memory](https://claude.com/resources/articles/memory)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

Claude 应用级 **memory**：跨对话记住用户与团队的工作上下文与偏好，减少重复说明。功能可选、可查看编辑；提供 **Incognito** 聊天（不进历史、不写入记忆）。先面向 Team/Enterprise，后扩展到 Pro/Max 等（文中有滚动更新说明）。

## 核心观点 / 方法

### 产品设计选择

- 偏「工作记忆」：流程、客户、项目规格、优先级，而非无边界的生活日记。
- **Project 作用域隔离**：各项目独立记忆，降低串味与机密混用。
- 企业管理员可关闭组织级记忆。
- 上线前针对敏感 wellbeing 等场景做安全测试，抑制有害强化与越狱辅助等失败模式。

### 与研究向 memory 的关系

消费产品记忆强调 UX 控制与隔离；研究文 *components of agent memory* 更谈 notes、dreaming、salience。自建 always-on agent 时两者都要参考：产品控件 + 工程表示。

## 对构建 Agent 的实践含义

- 自建记忆：可选、可导出/删除、按工作区隔离、提供隐身模式。
- 安全评测应覆盖「记忆是否强化不良模式」。

## 限制与前提

- 计划名称（Max/Ultra 等）有 editor’s note；以当前账户设置为准。
