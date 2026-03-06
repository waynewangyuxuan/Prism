# 项目类型变体

> Phase 1 判断项目类型时读这个。核心机制不变，spec/ 内容按场景调整。

## 快速判断表

| 信号 | 项目类型 | spec/ 特化 |
|------|---------|-----------|
| 有 PRD / 用户故事 / MVP 定义 | 产品开发 | Core/ + Architecture/ + Frontend/ + Backend/ |
| 多人协作 / 需要分工 | + 团队协作层 | 双仓 + session 协议 + 权限分级 |
| 有实验设计 / benchmark / 可复现需求 | 工程化科研 | Experiments/ + Infra/ |
| 有文献 / 概念探索 / 原型迭代 | 探索性科研 | Literature/ + Concepts/ + Prototypes/ |
| 一个人做 / 规模小 | 个人项目 | 极简版 |

## §1 产品开发（默认）

标准骨架（见 spec-structure.md）。Product.md 是锚点，Milestone 驱动交付。

## §2 团队协作叠加

在标准版上叠加：
- **双仓**：代码和 spec 用独立 Git 仓库
- **Session 协议**：/start-session（pull→读 LATEST→Ready）、/end-session（写 Progress→push）
- **两级权限**：信号型（直接 push：Progress/、Todo）、契约型（PR：Regulation、Architecture、Meta.md）
- **LATEST.md**：滚动 48h 摘要，协调点

## §3 工程化科研

```
spec/
├── Core/ (Research-Goal + Technical + Regulation)
├── Experiments/           ← 每个实验一个 folder
│   └── EXP-NNN/ (Design.md + Config.md + Results.md)
├── Infra/ (Models.md + Tools.md + Benchmarks.md)
├── Decisions/
└── Progress/
```

Research-Goal.md 替代 Product.md。Experiments/ 是核心。

## §4 探索性科研

```
spec/
├── Core/ (Research-Goal + Technical + Regulation)
├── Literature/            ← 文献管理
│   ├── Reading-Queue.md
│   └── {paper-slug}/
├── Concepts/              ← 概念设计空间
│   ├── Ideas-Log.md
│   └── {concept-slug}/
├── Prototypes/            ← 原型管理
│   └── {proto-NNN}/
├── Decisions/
└── Progress/
```

三区联动：Literature（输入）→ Concepts（思考）→ Prototypes（输出）。

## §5 个人项目（极简版）

```
project/
├── CLAUDE.md
└── spec/
    ├── Meta.md
    ├── Product.md (或 Goal.md)
    ├── Technical.md
    ├── Regulation.md       ← 可以很短
    ├── Todo.md
    └── Progress.md         ← 单文件 append
```

不需要双仓、session 协议、LATEST.md、Milestone/。三条规则仍然适用。

## 变体关系

```
个人项目 → +团队 → 标准产品 + 协作层
                  → +科研 → 工程化科研 / 探索性科研
探索性科研 → 想法成熟 → 工程化科研
```

**核心不变**：CLAUDE.md + Meta.md + 三条规则。变的只是 spec/ 里住什么。
