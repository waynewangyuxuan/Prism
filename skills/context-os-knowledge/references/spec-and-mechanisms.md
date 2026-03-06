# Spec 结构 + 核心机制

## 标准骨架（成熟产品项目）

```
spec/
├── Meta.md                 ← 根路由
├── Core/                   ← Product + Technical + Regulation
├── Architecture/           ← 系统级设计
├── Frontend/               ← DesignLanguage/ + Components/ + Pages/
├── Backend/                ← 每个服务一个 folder
├── Data/                   ← Schema + 迁移
├── Decisions/              ← ADR
├── Milestone/              ← 中长期规划 + 分工
├── Progress/               ← Session 日志 + LATEST.md
├── Todo.md                 ← 细粒度待办
└── Skills/                 ← AI 工具配置（可选）
```

**不是预设的。** 从 CLAUDE.md + spec/Meta.md 开始，内容驱动结构。

## Regulation.md — 硬约束

每条规则具体到 AI 能直接遵守：
```
❌ "保持代码整洁"
✅ "Services 之间通过 EventBus 通信，不允许直接调用"
```

初始至少覆盖：代码风格、Git 工作流、测试要求、架构约束、文档同步规则。

最重要的两条：
- Code change → Update related docs
- 设计变更 → 先更新文档再改代码

超标拆成 Regulation/（CodeStyle + Testing + Architecture 等）。

## Decisions/（ADR）

每个重要决策一个文件。格式：
```markdown
# ADR-NNN: {标题}
## Context — 什么情况下需要决策
## Decision — 我们决定怎么做
## Alternatives Considered — 考虑了什么、为什么没选
## Consequences — 影响是什么
```

核心价值：防止 AI 重复讨论已决定的事。

## Milestone/ — 方向和分工

每个 Milestone 一个 folder（Goal.md + Tasks/）。提供大方向 picture，不追踪日常进度。开发中不断 update。

## Progress/ — 做了什么

Session 日志：完成了什么、新建/修改了哪些文件、做了什么决策、下一步。
**LATEST.md**：滚动 48h 摘要，新 session 冷启动优先读。
Progress 是串联入口——链接到 Milestone、Todo、ADR。

## Todo.md — 细粒度待办

Milestone 下面更细的"要做但现在不做"。防止 scope creep。

## 三者关系

Milestone（方向+分工）→ Todo（日常层：要做什么）→ Progress（日常层：做了什么）。
**粒度：Milestone > Todo ≈ Progress**。

## 演化时间线

```
Day 0       CLAUDE.md + spec/Meta.md
Day 0-1     Core/Product + Regulation + Technical
Week 1      Progress/ 累积、第一个 ADR、Architecture/ 出现
Week 2-4    Frontend/ Backend/ Milestone/ 出现
Month 2+    系统成熟
```
