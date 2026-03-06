# 项目类型变体

核心机制不变（CLAUDE.md + Meta.md + 三条规则），spec/ 内容按场景调整。

## 五种变体

### §1 产品开发（默认）
Core/ + Architecture/ + Frontend/ + Backend/。Product.md 是锚点，Milestone 驱动交付。

### §2 团队协作叠加
在标准版上叠加：
- **双仓**：代码和 spec 独立 Git 仓库（commit 节奏不同）
- **Session 协议**：/start-session 和 /end-session
- **两级权限**：信号型（直接 push：Progress/、Todo）、契约型（PR：Regulation、Architecture、Meta.md）
- **LATEST.md**：滚动 48h 摘要作为协调点

### §3 工程化科研
Research-Goal.md 替代 Product.md。核心是 Experiments/（每个实验一个 folder：Design + Config + Results）。Infra/ 管基础设施导航。

### §4 探索性科研
三区联动：Literature/（输入：文献）→ Concepts/（思考：想法）→ Prototypes/（输出：原型）。Ideas-Log 追踪想法成熟度。

### §5 个人项目（极简）
CLAUDE.md + spec/（Meta.md + Product.md + Technical.md + Regulation.md + Todo.md + Progress.md）。不需要双仓、session 协议、LATEST.md、Milestone/。

## 变体关系

```
个人项目 → +团队 → 标准产品 + 协作层
                  → +科研 → 工程化 / 探索性
探索性科研 → 想法成熟 → 工程化科研
```

**核心不变**：CLAUDE.md + Meta.md + 三条规则。变的只是 spec/ 里住什么。
