# Context OS 场景变体

> 核心机制不变（CLAUDE.md + Meta.md + 三条规则），spec/ 的内容按场景调整。

---

## 变体概览

| 场景 | spec/ 的特化 | 详细模块 |
|------|-------------|---------|
| 产品开发（标准） | Core/ + Architecture/ + Frontend/ + Backend/ | 本文件 §1 |
| 团队协作 | 双仓 + session 协议 + 权限分级 | 本文件 §2 |
| 工程化科研 | Experiments/ + Infra/ + config/ | 本文件 §3 |
| 探索性科研 | Literature/ + Concepts/ + Prototypes/ | 本文件 §4 |
| 个人项目 | 极简版 | 本文件 §5 |

---

## §1 产品开发（标准版）

这是默认场景，05-spec-structure.md 描述的就是这个。

```
spec/
├── Meta.md
├── Core/ (Product + Technical + Regulation)
├── Architecture/
├── Frontend/ + Backend/ + Data/
├── Decisions/
├── Milestone/ + Progress/ + Todo.md
```

### 关键特征
- Product.md 是锚点——开发以 PRD 为基准
- Architecture/ 和 Frontend/Backend/ 构成实现层
- Regulation 约束代码行为
- Milestone 驱动交付节奏

---

## §2 团队协作叠加层

在标准版基础上叠加协作机制。详见 Prism 的 [spec-driven-collaboration](../spec-driven-collaboration/) 模块。

### 核心升级

**双仓架构**：代码和 spec 分别用独立 Git 仓库，通过 submodule 关联。原因：commit 节奏不同（代码是 feature 粒度，spec 是 session 粒度），合并策略不同。

**Session 协议**：
- /start-session：pull spec → 读 LATEST.md → 加载任务上下文 → Ready
- /end-session：写 Progress → 更新 LATEST.md → push 信号型文档

**两级权限**：
- 信号型（直接 push）：Progress/、LATEST.md、Todo.md
- 契约型（PR + Review）：Regulation.md、Architecture/、所有 Meta.md

**Spec → Code 时序**：Spec PR 先于 Code PR 合并。发现 spec 需改 → 暂停代码 → 先改 spec。

### 新增组件
- LATEST.md（Progress/ 下，滚动 48h 摘要）
- Skills/（AI 工具配置，claude/ + cursor/）
- Issue 模板内置 Spec Context 字段

---

## §3 工程化科研

面向 benchmark、可复现实验的场景。详见 Prism 的 [research-context-os](../research-context-os/) 模块。

### spec/ 特化

```
spec/
├── Meta.md
├── Core/ (Research-Goal + Technical + Regulation)
├── Experiments/           ← 每个实验一个 folder
│   └── EXP-NNN/
│       ├── Design.md      ← 实验设计
│       ├── Config.md      ← 与 baseline 的 diff
│       └── Results.md     ← 结果 + 分析
├── Infra/                 ← 基础设施导航
│   ├── Models.md          ← LLM 配置索引
│   ├── Tools.md           ← MCP/搜索服务索引
│   └── Benchmarks.md      ← 评测集描述
├── Decisions/
└── Progress/
```

### 关键特征
- Research-Goal.md 替代 Product.md
- Experiments/ 是核心——每个实验独立、可复现
- config/ 目录存放 YAML（机器读），Infra/ 存放导航文档（人/AI 读）
- 结果的可追溯性：.hydra/ 自动快照完整配置

---

## §4 探索性科研

面向文献调研、概念设计、原型迭代。详见 Prism 的 [exploratory-research-os](../exploratory-research-os/) 模块。

### spec/ 特化

```
spec/
├── Meta.md
├── Core/ (Research-Goal + Technical + Regulation)
├── Literature/            ← 文献管理
│   ├── Reading-Queue.md   ← 待读/在读/已读
│   └── {paper-slug}/     ← Summary + Notes + Connections
├── Concepts/              ← 概念设计空间
│   ├── Ideas-Log.md       ← 时间序想法流
│   └── {concept-slug}/   ← 成熟想法的展开
├── Prototypes/            ← 原型代码管理
│   └── {proto-NNN}/      ← README + CHANGELOG + src/ + results/
├── Decisions/
└── Progress/
```

### 关键特征
- 三区联动：Literature/（输入）→ Concepts/（思考）→ Prototypes/（输出）
- Ideas-Log 记录思考过程，状态标记追踪想法成熟度
- 原型自清理规则：每个原型必须有 README，废弃的标记 ARCHIVED
- Progress 四维度：阅读 / 想法 / 原型 / 方向调整

### 可叠加
- research-dashboard：为 Literature/Concepts/Prototypes 提供 web 可视化
- 当想法成熟为立项 → 从 Concepts/ 毕业到 Experiments/（切换到 §3）

---

## §5 个人项目（极简版）

一个人做的小项目，不需要团队协作机制。

```
project/
├── CLAUDE.md
└── spec/
    ├── Meta.md
    ├── Product.md          ← 或 Goal.md
    ├── Technical.md
    ├── Regulation.md       ← 可以很短（10-20 行基本约束）
    ├── Decisions/          ← 有重要选择时再建
    ├── Todo.md
    └── Progress.md         ← 单文件就够，不需要目录化
```

### 简化点
- 不需要双仓、不需要 session 协议
- Progress 单文件 append（不需要 LATEST.md）
- 不需要 Milestone/（个人项目通常能记住方向）
- Regulation 可以很短
- 结构极简，但**三条规则仍然适用**——长了就拆

---

## 变体之间的关系

```
个人项目（极简）
  ↓ 加入团队成员
标准产品开发 + 团队协作叠加层
  ↓ 换到科研场景
工程化科研 或 探索性科研
  ↓ 想法成熟
探索性 → 工程化（从 Concepts/ 毕业到 Experiments/）
```

**核心不变**：CLAUDE.md 入口 + Meta.md 导航 + 三条递归规则。变的只是 spec/ 里住什么内容。

---

*一套核心机制，多种场景变体。从个人项目到团队开发到科研，只是 spec/ 的内容不同。*
