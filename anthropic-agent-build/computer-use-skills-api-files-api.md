# 用计算机使用、Skills API 与 Files API 构建生产级智能体

## 来源

- **原文标题**：Build production agents with computer use, the Skills API, and the Files API
- **中文译标题**：用计算机使用、Skills API 与 Files API 构建生产级智能体
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2026-08-20
- **来源链接**：[https://claude.com/resources/articles/computer-use-skills-api-files-api](https://claude.com/resources/articles/computer-use-skills-api-files-api)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

宣布 Computer use、Skills API、Files API 在 Claude Platform 正式可用，并新增面向网页应用的 **browser use** 工具。三者组合支持：在可见软件里操作、按需加载团队专长（Skills）、读写持久文件，从而构建能交付成品文件的生产级 agent。

## 核心观点 / 方法

### Computer use + Browser use

- Computer use：根据截图点击、输入、滚动，覆盖「无 API 的遗留软件」。
- 更新后单轮可执行多步动作，减少模型往返。
- Browser use：在截图之外利用页面结构，定位具体控件而非纯像素坐标，网页任务更稳。
- 文中提到 computer use 可在 BAA 下用于 HIPAA 相关负载（以官方合规文档为准）。

### Skills API

Skill = 含说明、脚本、模板的文件夹，任务相关时才加载。API 支持上传与版本管理，在 Claude 的代码执行沙箱中跑，无需自建托管。

### Files API

文档读写的存储层：上传一次、用 ID 引用，避免重复传大文件；可下载 agent 产出。GA 带来自动过期、更高速率限制与更大组织存储配额（文中举例量级）。

### 组合示例

理赔类 agent：Files API 读入材料 → Skill 编码团队流程 → browser use 在保险公司门户提交 → 确认件写回 Files。可与已有 code execution、web search 同环。

## 对构建 Agent 的实践含义

- 「无 API 系统」优先考虑 computer/browser use，而不是硬爬或 RPA 重写。
- 把组织流程做成 Skill，把材料生命周期放 Files API，避免塞进超长 prompt。
- 关注多动作/轮次带来的时延与成本下降（文中客户反馈仅作参考量级）。

## 限制与前提

- 产品公告篇幅短，具体配额、区域与合规条款以平台文档为准。
- Computer use 仍相对早期，敏感数据场景需额外安全实践。
