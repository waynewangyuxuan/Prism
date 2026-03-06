# 知识注入：向已有项目加载新知识

> 集成，不是复制。新知识进入 Context OS 需要被消化和分布到正确的位置。

---

## 核心认知

新知识不能直接 cp 进项目的 spec/ 目录。spec/ 是一个有结构的活系统——有自己的组织、索引、交叉引用。新知识进来需要被**消化和分布**到已有结构的正确位置。

一个"事件驱动架构"的知识进入项目后，会散落在这些位置：
- EventBus 模式 → Architecture/ 下的相关文档
- 事件命名约束 → Regulation.md 追加条款
- "为什么选 EventBus 不选直接调用" → Decisions/ 下新 ADR
- 事件类型定义 → 对应 Module spec 的接口部分
- Meta.md 路由表 → 更新 Context Injection Guide

## 知识模块的形态

知识模块是 AI 执行集成时的**输入材料**，不是"放到某个目录下"的文件：

```
{knowledge-module}/
├── KNOWLEDGE.md           ← 知识本体（按关注点组织，不按目标位置）
├── EVIDENCE.md            ← 证据和来源
└── INTEGRATION_GUIDE.md   ← 集成指南（影响面 + 冲突点 + 验证清单）
```

**KNOWLEDGE.md 按关注点组织，不按目标位置**。因为不同项目的 spec/ 结构不同。知识本身是稳定的，它在项目中的落点是变化的。AI 读了目标项目的 spec/ 结构后，才能决定放哪里。

**INTEGRATION_GUIDE.md 是给 AI 的工作指令**。不是"把文件 A 复制到位置 B"，而是"这块知识会影响这些位置，注意这些冲突，完成后用这个清单验证"。

**EVIDENCE.md 独立存放**。集成后，证据不进入 spec/ 正文——它是知识的可信度支撑。需要追溯时查。

## 集成流程

### Step 1：AI 读取项目全貌

```
1. 读 spec/Meta.md → 了解项目整体结构
2. 按需下钻：
   - 读 Architecture/Meta.md → 了解当前技术架构
   - 读 Core/Regulation.md → 了解已有约束
   - 读相关模块的 Meta.md → 了解已有模块划分
3. 形成对项目"骨架"的理解
```

AI 不需要读完所有文件。Meta.md 就是为了这个目的设计的。

### Step 2：AI 读取知识模块

```
1. 读 KNOWLEDGE.md → 理解核心知识
2. 读 INTEGRATION_GUIDE.md → 了解影响面和潜在冲突
3. EVIDENCE.md → 按需参考
```

### Step 3：AI 制定集成计划

这一步是关键——**AI 在动手修改任何文件之前，先产出计划**：

```
集成计划示例（"支付处理"知识注入）：

1. Architecture/ 下新建 PaymentProcessing/（如果没有）
   - StateMachine.md（支付状态机）
   - IdempotencyStrategy.md（幂等设计）

2. Regulation.md 追加：
   - 幂等约束
   - 金额精度要求（Decimal，不能用 float）

3. Decisions/ 新增：
   - ADR: 幂等键策略选择
   - ADR: 支付网关选择

4. Data/ 更新：
   - Schema 新增支付相关表

5. Meta.md 更新链：
   - Architecture/Meta.md 新增 PaymentProcessing 条目
   - 根 Meta.md 的 CIG 新增支付相关任务场景
```

### Step 4：执行集成

AI 按计划逐步执行。关键纪律：
- 每修改一个文件，检查行数——超标就拆分
- 每新建一个文件夹，立即写 Meta.md
- Regulation.md 新增条款不能与已有条款矛盾
- 重要设计决策必须有 ADR

### Step 5：验证

```
□ 所有新增/修改文件行数合理
□ 所有新文件夹有 Meta.md
□ 受影响的 Meta.md 的 Context Injection Guide 已更新
□ Regulation.md 新增条款与已有条款无矛盾
□ ADR 完整（Context → Decision → Alternatives → Consequences）
□ Progress 记录了这次集成
```

**终极验证**：随机选一个与新知识相关的开发任务，让新 AI session 通过 Meta.md 导航找到需要的上下文——它找到的是否包含新集成的知识？

## 潜在冲突处理

知识注入时常见的冲突：

**已有实现不一致**：项目已有同步调用模式，但注入的知识推荐事件驱动 → 需要 ADR 决定是全量迁移还是渐进。

**已有约束冲突**：项目 Regulation 说"所有数据库操作走 Repository 层"，但支付知识模块建议直接事务 → 需要调和。

**架构差异**：知识模块假设关系数据库，但项目用的是 NoSQL → 数据模型需要适配。

**处理原则**：冲突不是 AI 自己解决的——Surface 给用户。但 AI 应该清晰地呈现冲突的双方和可能的解决方向。

## 给 AI 的集成 Prompt 模板

```markdown
## 任务：将「{知识领域}」知识集成到项目 spec 中

### 输入
- 项目 spec/ 位于：{path}
- 知识模块位于：{path}

### 要求
1. 先读项目 spec/Meta.md，理解项目结构
2. 再读知识模块的 KNOWLEDGE.md 和 INTEGRATION_GUIDE.md
3. 输出集成计划（哪些文件需要新建、哪些需要修改）
4. 等我确认后再执行
5. 执行后跑验证清单
6. 更新 Progress 记录这次集成

### 约束
- 每个新文件夹必须有 Meta.md
- Regulation.md 新增条款不能与已有条款矛盾
- 重要设计决策必须有 ADR
```

---

*知识注入 = 读项目骨架 + 读知识模块 + 制定计划 + 确认后执行 + 验证。集成不是复制——是消化和分布。*
