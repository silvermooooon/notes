# 用 Claude 进行计算机与浏览器使用的最佳实践

## 来源

- **原文标题**：Best practices for computer and browser use with Claude
- **中文译标题**：用 Claude 进行计算机与浏览器使用的最佳实践
- **作者/出处**：Claude（Anthropic）
- **发布日期**：2026-05-13
- **来源链接**：[https://claude.com/resources/articles/best-practices-for-computer-and-browser-use-with-claude](https://claude.com/resources/articles/best-practices-for-computer-and-browser-use-with-claude)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

面向集成方的长篇实操指南：如何让 Claude 的 computer use / browser use 在真实 GUI 与网页上更准、更省、更安全。覆盖截图缩放与坐标系、无效「玄学」优化、浏览器结构定位、提示注入防御与评测建议。

## 核心观点 / 方法

### 图像与点击

- **预先缩小截图**再上传，常是性价比最高的优化。
- 点击坐标解释在你声明的 `display_width_px` / `display_height_px` 空间；API 仍可能因内部上限再缩放——缩放链不一致就会点偏。
- 内部尝试中：切分瓦片、叠加坐标网格等**未必**稳定提升点击精度；应用自己的评测验证。

### Browser use

在截图之外利用页面结构定位控件，通常比纯像素更稳；与「单轮多动作」结合可减少模型往返与总时长。

### 安全

Computer use 必然接触不可信 UI。官方 computer use tool header 可附带免费注入分类器；自研工具需另申请。纵深建议：

- 缩权限（无下载/无邮件则不授权）；
- 完整记录动作序列便于审计与回放；
- 分类器不是唯一防线。

### 评测

用贴近生产的任务测完成率、点击精度、注入鲁棒性；对社区流传技巧做 A/B，避免迷信。

## 对构建 Agent 的实践含义

- GUI agent 的第一契约是分辨率/坐标系，不是更大模型。
- 安全与能力同一设计评审：默认最小权限 + 日志。
- 长文含大量实验细节——上线前应打开原文核对与你栈相关的小节（缩放、browser、注入）。

## 限制与前提

- 模型与工具头版本更新快；数字与「无效技巧」列表可能随版本变化。
