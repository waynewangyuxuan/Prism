# 综合：从开源提取到 Spec-Driven 体系的完整路径

> 基于 Inxtone 项目的真实 Meta/ 目录校正

## 核心认知校正

之前我把 Spec-Driven 体系想象成一个刻意设计的七层架构。读了真实项目后发现完全不是。它的本质是三条简单规则的递归应用：

1. **Everything is a file.** 一个概念先写成一个文件。
2. **Too long? Becomes a folder.** 超过 150 行就拆成文件夹，原文件的内容拆成多个小文件。
3. **Every folder gets a Meta.md.** Meta.md 是文件夹的压缩表示，让读者不必读完所有文件。

结构是内容长出来的，不是预先规划的。`02_BUSINESS_LOGIC.md`（1639 行）→ `BusinessLogic/`（21 个文件）。这不是一次性的架构设计——这是 _INDEX_REPORT 标记了"超标"之后执行的拆分。

---

## 从实际文件中观察到的设计模式

### Meta.md 的固定格式

每个 Meta.md 都遵循同一个模板：

```markdown
# [Title]
> [One-line description]
**Documents**: N | **Subfolders**: M

## Context Injection Guide         ← 核心：任务场景 → 应读文件 → 行数
| Task Scenario | Read These | Lines |

## Documents                       ← 文件夹内的文件清单
| File | Lines | Summary | When to Read |

## Subfolders                      ← 子文件夹（如有）
| Folder | Purpose | Start With |

## See Also                        ← 交叉引用
```

**Context Injection Guide 是整个系统的关键接口。** 它不是目录——它是一个 **任务到上下文的路由表**。AI 读到它，把当前任务匹配到某个场景，就知道只需注入哪 200-300 行 spec。不需要读全部 7000 行。

### PRD 展开为文件夹的逻辑

Core/Product/ 从一个 PRD 文件展开成 7 个文件（~1037 行），因为：
- PRD 是最稳定的锚点——开发开始后一切以 PRD 为基准
- 但 PRD 内容多（用户故事、界面、技术方案、MVP 定义各有 100-200 行）
- 展开后每个文件独立可消费：要做 UI？读 Interfaces.md。要定范围？读 MVP.md。

这不是"PRD 文档管理"——这是 **把 PRD 变成可寻址的上下文块**。

### _INDEX_REPORT 的自我维护机制

```
Compliant: 49 | Over Limit: 15
```

它追踪每个文件的行数和状态，标记哪些需要拆分，记录哪些已经拆分完成。这让文档系统有了自我感知——知道自己哪里"胖了"，需要减重。

### Progress.md 的真正价值

不是 changelog（面向用户），是开发日志（面向开发者和 AI）。每个条目记录：
- 完成了什么（按 Phase 组织）
- 新建了哪些文件（完整路径 + 用途）
- 修改了哪些文件（文件 + 变更描述）
- 测试数量的变化
- 做了什么决策
- 下一步是什么

**这就是 AI 恢复上下文的工具。** 新的 AI session 不需要读全部代码——读 Progress.md 最近几条就能知道项目在哪里、刚做了什么、接下来要做什么。

### Regulation.md 的具体程度

不是抽象原则，是可检查的硬约束：
- "Services 之间通过 EventBus 通信，不允许直接调用"
- "数据库操作只能在 Repository 层"
- "New feature → must have unit tests"
- "Bug fix → write failing test first, then fix"
- "接口定义在 `packages/core/src/types/`"
- "Breaking changes require ADR"

每条规则都具体到 AI 可以直接遵守或检查违反。

---

## 用户强调的三个核心属性

### 1. AI 容易读

**机制：** Meta.md 的 Context Injection Guide 表。

真实效果：AI 要做"AI integration"的任务 → 读 Architecture/Meta.md → 看到 "AI/Search → 03_COMPUTER_LOGIC.md (208行)" → 只注入 208 行就够了。

这把 7000+ 行的完整 spec 压缩成了按需注入的小块。Meta.md 本身只有 40-80 行，读它的成本极低。

### 2. 代码和文档双向绑定

**机制：** Regulation.md 第一条 —— "Code change → Update related docs"，"不允许 deviate from 重要文档"，"如有设计变更，必须先更新文档再改代码"。

加上 Progress.md 的详细记录（哪个代码文件对应哪个 spec 变更），实现了可追溯的双向绑定。

### 3. 开发过程可追踪

