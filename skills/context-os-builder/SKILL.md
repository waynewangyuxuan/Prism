---
name: context-os-builder
description: >
  Transform messy project documents into a structured Context OS — an AI-readable
  knowledge architecture with CLAUDE.md, Meta.md navigation, and spec/ structure.
  Scans existing files, triages content (adopt/distill/archive/surface), surfaces
  gaps and contradictions for user resolution, then scaffolds the full context
  structure. Use when: starting a new project from scattered docs, onboarding a
  codebase that has no AI-readable structure, organizing chaotic project files,
  "帮我整理一下这个项目", "建一个 context OS", "把这些文档变成 spec", or any
  request to make a project navigable by AI. Even if the user just says "帮我整理
  项目文档" or "这个项目太乱了", this skill should trigger.
---

# Context OS Builder

把一堆项目文档变成结构化的 Context OS。通过交互式对话，消化现有材料、暴露缺失和矛盾、最终产出 AI 可高效导航的项目知识结构。

## 为什么需要这个 Skill

大部分用户觉得他们要的是"把文档搬进 spec/"。但真正的价值在于搬运过程中发现他们没想到的问题——milestone 没定、技术选型矛盾、需求有缺口。这就是 **Surface** 的意义：把模糊的、缺失的、矛盾的东西暴露出来，让用户在项目早期就面对它们。

所以这个 Skill 不是一个"自动整理器"，而是一个**交互式的项目认知提炼器**。

## Context OS 核心概念（极简版）

> 详细知识在 references/ 中，按需加载。这里只给你足够的概念来理解工作流。

**Context OS** = AI 的上下文操作系统。两个核心机制：

- **CLAUDE.md**：项目入口。AI 看到的第一个文件，给出"这个项目是什么、怎么开始工作"。是指针不是数据——指向 spec/ 不重复 spec/。
- **Meta.md**：文件夹导航。每个文件夹的封面，核心是 **Context Injection Guide**——任务到上下文的路由表。

**三条递归规则**：一切皆文件 → 太长变 folder → 每个 folder 有 Meta.md。

**150 行限制**：信号而非硬规则。AI 能一次完整消费的原子单元大小。拆不拆看内容逻辑紧密度。

---

## 工作流：五个阶段

```
Audit → Triage → Scaffold → Populate → Verify
  ↑                                        |
  └────── 发现新材料或新空白时循环 ─────────┘
```

每个阶段的 checkpoint 标记为 🔲。**只在有决策价值的地方停下来等用户**。

---

### Phase 1: Audit（盘点）

**目标**：扫描所有输入，产出项目画像。

**操作**：
1. 读取用户提供的所有文件/文档/代码
2. 按类型分类（产品定义 / 技术决策 / 约束规范 / 开发日志 / 实验产物 / 参考资料 / 废弃内容）
3. 加载 `references/variants.md`，判断项目类型（产品开发 / 科研 / 个人项目 / 团队 / 探索性）
4. 产出 **Audit Report**：材料清单 + 分类 + 项目画像（类型、技术栈、阶段）

**🔲 用户确认**：
- 项目类型和阶段判断对不对？
- 分类是否准确？
- 有没有遗漏的材料（脑子里的、其他工具里的、聊天记录里的）？
- 废弃判断是否正确？

---

### Phase 2: Triage（分诊）

**目标**：为每份材料决定去向 + 暴露所有不确定的东西。**这是最核心的阶段。**

加载 `references/bootstrap.md` 获取 Triage 规则和 Surface 定义。

对每份材料做四选一：

| 决策 | 含义 | 后续 |
|------|------|------|
| **Adopt** | 内容有效，直接纳入 | Phase 4 填充 |
| **Distill** | 有价值但需提炼 | Phase 4 中提取核心 |
| **Archive** | 保留但不进活跃 spec | 移入 archive/ |
| **Surface** | 暴露了一个问题 | 用户需决策 |

**Surface 的典型发现**：
- 矛盾的文档（"这份说用 Redis，那份说用 SQLite"）
- 缺失的定义（"没有 milestone"、"没有测试策略"）
- 模糊的决策（"架构方向不明确"）
- 明显的错误（"文档里的 API 跟代码不一致"）

**产出**：
- Triage Plan（每份材料的 Adopt/Distill/Archive/Surface 决策）
- **Surface 清单**（所有需要用户决策的问题，按优先级排列）

**🔲 用户确认**：
- 逐项确认每个 Surface 问题（用户做决策，AI 记录）
- 如果用户暂时无法决定某些问题 → 标记为 Todo，不阻塞流程

---

### Phase 3: Scaffold（搭建）

**目标**：建立 Context OS 骨架——CLAUDE.md + 目录结构 + 所有 Meta.md。

加载 `references/claude-md.md` 和 `references/meta-md.md` 和 `references/spec-structure.md`。

