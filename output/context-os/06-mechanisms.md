# 核心机制

> CLAUDE.md 和 Meta.md 之外的关键组件。每个都解决一个具体问题。

---

## Regulation.md — 硬约束

### 是什么

不是"最佳实践建议"，不是"编码风格指南"——是**硬约束**。每一条规则都具体到 AI 可以直接遵守或检测违反。

### 好的规则 vs 坏的规则

```
❌ "保持代码整洁"
✅ "Services 之间通过 EventBus 通信，不允许直接调用"

❌ "注意测试覆盖率"
✅ "Services ≥80%, Utils ≥90%, Components ≥70%"

❌ "遵循良好的 Git 实践"
✅ "Bug fix → write failing test first, then fix"
```

判断标准：**AI 读了这条，能不能直接遵守？** 如果需要人类解释"这条的意思其实是……"，那这条规则不够具体。

### 初始 Regulation 至少覆盖

- 代码风格（语言、命名、格式化工具）
- Git 工作流（分支策略、commit 格式）
- 测试要求（什么场景必须写测试、覆盖率目标）
- 架构约束（服务间怎么通信、数据访问走什么层）
- 文档同步规则（改代码后必须更新哪些文档）

### 双向绑定

Regulation 中最重要的两条规则：
- "Code change → Update related docs"
- "如有设计变更，必须先更新文档再改代码"

这两条加上 Progress 的变更记录，构成了代码与文档的双向绑定。AI 既是开发者，也是文档维护者。

### 长了怎么办

Regulation.md 超标 → 拆成 Regulation/ folder（CodeStyle.md + GitWorkflow.md + Testing.md + Architecture.md + Security.md 等）。这是三条规则的正常应用。

---

## Progress — 做了什么

### 是什么

**Session 日志**——面向开发者和 AI 的开发记录。不是面向用户的 changelog。

每个条目记录：
- 完成了什么
- 新建了哪些文件（完整路径 + 用途）
- 修改了哪些文件
- 做了什么决策
- 下一步是什么

### 为什么重要

**这是 AI 恢复上下文的工具。** 每个新 AI session 都是一次冷启动——上一个 session 的所有工作记忆都丢失了。Progress 是持久化的工作记忆。

读最近几条 Progress 条目 → 知道项目在哪里、刚做了什么、接下来要做什么。

这就是操作系统的 checkpoint/restart——AI session 是短暂的进程，Progress 是进程的 core dump。

### LATEST.md

Progress/ 下的特殊文件——滚动的最近 48h 摘要。包含：
- Active Work 表（谁在做什么）
- Last 48h Summary
- Blockers

新 session 冷启动时**优先读这个**，比翻历史 Progress 文件高效得多。

### Progress 是串联入口

Progress 不只是"记录做了什么"——它是串起 Milestone、Todo 和日常开发的入口。看项目进度一般从 Progress 开始：Progress 里会提到"这是 M-001 的一部分"、"发现了新的 Todo 项"、"这个决策记录在 ADR-003"。

### 文件组织

初期可以是单个 Progress.md（append-only）。长了之后拆成 Progress/ 目录，命名 `{date}_{slug}.md` 或 `{date}_{time}_{author}_{slug}.md`（多人协作时）。

---

## Decisions/（ADR）— 决策记忆

### 是什么

Architecture Decision Records。每个重要技术/产品决策一个文件。

### 格式

```markdown
# ADR-001: {决策标题}

## Context
{什么情况下需要做这个决策}

## Decision
{我们决定怎么做}

## Alternatives Considered
{考虑了什么其他方案、为什么没选}

## Consequences
{这个决策的影响是什么}
```

### 为什么重要

**防止 AI 重复讨论已决定的事。** 没有 ADR，每个新 session 的 AI 都可能重新质疑三周前经过深思熟虑的技术选择。

ADR 还有一个功能：当需要**改变**一个决定时，它提供了完整上下文——当初为什么这么决定、考虑了什么、现在情况变了什么——让新决策建立在旧推理之上。

---

## Todo.md — 细粒度待办

### 是什么

Milestone 粒度下面的更细粒度的"要做的事"。可以 actively 用来记录当前和近期的任务。

### 与 Milestone 的关系

Milestone 说"Phase 2: 支付功能上线"，Todo 说：
```
- [ ] 实现 Stripe webhook 处理
- [ ] 加幂等检查
- [ ] 写支付流程的集成测试
- [x] 设计支付状态机 → 见 Architecture/PaymentProcessing/StateMachine.md
```

### Scope control

AI 在开发中发现需要做但当前不该做的事 → 写进 Todo。确保不丢失但也不干扰当前焦点。这防止了 scope creep——"这个也要做"不会打断当前工作流。

---

## Milestone/ — 中长期规划

### 是什么

提供**大方向和分工**的 picture。每个 Milestone 一个 folder。

### 结构

```
Milestone/
├── Meta.md
├── M-001-mvp/
│   ├── Goal.md        ← 这个阶段的目标 + 交付标准
│   └── Tasks/         ← 按模块分的任务清单
└── M-002-payment/
    ├── Goal.md
    └── Tasks/
```

### 特点

Milestone 在开发中会根据遇到的情况不断 update——新发现、新约束、优先级变化都会导致 Milestone 调整。但它的核心价值不是追踪日常进度（那是 Progress 的事），而是让团队对"我们在往哪走、谁负责什么"有共识。

---

## _INDEX_REPORT（可选）

一个辅助工具——统计所有 spec 文件的行数和合规状态，标记哪些超标需要拆分。

```
Compliant: 49 | Over Limit: 15
```

不是必须的。如果项目小或者团队对文件行数有直觉感受，可以不维护。大项目中用来做定期体检比较有用。

---

*Regulation 管约束、Progress 管记录、Decisions 管决策、Todo 管待办、Milestone 管方向。每个解决一个问题，合起来构成完整的项目运行时。*
