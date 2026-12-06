# 面向科学计算的长时运行 Claude

## 来源

- **原文标题**：Long-running Claude for scientific computing
- **中文译标题**：面向科学计算的长时运行 Claude
- **作者/出处**：Anthropic
- **发布日期**：2026-03-23
- **来源链接**：[https://www.anthropic.com/research/long-running-claude](https://www.anthropic.com/research/long-running-claude)
- **说明**：本笔记为阅读整理，不是原文逐字转载；完整正文见上述来源链接。

## 概要

Discovery 团队研究者 Siddharth Mishra-Sharma 说明：如何把多日 agentic coding 的套路——**测试 oracle、跨 session 记忆、编排循环**——用到科学计算，即便操作者并非该细分领域专家。案例：用 Claude Opus 在 HPC（SLURM）上实现可微分宇宙学 Boltzmann solver（JAX），目标相对参考实现 CLASS 达到约 0.1% 级主科学量一致。

## 核心观点 / 方法

### 适合「放养」的科研任务

范围清楚、成功标准可量化、只需间歇人工过问的任务更合适，例如：重写数值求解器、Fortran 遗留代码现代化、对着参考实现调试大库。C 编译器项目可大量并行；Boltzmann solver 则是强耦合流水线，更适 **单主 agent 顺序推进 + 按需子 agent**，并用参考实现二分误差。

### 关键工件

1. **CLAUDE.md**：高阶目标、设计决策、规则；可随工作被 Claude 更新。先本地迭代计划再上集群。
2. **CHANGELOG.md（进度文件）**：便携长期记忆——当前状态、已完成、**失败路径及原因**、关键 checkpoint 精度表、已知局限。缺失败记录会导致后续 session 重复踩坑。
3. **Test oracle**：参考实现 / 可量化目标 / 测试套件；并要求边做边扩测防回归。例中持续用 CLASS 作对照跑单测。
4. **Git 协调**：有意义单元后 commit+push；提交前跑测试；便于手机上看进度、节点中断可恢复。

### 执行与 Ralph loop

- 计划满意后，在计算节点 tmux 里开 Claude Code，detach 后偶尔回来看。
- **Ralph loop**：模型可能「agentic laziness」提前收工；用外层循环在宣称完成后追问是否真做完，直到输出约定的完成标记（文中示例可迭代多次）。同类还有 GSD、Claude Code `/loop` 等。

### 结果与教训

数日从零做到主输出亚百分之一一致；轨迹仍笨拙（曾只测单一参数点、在规范约定上绕弯）。产物未必生产级，但显示「月–年研究者时间」可压到「天」。旁观者通过 commit 史也能「渗透式」学领域知识。

## 对构建 Agent 的实践含义

- 科研 harness：计划文件 + 失败感知 changelog + 外部 oracle + git，比堆 prompt 更关键。
- 强耦合科学管道不要盲目套「16 并行 agent」；并行度跟问题图结构走。
- 明确成功阈值（如相对参考码精度）才能无人值守。

## 限制与前提

- 开放式科学发现仍更难；今日长跑依赖可检验进度。
- 作者强调非领域专家最小导向；专家在环可更快抓「一眼能看出」的错误。