**操作**：
1. 写 **CLAUDE.md**（从 Audit Report 提炼：一句话定义 + 技术栈 + 当前阶段 + 启动流程）
2. 设计 **spec/ 目录结构**（从 Triage Plan 的材料分类自然长出来）
3. 写 **spec/Meta.md**（根路由表，Context Injection Guide 覆盖主要任务场景）
4. 写所有 **子文件夹的 Meta.md**

目录结构不是预设的——有什么内容就长什么结构：
- 有产品定义材料 → 出现 Core/Product.md
- 有技术决策 → 出现 Core/Technical.md + Decisions/
- 有约束规范 → 出现 Core/Regulation.md
- 有开发日志 → 出现 Progress/
- 有 milestone → 出现 Milestone/

**🔲 用户确认**：
- CLAUDE.md 内容对不对？
- 目录结构合理吗？
- 根 Meta.md 的 Context Injection Guide 覆盖了主要场景吗？

---

### Phase 4: Populate（填充）

**目标**：按 Triage 结果把内容填入骨架。

加载 `references/overview.md`（三条规则和拆分指引）。按需加载 `references/mechanisms.md`。

**操作**：
1. Adopt 材料 → 直接整理进对应的 spec 文件
2. Distill 材料 → 提取核心知识，去掉冗余，写进 spec
3. Surface 中用户已决策的 → 写成相应文档（ADR、Regulation 条目等）
4. Surface 中标记为 Todo 的 → 写入 Todo.md

**每写完一个区域汇报进度，但不等确认**（批量执行）。

注意三条规则：
- 每个文件保持原子性（可独立消费）
- 超过 150 行考虑拆分（看内容，不机械）
- 新建文件夹就写 Meta.md

---

### Phase 5: Verify（验证）

**目标**：机械检查 + 交付。

**验证清单**：
```
□ 所有文件夹有 Meta.md
□ 过长文件已考虑拆分（超 150 行标记）
□ Meta.md 的 Context Injection Guide 覆盖主要任务场景
□ CLAUDE.md 与 spec/ 内容一致
□ Regulation.md 的规则可执行（AI 读了能直接遵守）
□ 核心 Surface 已关闭或转入 Todo.md
□ 没有孤立文件（所有文件都在某个 Meta.md 中被引用）
```

**产出**：
- Health Report（通过/未通过的检查项）
- 遗留事项清单（来自 Surface 的 Todo）
- 后续维护建议（指向 `references/maintenance.md`）

有问题才报给用户，没问题就直接交付。

---

## 场景适配

不是所有项目都走完整五阶段。根据起点调整：

**从零开始（没有现有材料）**：
- 跳过 Audit 和 Triage
- 直接 Scaffold（通过对话获取信息写 CLAUDE.md）
- Populate 阶段变成「引导式对话」：产品想法→Product.md、技术选择→Technical.md+ADR、约束→Regulation.md

**从乱开始（有文档但没结构）**：
- 完整五阶段，这是最常见的场景

**从已有结构迁移（有 README/Wiki/Notion）**：
- Audit 重点看已有结构哪些能映射到 Context OS 组件
- Triage 中大量 Adopt（结构已有，只需整理格式）

---

## 交互原则

1. **小步前进**：宁可做三轮小 Triage 不做一轮大 Triage。每次让用户只确认少量决策。
2. **不假设**：没在文档中看到的信息不猜。Surface 给用户。
3. **矛盾必须呈现**：发现矛盾不自己选边，两边都呈现，用户决策。
4. **保留原始材料**：整理过程中不删除任何原始文件。Archive 是移动不是删除。
5. **Surface 是最有价值的输出**：不要急着把东西搬进 spec/。发现问题比组织信息更重要。

---

## References（按需加载）

以下 reference 文件在 `references/` 目录中。**不要提前全部加载**——只在对应阶段需要时读取。

| 文件 | 内容 | 什么时候读 |
|------|------|-----------|
| `overview.md` | Context OS 定义 + 三条规则 + 拆分指引 | Phase 4 填充时，确认拆分决策 |
| `claude-md.md` | CLAUDE.md 写作指南 + 完整模板 + AI 行为规范 | Phase 3 写 CLAUDE.md 时 |
| `meta-md.md` | Meta.md 固定格式 + Context Injection Guide 写法 | Phase 3 写 Meta.md 时 |
| `spec-structure.md` | spec/ 骨架 + 各组件详解 + 核心机制（Regulation/Progress/Decisions/Todo/Milestone） | Phase 3 设计目录结构时 |
| `bootstrap.md` | Triage 四分法 + Surface 定义 + 三种场景 | Phase 2 做 Triage 时 |
| `variants.md` | 五种项目变体的结构差异 | Phase 1 判断项目类型时 |
| `maintenance.md` | 日常维护 + 拆分决策 + 过时内容处理 | Phase 5 交付时，作为后续指引 |
