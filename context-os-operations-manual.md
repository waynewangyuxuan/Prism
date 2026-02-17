# Context OS 操作手册

> 两个场景：从零构建一个 Context OS，以及向存量项目注入新知识。

---

## Part 1：从零构建

### Phase 0：最小可用系统（1 小时）

**输入**：你有一个产品想法，或者一份 PRD，或者甚至只是一段话描述。

**操作**：创建项目根目录，放入两个文件：

```
my-project/
├── CLAUDE.md          ← 项目入口（给 AI 的第一句话）
└── Meta/
    └── Meta.md        ← 根路由表
```

**CLAUDE.md** 写什么：
- 一句话说清项目是什么
- 技术栈
- 当前阶段
- "详细 spec 在 Meta/ 目录"

**Meta/Meta.md** 写什么：
- 先只列你手头已有的文档
- Context Injection Guide 可以只有一两行

这就是最小可用系统。AI 读 CLAUDE.md 知道项目是什么，读 Meta.md 知道去哪里找更多信息。

### Phase 1：核心三件套（半天）

当你有了产品定义和基本技术方向，建立核心结构：

```
Meta/
├── Meta.md
├── Progress.md        ← 开发日志（从今天开始 append）
├── Core/
│   ├── Meta.md
│   ├── Product.md     ← PRD（如果 <150 行就一个文件）
│   ├── Regulation.md  ← 开发约束
│   └── Technical.md   ← 技术栈 + 架构指针
└── Decisions/
    ├── Meta.md
    └── _TEMPLATE.md
```

**Product.md 的写法**：

不是传统 PRD 的"项目背景→市场分析→用户画像"。而是 AI 开发时需要的信息：
- 这个产品要解决什么问题（2-3 句话）
- 核心用户是谁（1 句话）
- 主要功能列表（每个功能 1-2 句描述）
- MVP 范围（做什么和不做什么）

如果超过 150 行→ 变文件夹，这是自然的事情，不要强行压缩。

**Regulation.md 的写法**：

每条规则问自己：AI 读了这条，能不能直接遵守？如果需要人类解释"这条的意思其实是……"，那这条规则不够具体。

初始 Regulation 至少覆盖：
- 代码风格（语言、命名、格式化工具）
- Git 工作流（分支策略、commit 格式）
- 测试要求（什么场景必须写测试、覆盖率目标）
- 架构约束（服务间怎么通信、数据访问走什么层）
- 文档同步规则（改代码后必须更新哪些文档）

**Technical.md 的写法**：

技术栈快速参考 + 指向 Architecture/ 的指针。初期可能只有技术栈列表和项目结构概览。

**Decisions/ 的初始化**：

放一个 _TEMPLATE.md 就行。第一个 ADR 等到你做了第一个需要记录的技术选择时再写。ADR 格式：Context → Decision → Alternatives Considered → Consequences。

### Phase 2：内容自然生长

从 Phase 1 开始正常开发。随着开发推进，文档会自然生长：

**触发拆分的信号**：
- 文件超过 150 行 → 变文件夹
- 新主题出现（比如设计系统） → 新文件夹
- 做了重要决定 → 新 ADR
- 阶段性目标形成 → 新 Milestone

**新文件夹的创建流程**：

1. 判断现有文件确实超标（检查 _INDEX_REPORT，或者手动看行数）
2. 决定拆分维度（按功能？按模块？按关注点？）
3. 创建文件夹，把内容分到各个文件中（每个文件 ≤150 行）
4. 写该文件夹的 Meta.md（Context Injection Guide + 文件清单）
5. 更新上级 Meta.md（新增 Subfolder 条目）
6. 删除原来的长文件

**_INDEX_REPORT 的维护**：

可以在每个 milestone 结束时刷新一次，记录当前文档的合规状态。不需要实时更新——它是定期体检，不是实时监控。

### Phase 3：选择技术模块