**机制：**
- **Progress.md** — 每天发生了什么（append-only）
- **Todo.md** — 什么被推迟了、为什么（scope control）
- **Decisions/** — 为什么选 A 不选 B（ADR）
- **Milestone/** — 什么时候交付什么（time-boxed deliverables）
- **_INDEX_REPORT** — 文档系统自身的健康度

五个机制各管一个维度，合起来就是完整的开发过程记录。

---

## 这对知识提取项目意味着什么

### 核心认知：集成，不是复制

知识不能直接 cp 进项目。Meta/ 是一个活的操作系统——有自己的结构、索引、交叉引用。新知识进来需要被**消化和分布**到已有结构的各个位置，就像营养素被分解后去到身体该去的地方。

一个"支付处理"的知识进入项目后，会发生这些事：

- 支付流程状态机 → 写进 Architecture/ 下已有的流程文档，或新开文件
- 数据模型 → 与 DataLayer/Schema.md 对齐，可能改已有文档
- 幂等约束 → 追加到 Regulation.md 的 Architecture Constraints 节
- "为什么选幂等键不选分布式锁" → 变成 Decisions/ 下一个新 ADR
- 测试策略 → 更新 Regulation.md 的 Testing Requirements 节
- 如果内容多到新建文件夹 → 要写 Meta.md，上级 Meta.md 要更新，_INDEX_REPORT 要刷新

**所以"安装"不是 cp——是 integration。** 执行这个集成的，应该是 AI。因为 AI 能读懂当前项目的 Meta/ 全貌，知道已有结构，把新知识融入正确的位置。这其实就是 AI 的正常开发工作——只不过这次"开发"的对象是 spec 本身。

### 知识模块的正确形态：原材料 + 集成指南

知识模块不应该是一组"放到某个目录下"的文件。它应该是 **AI 做集成工作时的输入材料**：

```
payment-processing/                    # 知识模块（原材料形态）
│
├── KNOWLEDGE.md                       # 知识本体（按关注点组织，不按目标位置组织）
│   ├── § 概念模型                      #   支付领域的核心实体和关系
│   ├── § 流程设计                      #   支付/退款/对账的状态机
│   ├── § 关键约束                      #   幂等、金额精度、并发控制
│   ├── § 测试要点                      #   这个领域特别容易出错的地方
│   └── § 演进策略                      #   支付系统怎么安全地做变更
│
├── EVIDENCE.md                        # 证据和来源
│   ├── 从 Stripe 开源组件中提取的模式
│   ├── 从支付宝开放平台文档中提取的约束
│   └── 从 Square SDK 中提取的接口设计
│
├── INTEGRATION_GUIDE.md               # 集成指南（给 AI 看的）
│   ├── § 影响面分析                    #   这块知识会触碰项目的哪些位置
│   │   - Architecture/ 需要新增支付相关文档
│   │   - Regulation.md 需要追加幂等/金额约束
│   │   - Decisions/ 需要新 ADR（幂等策略选择）
│   │   - DataLayer/ 的 Schema 需要新增支付表
│   │   - Modules/ 可能需要新 service spec
│   │
│   ├── § 与已有内容的潜在冲突          #   需要人工判断的点
│   │   - 如果项目已有异步事件系统，支付事件需要融入而非另建
│   │   - 如果项目用的不是关系数据库，数据模型需要适配
│   │
│   └── § 集成后的验证清单              #   怎么知道集成做对了
│       - [ ] Regulation.md 包含幂等约束
│       - [ ] Architecture/ 有支付流程状态机
│       - [ ] 相关 Meta.md 的 Context Injection Guide 已更新
│       - [ ] _INDEX_REPORT 刷新，无新的超标文件
│       - [ ] ADR 记录了关键决策
```

### 为什么这样设计

**KNOWLEDGE.md 按关注点组织，不按目标位置。** 因为不同项目的 Meta/ 结构不同——有的把数据模型放在 Architecture/DataLayer/，有的放在 BusinessLogic/Schemas/。知识本身是稳定的，它在项目中的落点是变化的。AI 读了项目的 Meta/ 结构后，才能决定放哪里。

**INTEGRATION_GUIDE.md 是给 AI 的工作指令。** 它不告诉 AI "把文件 A 复制到位置 B"，而是说"这块知识会影响这些位置，注意这些冲突，完成后用这个清单验证"。这就像给新员工一份 onboarding 指南——不是告诉他每天打几个字，而是告诉他"你负责的领域会跟这些团队产生交集，注意这些地方"。

**EVIDENCE.md 单独存放。** 因为集成到项目后，证据不需要进入 Meta/ 正文——它是知识模块的可信度支撑，不是项目 spec 的一部分。但如果有人质疑某条约束为什么这么写，可以追溯到这里。

### 集成过程

```
人类: "我的项目需要支付功能"
  │
  ▼
AI 读取项目的 Meta/ 全貌
  ├── 读根 Meta.md → 了解项目结构
  ├── 读 Architecture/Meta.md → 了解技术架构
  ├── 读 Regulation.md → 了解已有约束
  └── 读 DataLayer/Meta.md → 了解数据层现状
  │
  ▼
AI 读取知识模块
  ├── KNOWLEDGE.md → 理解支付领域知识
  ├── INTEGRATION_GUIDE.md → 了解影响面和冲突点
  └── EVIDENCE.md → 按需参考
  │
  ▼
AI 执行集成（就是正常的 spec 编写工作）
  ├── 在 Architecture/ 下新建 PaymentProcessing/ 或更新已有文档
  ├── 追加 Regulation.md 约束条款
  ├── 创建 ADR
  ├── 更新 DataLayer/Schema.md
  ├── 更新相关 Meta.md 的 Context Injection Guide
  ├── 如果新建了文件夹 → 写 Meta.md
  └── 刷新 _INDEX_REPORT
  │
  ▼
AI 跑验证清单
  ├── _INDEX_REPORT 无超标
  ├── 所有 Meta.md 的 Context Injection Guide 已更新
  ├── Regulation 新增条款与已有条款无冲突
  └── ADR 完整（背景、决策、替代方案、后果）
```

---

## 提取框架的六个根本问题如何映射

Q1-Q6 定义的是"从开源项目中看什么"。变的是知识的交付和落地方式：

| 根本问题 | 提取成什么（在 KNOWLEDGE.md 中） | 集成到哪里（AI 决定） |
|---------|-------------------------------|-------------------|
| Q1 核心概念 | § 概念模型：实体、关系、命名 | Architecture/ 或 BusinessLogic/ |
| Q2 边界 | § 概念模型：模块职责边界 | Architecture/ModuleDesign/ |
| Q3 流动 | § 流程设计：状态机、管道 | Architecture/ 或 Modules/ |
| Q4 独立变化 | § 流程设计：扩展点 | Architecture/ |
| Q5 一致性 | § 关键约束：不变量、验证规则 | Regulation.md + 测试 |
| Q6 演进 | § 演进策略：迁移、版本化 | ADR + Architecture/ |

注意：同一块知识可能同时涉及多个 Q。比如"幂等设计"同时涉及 Q3（流程中哪一步做幂等检查）、Q5（幂等键不可违反）和 Q6（怎么在不停机的情况下给老接口加幂等）。在 KNOWLEDGE.md 中按关注点自然组织，不需要强行按 Q1-Q6 分割。

---

## 修正后的完整流水线

```
开源项目
  │
  ▼
[提取框架] — Q1-Q6 × 三层信息源（代码/历史/文档）
  │
  ▼
结构化洞察
  │
  ▼
[打包为知识模块]
  ├── KNOWLEDGE.md   — 按关注点组织的知识本体
  ├── EVIDENCE.md    — 来源和证据
  └── INTEGRATION_GUIDE.md — 影响面 + 冲突点 + 验证清单
  │
  ▼
知识模块（原材料）
  │
  ▼
[AI 集成] — AI 读项目 Meta/ + 知识模块 → 执行消化和分布
  ├── 新建/更新 Architecture 文档
  ├── 追加 Regulation 约束
  ├── 创建 ADR
  ├── 更新所有受影响的 Meta.md
  └── 刷新 _INDEX_REPORT
  │
  ▼
项目 spec 增强（知识已融入，不再是外来物）
  │
  ▼
AI 按 Meta.md 导航注入上下文 → 开发
  │
  ▼
验证：删掉代码，只凭 Meta/ 能否复现
```

---

## 下一步

Phase 0 最小化验证：

1. **手工打造一个知识模块**（KNOWLEDGE.md + EVIDENCE.md + INTEGRATION_GUIDE.md）— 建议从"事件驱动架构"开始，因为 Inxtone 的 EventBus 已有实现，可以直接对比
2. **让 AI 执行集成** — 把知识模块集成到 Inxtone（或一个新项目）的 Meta/ 中
3. **评估集成质量** — AI 是否把知识放对了位置？Meta.md 是否更新了？Regulation 是否追加了？
4. **评估开发质量** — 基于增强后的 Meta/，AI 生成的代码是否比之前更好？
5. **对比测试** — 同一个任务，有知识模块集成 vs 无知识模块，生成质量差异多大？

关键验证点不只是"代码好不好"，还有"集成过程本身是否顺畅"——如果 AI 读了 INTEGRATION_GUIDE 后能正确执行集成，那这个格式就对了。
