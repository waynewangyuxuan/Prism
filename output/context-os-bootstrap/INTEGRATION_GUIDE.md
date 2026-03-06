# Integration Guide: Context OS Bootstrap → 目标项目

> 本模块的"集成"比较特殊——它不是往已有 Context OS 中添加知识，
> 而是**创建** Context OS 本身。因此 INTEGRATION_GUIDE 实际上是执行手册。

---

## 1. 前置条件

**输入**：一个 early-stage 项目，满足以下任一条件即可启动：
- 有散乱的文档/笔记/实验结果
- 有能跑但缺少规范的代码
- 只有口头描述（最小情况）

**不需要**：完整的 PRD、确定的架构方案、清晰的团队分工

## 2. 执行流程

### Round 1: Audit + Seed（不改动任何已有文件）

```
Step 1: 扫描项目目录，列出所有非代码文件
Step 2: 尝试分类（产品/技术/约束/日志/实验/参考/废弃）
Step 3: 生成 Audit Report，请用户确认：
        - 分类对吗？
        - 有没有遗漏的材料？（其他工具里的、脑子里的）
        - 哪些是确定废弃的？
Step 4: 创建 CLAUDE.md + spec/Meta.md（最小骨架）
Step 5: 请用户确认 CLAUDE.md 中的项目描述和技术栈
```

**检查点 1**：用户确认 Audit Report + 最小骨架

### Round 2: Triage（决定每份材料的去向）

```
Step 6: 对每份材料提出 Adopt/Distill/Archive/Surface 建议
Step 7: 特别标注 Surface 项——这些是暴露的空白
Step 8: 请用户逐项确认或修正决策
Step 9: 请用户对 Gap 列表排优先级
```

**检查点 2**：用户确认 Triage Plan + Gap 优先级

### Round 3: Structure + Extract（渐进构建 spec）

```
Step 10: 从 Adopt 材料开始，按三条递归规则整理进 spec/
         - 每个主题一个文件
         - 超过 150 行就拆
         - 每个 folder 写 Meta.md
Step 11: 处理 Distill 材料——提炼核心知识，写入 spec
Step 12: 处理高优 Gap——引导用户做决策，记录为 ADR 或 spec
Step 13: 每完成一批，请用户确认内容准确性
```

**检查点 3**：用户确认 spec 内容

### Round 4: Verify（健康检查）

```
Step 14: 运行验证清单（见 §4）
Step 15: 生成 Health Report
Step 16: 未关闭的 Gap 转为 Todo.md
Step 17: 请用户确认 Health Report + Todo
```

**检查点 4**：用户确认最终状态

## 3. 用户交互点汇总

| 阶段 | 需要用户做什么 | 为什么不能自动化 |
|------|-------------|----------------|
| Audit | 确认分类、补充遗漏 | AI 不知道"脑子里的"材料 |
| Seed | 确认项目描述和技术栈 | 一句话定义是产品决策 |
| Triage | 逐项确认去向 | Archive vs Adopt 取决于未来规划 |
| Triage | Gap 优先级排序 | 优先级是产品/业务判断 |
| Extract | 确认提炼后的知识准确 | AI 提炼可能曲解原意 |
| Extract | 对 Gap 做决策 | 这些是用户之前没想过的问题 |
| Verify | 确认整体状态 | 最终 sign-off |

## 4. 验证清单

### 结构合规

- [ ] 所有文件 ≤ 150 行
- [ ] 所有文件夹有 Meta.md
- [ ] CLAUDE.md 存在且指向 spec/
- [ ] spec/Meta.md 的 Context Injection Guide 至少覆盖 3 个任务场景

### 内容完整

- [ ] Core/Product.md（或 Product/）存在且描述了产品是什么
- [ ] Core/Regulation.md 至少有 3 条可执行约束
- [ ] Core/Technical.md 列出了技术栈
- [ ] Decisions/ 至少有 1 条 ADR（如果做了任何决策）

### 质量

- [ ] Meta.md 路由表中没有"TODO"或空指针
- [ ] Regulation 中每条规则 AI 可直接遵守（不需要人类解释）
- [ ] 所有 Adopt/Distill 材料已处理完毕
- [ ] Gap 列表已分类：已关闭 / 转 Todo / 下轮处理

## 5. 不同项目规模的预期

| 项目状态 | 预估轮数 | 典型 Gap 数 | 预期耗时 |
|---------|---------|-----------|---------|
| 只有口头描述 | 1 轮 | 5-10 | 1-2 小时 |
| 有散乱文档 (5-15 份) | 1-2 轮 | 8-15 | 半天 |
| 有文档 + 代码 + 实验 | 2-3 轮 | 10-20 | 1-2 天 |
| 大型存量项目 | 3+ 轮 | 15+ | 按模块分批 |

## 6. 后续扩展路径

Bootstrap 完成后，项目有了 Context OS 基础。后续可叠加：

| 需求 | 加载模块 |
|------|---------|
| 需要团队协作 | spec-driven-collaboration |
| 需要特定技术能力 | 通过 Prism /research 查找 |
| 项目进入新阶段 | 触发新一轮局部 Bootstrap（Audit→Verify 子集） |

*Bootstrap 是所有其他模块的前置条件——它创造了"着陆跑道"。*
