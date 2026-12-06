# 超越权限提示：让 Claude Code 更安全、更自主

## 来源

- **原文标题**：Beyond permission prompts: making Claude Code more secure and autonomous
- **中文译标题**：超越权限提示：让 Claude Code 更安全、更自主
- **作者/出处**：Anthropic
- **发布日期**：2025-10-20
- **来源链接**：[https://www.anthropic.com/research/claude-code-sandboxing](https://www.anthropic.com/research/claude-code-sandboxing)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

用 OS 级沙箱给 Claude Code **预设边界**，从而减少权限弹窗并提高安全。内部观测可安全减少约 84% 的许可提示。文件系统隔离与网络隔离必须**成对**，缺一不可。

## 核心观点 / 方法

### 为何需要

逐步审批导致疲劳；只隔离文件不隔网络仍可泄 SSH key，只隔网络不隔文件则可逃逸拿网。

### 两项能力

1. **Sandboxed bash**：基于 Linux bubblewrap / macOS seatbelt 等，限定目录与主机；越界再问人。可沙箱任意进程/agent/MCP；有开源 research preview runtime。
2. 与整体权限模型结合：默认只读 + 安全命令白名单，沙箱内提高自主度。

## 对构建 Agent 的实践含义

- 编码 agent 运行时：文件系统 ACL + 出站 allowlist 是标配，不是可选优化。
- 子进程必须继承同一强制策略。

## 限制与前提

- Research preview / beta 状态以文档为准；逃逸面需持续红队。
