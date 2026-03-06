# Spec 目录结构

> spec/ 是 Context OS 的主体。所有项目知识都住在这里。

---

## 标准骨架

一个成熟产品项目的 spec/ 通常长这样：

```
spec/
├── Meta.md                 ← 根路由（Context Injection Guide）
├── Core/                   ← 产品定义 + 团队规范
│   ├── Meta.md
│   ├── Product.md          ← PRD（长了就拆 Product/）
│   ├── Technical.md        ← 技术栈快速参考
│   └── Regulation.md       ← 硬约束（长了就拆 Regulation/）
├── Architecture/           ← 系统级设计
│   ├── Meta.md
│   └── ...
├── Frontend/               ← 前端设计 + 组件 + 页面
│   ├── Meta.md
│   ├── DesignLanguage/
│   ├── Components/
│   └── Pages/
├── Backend/                ← 每个服务一个 folder
│   ├── Meta.md
│   └── {ServiceName}/
├── Data/                   ← Schema + 迁移
├── Decisions/              ← ADR（Architecture Decision Records）
├── Milestone/              ← 中长期规划 + 分工
│   └── {M-NNN}/
├── Progress/               ← Session 日志
│   ├── LATEST.md
│   └── {date}_{slug}.md
├── Todo.md                 ← 细粒度待办
└── Skills/                 ← AI 工具配置（可选）
```

**重要：这个结构不是预设的。** 没有项目一开始就长这样。它是从 CLAUDE.md + spec/Meta.md 两个文件开始，随着内容增长，按三条规则自然长出来的。

## 各组件详解

### Core/ — 项目核心定义

项目的"宪法"——最稳定、最基础的定义。

**Product.md**：产品定义。不是传统 PRD 的"项目背景→市场分析→用户画像"，而是 AI 开发时需要的信息：
- 这个产品要解决什么问题（2-3 句话）
- 核心用户是谁（1 句话）
- 主要功能列表（每个功能 1-2 句描述）
- MVP 范围（做什么和不做什么）

如果 Product.md 超标 → 拆成 Product/ folder（UserStories.md + Interfaces.md + MVP.md 等）。

**Technical.md**：技术栈快速参考 + 指向 Architecture/ 的指针。初期可能只有技术栈列表和项目结构概览。

**Regulation.md**：硬约束。详见 [06-mechanisms.md](06-mechanisms.md) §Regulation。

### Architecture/ — 系统设计

系统级的技术设计文档。按关注点组织——PaymentProcessing/、EventBus/、Auth/ 等。每个子文件夹有自己的 Meta.md。

### Frontend/ 和 Backend/ — 实现层

Frontend/ 按展示层组织：DesignLanguage/（设计系统）、Components/（可复用组件）、Pages/（页面级定义）。

Backend/ 按服务组织：每个服务一个 folder，内含 API 定义、业务逻辑、数据模型。

### Data/ — 数据层

Schema 定义、迁移策略。如果项目数据模型复杂，这里会长出子文件夹。

### Decisions/ — 决策记忆

ADR（Architecture Decision Records）。每个重要决策一个文件。

为什么选 A 不选 B？当时考虑了什么替代方案？后果是什么？

**核心价值**：防止 AI 在后续 session 中重复讨论已经决定的事。没有 ADR，每个新 session 的 AI 都可能提出"我们是不是应该用 Redis 而不是 SQLite"——而这个问题三周前已经有了深思熟虑的答案。

ADR 格式：Context → Decision → Alternatives Considered → Consequences。

初始化时放一个 _TEMPLATE.md 就行。第一个 ADR 等到做了第一个需要记录的选择时再写。

### Milestone/ — 中长期规划

提供**大方向和分工**的 picture。每个 Milestone 一个 folder（Goal.md + Tasks/）。

Milestone 在开发过程中会根据遇到的情况不断 update——新的发现、新的约束、优先级变化。但它的本质不是追踪日常进度，而是告诉团队"我们在往哪走、谁负责什么"。

### Progress/ — 做了什么

**日常 session 日志**。每个 session 一个文件，记录：完成了什么、新建/修改了哪些文件、做了什么决策、下一步是什么。

Progress 是串起 Milestone、Todo 和日常开发的**入口**——看项目进度，一般从 Progress 开始，它会链接到相关的 Milestone 和 Todo。

**LATEST.md** 是上下文恢复的快速入口：最近 48h 的活跃工作 + 摘要 + 阻塞项。新 session 冷启动时优先读这个。

详见 [06-mechanisms.md](06-mechanisms.md) §Progress。

### Todo.md — 细粒度待办

Milestone 下面的更细粒度的"要做的事"。可以 actively 用 Todo 来记录：
- 开发过程中发现需要做但当前不该做的事
- 被推迟的任务
- 短期内要处理的具体项

Todo 解决 scope creep——AI 在开发中发现需要做的事（i18n、额外测试、性能优化），写进 Todo 确保不丢失但也不干扰当前焦点。

### Skills/（可选）

AI 工具的配置文件。比如 Claude 的 custom instructions、Cursor 的 rules。如果团队用多个 AI 工具，这里统一管理配置。

## 三者的关系：Milestone → Todo → Progress

```
Milestone/M-001/Goal.md
  "Phase 2: 支付功能上线"
  ↓ 分解出
Todo.md
  "[ ] 实现 Stripe webhook 处理"
  "[ ] 加幂等检查"
  "[ ] 写支付流程的集成测试"
  ↓ 每天做了什么记录在
Progress/2026-02-25_payment-webhook.md
  "完成了 Stripe webhook 处理，新建了 Backend/PaymentService/Webhook.md"
```

**Milestone 是方向**（中长期 picture + 分工），**Todo 和 Progress 是同粒度的日常层**——Todo 是"要做什么"，Progress 是"做了什么"。粒度：Milestone > Todo ≈ Progress。

## 什么时候出现什么

不是所有组件从 Day 0 就需要。自然演化的时间线：

```
Day 0       CLAUDE.md + spec/Meta.md（最小系统）
Day 0-1     Core/Product.md + Core/Regulation.md + Core/Technical.md
Week 1      Progress/ 开始累积、第一个 ADR、Architecture/ 出现
Week 2-4    Frontend/ Backend/ 出现、Milestone/ 出现、多次拆分
Month 2+    系统成熟、Meta.md 路由表趋于稳定
```

**从两个文件开始，让需求驱动结构生长。**

---

*spec/ 的结构不是预设的架构图——它是三条规则递归生长的产物。从 Meta.md 一个文件开始，长到哪算哪。*
