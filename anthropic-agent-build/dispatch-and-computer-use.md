# 让 Claude 在你的电脑上工作

## 来源

- **原文标题**：Put Claude to work on your computer
- **中文译标题**：让 Claude 在你的电脑上工作
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2026-03-23
- **来源链接**：[https://claude.com/resources/articles/dispatch-and-computer-use](https://claude.com/resources/articles/dispatch-and-computer-use)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

在 Claude Cowork / Claude Code 中启用计算机使用，并与 **Dispatch**（跨手机与桌面的连续派活）组合：人离开时 agent 仍可在本机指点操作，完成后回桌面取结果。

## 核心观点 / 方法

### 工具选择顺序

1. 优先精确连接器（日历、Slack 等）；  
2. 无连接器时，控制浏览器/键鼠/屏幕兜底；  
3. 访问新应用前明确请求许可，可随时停止。

### 安全姿态

- 自动扫描以降低提示注入等风险；
- 能力仍早期：避免敏感数据；部分应用默认禁用；
- 详细实践见 computer/browser 最佳实践文。

### Dispatch

手机或桌面发起同一连续会话：定时查邮、拉指标，或拉起 Cowork/Code 做报告/PR；计算机使用使「人不在场」时仍能操作本机 UI。

## 对构建 Agent 的实践含义

- 产品上区分 API 连接器路径与 GUI 兜底路径。
- 异步派活需要 session 持久化、权限 UX 与 outbox——与 always-on 五原语同构。

## 限制与前提

- Research preview / 订阅档以页面为准。