当你要给项目引入特定技术领域的知识（比如"我要加支付功能"、"我要用事件驱动架构"），这就进入了知识加载的场景——详见 Part 2。

### 从零构建的时间线

```
Day 0     CLAUDE.md + Meta/Meta.md（最小系统）
          ↓
Day 0-1   Product.md + Regulation.md + Technical.md（核心三件套）
          ↓
Week 1    开始开发，Progress.md 开始累积
          正常开发过程中自然产生：
          - 第一个 ADR
          - Architecture/ 文件夹
          - 第一次文件拆分
          ↓
Week 2-4  内容生长期
          - Modules/ 出现（如果有多个服务模块）
          - Design/ 出现（如果有 UI）
          - Milestone/ 出现（如果有阶段规划）
          - 多次文件→文件夹的拆分
          ↓
Month 2+  系统成熟
          - _INDEX_REPORT 开始有意义（文件多了才需要合规检查）
          - Meta.md 路由表经过多次修正，趋于稳定
          - Progress.md 成为回顾项目历史的主要入口
```

---

## Part 2：向存量项目加载新知识

### 核心认知：集成，不是复制

新知识不能直接 cp 进项目的 Meta/ 目录。Meta/ 是一个有结构的活系统——有自己的组织、索引、交叉引用。新知识进来需要被**消化和分布**到已有结构的正确位置。

一个"事件驱动架构"的知识进入 Inxtone 项目后，会散落在这些位置：
- EventBus 模式 → Architecture/ 下的相关文档
- 事件命名约束 → Regulation.md 追加条款
- "为什么选 EventBus 不选直接调用" → Decisions/ 下新 ADR
- 事件类型定义 → 对应 Module spec 的接口部分
- Meta.md 路由表 → 更新 Context Injection Guide

### 知识模块的形态

知识模块不是一组"放到某个目录下"的文件。它是 AI 执行集成时的**输入材料**：

```
event-driven-architecture/          # 知识模块
│
├── KNOWLEDGE.md                    # 知识本体
│   ├── § 概念模型                  #   核心实体和关系
│   ├── § 流程设计                  #   事件流转、发布订阅模式
│   ├── § 关键约束                  #   事件排序、幂等、去重
│   ├── § 测试要点                  #   异步测试的陷阱
│   └── § 演进策略                  #   从同步到异步的迁移路径
│
├── EVIDENCE.md                     # 证据和来源
│   ├── 从 Kafka 开源设计中提取的模式
│   ├── 从 Node.js EventEmitter 中提取的接口
│   └── 从 RxJS 中提取的错误处理策略
│
└── INTEGRATION_GUIDE.md            # 集成指南（给 AI 看的）
    ├── § 影响面分析
    │   - Architecture/ 需要更新或新增事件相关文档
    │   - Regulation.md 需要追加事件命名和通信约束
    │   - Decisions/ 可能需要新 ADR
    │   - Modules/ 的 service spec 需要更新事件接口
    │
    ├── § 与已有内容的潜在冲突
    │   - 如果项目已有同步调用模式，需要决定是全量迁移还是渐进
    │   - 如果项目已有日志系统，事件日志需要融入而非另建
    │
    └── § 集成后的验证清单
        - [ ] Regulation.md 包含事件通信约束
        - [ ] Architecture/ 有事件流转图
        - [ ] 相关 Meta.md 的 Context Injection Guide 已更新
        - [ ] _INDEX_REPORT 刷新，无新的超标文件
        - [ ] ADR 记录了关键决策
```

**为什么这样组织：**

**KNOWLEDGE.md 按关注点组织，不按目标位置。** 因为不同项目的 Meta/ 结构不同。知识本身是稳定的（事件驱动的核心概念不因项目而变），它在项目中的落点是变化的。AI 读了目标项目的 Meta/ 结构后，才能决定放哪里。

**INTEGRATION_GUIDE.md 是给 AI 的工作指令。** 不是"把文件 A 复制到位置 B"，而是"这块知识会影响这些位置，注意这些冲突，完成后用这个清单验证"。

