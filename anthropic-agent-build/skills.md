# 推出 Agent Skills

## 来源

- **原文标题**：Introducing Agent Skills
- **中文译标题**：推出 Agent Skills
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2025-10-16
- **来源链接**：[https://claude.com/resources/articles/skills](https://claude.com/resources/articles/skills)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

产品发布 Agent Skills：用文件夹打包说明、脚本与资源，Claude 仅在任务相关时加载，从而把通才模型特化为「会你们家流程」的专才。可用于 Claude 应用、Claude Code 与 API；后续补充了组织管理、合作伙伴目录，并发布为跨平台开放标准。

## 核心观点 / 方法

### 工作方式

工作时扫描已安装 Skills → 匹配则按需加载最小必要内容（progressive disclosure）。特性概括为：

- **Composable**：多 Skill 可叠用，由模型协调；
- **Portable**：同一格式跨应用 / Code / API；
- **Efficient**：不用则几乎不占上下文；
- **Powerful**：可含可执行代码，适合确定性步骤。

### 产品侧

- 预置文档类等技能与可定制示例；
- `skill-creator` 可交互生成目录与 `SKILL.md`；
- 设置中启用；Team/Enterprise 常需管理员开闸。
- 更新说明提到组织级管理与目录生态。

## 对构建 Agent 的实践含义

- 把反复粘贴的操作手册迁成 Skill 资产，并做版本与评审。
- 安全：只装可信来源，审计脚本与外连（见 engineering 深潜文）。

## 限制与前提

- 套餐可用性与管理策略以 Settings / 文档为准。
- 技术机制细节以 *Equipping agents…* 与 *Skills explained* 为准。
