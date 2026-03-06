# Spec 目录结构 + 核心机制

> Phase 3 设计目录结构时读这个。包含标准骨架、各组件说明和核心机制。

## 标准骨架（成熟产品项目）

```
spec/
├── Meta.md                 ← 根路由
├── Core/                   ← 产品定义 + 团队规范
│   ├── Meta.md
│   ├── Product.md          ← PRD（长了拆 Product/）
│   ├── Technical.md        ← 技术栈参考
│   └── Regulation.md       ← 硬约束（长了拆 Regulation/）
├── Architecture/           ← 系统级设计
│   ├── Meta.md
│   └── ...
├── Frontend/               ← 前端（DesignLanguage/ + Components/ + Pages/）
├── Backend/                ← 每个服务一个 folder
├── Data/                   ← Schema + 迁移
├── Decisions/              ← ADR
├── Milestone/              ← 中长期规划 + 分工
│   └── {M-NNN}/
├── Progress/               ← Session 日志
│   ├── LATEST.md
│   └── {date}_{slug}.md
├── Todo.md                 ← 细粒度待办
└── Skills/                 ← AI 工具配置（可选）
```

**这个结构不是预设的。** 从 CLAUDE.md + spec/Meta.md 开始，随内容增长自然长出来。

## 各组件说明

### Core/
- **Product.md**：产品定义。不是传统 PRD，是 AI 开发时需要的信息：解决什么问题、核心用户、主要功能、MVP 范围。超标拆 Product/。
- **Technical.md**：技术栈快速参考 + 指向 Architecture/ 的指针。
- **Regulation.md**：硬约束（下面详述）。

### Architecture/
系统级技术设计。按关注点组织（PaymentProcessing/、Auth/ 等）。

### Frontend/ 和 Backend/
Frontend 按展示层：DesignLanguage/ + Components/ + Pages/。
Backend 按服务：每个服务一个 folder。

### Data/
Schema 定义、迁移策略。

---

## 核心机制

### Regulation.md — 硬约束

每条规则**具体到 AI 能直接遵守或检测违反**：

```
❌ "保持代码整洁"
✅ "Services 之间通过 EventBus 通信，不允许直接调用"

❌ "注意测试覆盖率"
✅ "Services ≥80%, Utils ≥90%, Components ≥70%"
```

初始至少覆盖：代码风格、Git 工作流、测试要求、架构约束、文档同步规则。

最重要的两条：
- Code change → Update related docs
- 设计变更 → 先更新文档再改代码

超标 → 拆 Regulation/（CodeStyle + Testing + Architecture + Security 等）。

### Decisions/（ADR）

每个重要决策一个文件。格式：Context → Decision → Alternatives Considered → Consequences。

核心价值：防止 AI 重复讨论已决定的事。初始放一个 _TEMPLATE.md。

### Milestone/ — 方向和分工

每个 Milestone 一个 folder（Goal.md + Tasks/）。提供大方向和分工 picture，不追踪日常进度。

### Progress/ — 做了什么

Session 日志。记录：完成了什么、新建/修改了哪些文件、做了什么决策、下一步。
**LATEST.md**：滚动 48h 摘要，新 session 冷启动优先读。

### Todo.md — 细粒度待办

Milestone 下面的更细粒度。记录"要做但现在不做"的事，防止 scope creep。

### 三者关系

```
Milestone（方向 + 分工）
  ↓ 分解出
Todo（日常层：要做什么）
  ↓ 每天做了什么记录在
Progress（日常层：做了什么）
```

Milestone > Todo ≈ Progress（粒度关系）。

## 自然演化时间线

```
Day 0       CLAUDE.md + spec/Meta.md
Day 0-1     Core/Product.md + Core/Regulation.md + Core/Technical.md
Week 1      Progress/ 累积、第一个 ADR、Architecture/ 出现
Week 2-4    Frontend/ Backend/ 出现、Milestone/ 出现
Month 2+    系统成熟、Meta.md 路由表稳定
```