**EVIDENCE.md 独立存放。** 集成后，证据不进入 Meta/ 正文——它是知识的可信度支撑。但如果有人质疑某条约束为什么这么写，可以追溯到这里。

### 集成流程

#### Step 1：AI 读取项目全貌

```
AI 的操作：
1. 读 Meta/Meta.md → 了解项目整体结构
2. 按需下钻：
   - 读 Architecture/Meta.md → 了解当前技术架构
   - 读 Core/Regulation.md → 了解已有约束
   - 读 Modules/Meta.md → 了解已有模块划分
3. 形成对项目"骨架"的理解
```

注意：AI 不需要读完所有文件。Meta.md 就是为了这个目的设计的——用 40 行概览替代 1000 行原文。

#### Step 2：AI 读取知识模块

```
AI 的操作：
1. 读 KNOWLEDGE.md → 理解这个领域的核心知识
2. 读 INTEGRATION_GUIDE.md → 了解影响面和潜在冲突
3. EVIDENCE.md → 按需参考（如果需要理解某条约束的来源）
```

#### Step 3：AI 制定集成计划

这一步是关键。AI 在动手修改任何文件之前，应该先产出一个计划：

```
集成计划（以"事件驱动架构"为例）：

1. Architecture/ 下新建或更新：
   - 如果没有专门的事件架构文档 → 创建 EventArchitecture.md
   - 如果已有 → 更新已有文档的相关章节
   - 评估是否需要新文件夹（如果内容 >150 行）

2. Regulation.md 追加：
   - § Architecture Constraints 下追加事件通信规则
   - 确认新规则与已有规则无矛盾

3. Modules/ 更新：
   - 每个受影响的 module spec 追加事件接口定义
   - 评估行数是否因此超标

4. Decisions/ 新增：
   - ADR-00XX: Event Communication Strategy
   - 记录为什么选择这种事件模式、考虑了什么替代方案

5. Meta.md 更新链：
   - Architecture/Meta.md 的 Context Injection Guide 新增事件相关场景
   - 如果新建了文件夹 → 写 Meta.md
   - 根 Meta.md 是否需要更新（通常不需要，除非新增了顶层文件夹）

6. _INDEX_REPORT 刷新：
   - 新增/修改的文件行数检查
   - 标记新的超标文件（如有）
```

#### Step 4：执行集成

AI 按计划逐步执行。这就是正常的 spec 编写/修改工作——只不过输入不是人类的口头描述，而是一个结构化的知识模块。

关键纪律：
- **每修改一个文件，立即检查行数。** 如果修改导致文件超过 150 行，当场拆分。
- **每新建一个文件夹，立即写 Meta.md。** 不要积攒。
- **每个 Meta.md 的 Context Injection Guide 必须准确。** "Read These Files" 列出的文件是否真的是那个任务场景需要的？

#### Step 5：验证

```
验证清单：
□ 所有新增/修改文件 ≤ 150 行
□ 所有新文件夹有 Meta.md
□ 受影响的 Meta.md 的 Context Injection Guide 已更新
□ Regulation.md 新增条款与已有条款无矛盾
□ ADR 完整（Context → Decision → Alternatives → Consequences）
□ _INDEX_REPORT 刷新且无遗漏
□ Progress.md 记录了这次集成（新增了什么文件、修改了什么文件、做了什么决策）

终极验证：
□ 随机选一个与新知识相关的开发任务
□ 让一个全新 AI session 通过 Meta.md 导航找到需要的上下文
□ AI 找到的上下文是否包含了新集成的知识？
□ AI 基于这些上下文生成的代码是否体现了新知识中的约束？
```

### 常见场景示例

**场景 A：给一个新项目选择技术栈**

