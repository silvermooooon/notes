# 推出上下文检索（Contextual Retrieval）

## 来源

- **原文标题**：Introducing Contextual Retrieval
- **中文译标题**：推出上下文检索（Contextual Retrieval）
- **作者/出处**：Anthropic
- **发布日期**：2024-09-19
- **来源链接**：[https://www.anthropic.com/research/contextual-retrieval](https://www.anthropic.com/research/contextual-retrieval)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

改进 RAG：切块会丢掉「块所属文档」的语境。提出 **Contextual Embeddings** 与 **Contextual BM25**：嵌入/建索引前，用模型为每块生成短上下文说明并前置。失败检索率可降约 49%，再加 rerank 约 67%（文中实验设置下）。

## 核心观点 / 方法

### 何时不必 RAG

知识库 < ~200K token 时可整库进提示；配合 **prompt caching** 降成本延迟。

### 传统 RAG 问题

块如「公司收入环比增 3%」缺公司名与季度 → 检不准也用不对。

### 做法

用 Claude（例中 Haiku）按文档生成 50–100 token 的块级语境，再嵌入 + BM25；prompt caching 摊薄「整篇文档反复送入」的费用。

### 注意

块大小、检索 top-K、嵌入模型选择、rerank；实验显示语境化在多领域组合上普适增益。

## 对构建 Agent 的实践含义

- Agent 知识库管道应默认「切块前补语境」，成本可用缓存打下来。
- 小库优先整库+缓存，大库再 Contextual Retrieval。

## 限制与前提

- 指标依赖其评测集与 top-20 recall；换语料需重测。