```
你有：Product.md（产品定义）
你想：基于产品需求，选择合适的技术模块组合

流程：
1. 确定需要哪些技术领域（前端框架、后端框架、数据库、认证、部署）
2. 对每个领域，加载对应的知识模块
3. AI 读 Product.md + 各知识模块 → 推荐技术选择
4. 每个选择生成 ADR
5. Technical.md 写入技术栈
6. Architecture/ 开始填充

关键：技术选择不是独立的。数据库选择影响 ORM 选择，ORM 选择影响
Repository 层设计。AI 需要同时考虑多个知识模块的交叉影响。
```

**场景 B：给存量项目加支付功能**

```
你有：运行中的项目，Meta/ 已经有完整结构
你想：引入支付处理能力

流程：
1. AI 读项目 Meta/ 全貌（特别是 Architecture/ 和 Regulation.md）
2. AI 读支付知识模块（KNOWLEDGE.md + INTEGRATION_GUIDE.md）
3. AI 输出集成计划：
   - Architecture/ 下新建 PaymentProcessing/ 或更新已有文档
   - Regulation.md 追加幂等约束、金额精度要求
   - Decisions/ 新 ADR（幂等策略、支付网关选择）
   - DataLayer/ 更新 Schema（新增支付表）
   - Modules/ 新增 payment_service.md
4. 执行集成
5. 验证

注意潜在冲突：
- 如果项目用的不是关系数据库 → 数据模型需要适配
- 如果项目已有异步事件系统 → 支付事件需要融入已有 EventBus
- 如果项目的错误处理策略和支付领域的要求不一致 → 需要决策
```

**场景 C：升级已有模块的设计**

```
你有：项目已有一个 EventBus 实现，但是简单版
你想：引入更成熟的事件驱动架构知识来升级它

流程：
1. AI 读当前 EventBus 相关的所有 spec（Module spec + Architecture）
2. AI 读事件驱动架构知识模块
3. AI 对比"现有设计"和"知识模块建议的设计"
4. AI 输出差异分析：
   - 哪些现有设计已经满足 → 保留
   - 哪些需要增强 → 计划升级
   - 哪些需要新增 → 计划添加
5. 按差异制定集成计划
6. 执行（更新已有文档 > 新建文档）
7. 验证

关键：这不是"替换"——是"增强"。已有的设计决策和代码都要尊重。
知识模块提供的是"可能的改进方向"，不是"必须这样做"。
```

---

## Part 3：给 AI 的集成工作指令模板

当你准备让 AI 执行一次知识集成时，可以用这个 prompt 模板：

```markdown
## 任务：将「{知识领域}」知识集成到项目 spec 中

### 输入
- 项目 Meta/ 位于：{path}
- 知识模块位于：{path}

### 要求
1. 先读项目 Meta/Meta.md，理解项目结构
2. 再读知识模块的 KNOWLEDGE.md 和 INTEGRATION_GUIDE.md
3. 输出集成计划（哪些文件需要新建、哪些需要修改、预估行数）
4. 等我确认后再执行
5. 执行后跑验证清单
6. 更新 Progress.md 记录这次集成

### 约束
- 所有文件 ≤ 150 行
- 每个新文件夹必须有 Meta.md
- Regulation.md 新增条款不能与已有条款矛盾
- 重要设计决策必须有 ADR
```

---

## 附录：Meta.md 快速参考模板

```markdown
# [Folder Name]

> [One-line description of what this folder contains]

**Documents**: N | **Subfolders**: M

## Context Injection Guide

| Task Scenario | Read These Files | Lines |
|---------------|------------------|-------|
| [场景描述] | [文件列表] | ~NNN |

## Documents

| File | Lines | Summary | When to Read |
|------|-------|---------|--------------|
| [File.md](File.md) | ~NNN | [一句话摘要] | [什么时候该读] |

## Subfolders

| Folder | Purpose | Start With |
|--------|---------|------------|
| [Name/](Name/Meta.md) | [用途] | [入口文件] |

## See Also

- [相关文档](path) - [关系描述]
```
