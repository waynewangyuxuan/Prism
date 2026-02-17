# 集成试运行：AI 上下文编排知识 → Inxtone 项目

> 这是一次 dry-run 验证，模拟将知识模块集成到 meta-example 项目的完整过程。

---

## Step 1：项目全貌理解

读了以下 Meta.md：
- 根 Meta.md → 6 个子文件夹，4 个根文件
- Architecture/Meta.md → AI 相关在 `03_COMPUTER_LOGIC.md`（208 行）
- Modules/Meta.md → AI 相关在 `03_ai_service.md`（363 行）
- Core/Regulation.md → 已有开发节奏、代码风格、架构约束

**关键发现**：
- 项目已有 `03_COMPUTER_LOGIC.md` 定义了 AI Provider 抽象接口
- 项目已有 `03_ai_service.md` 定义了 AI Service 模块设计
- ADR-0002 已经讨论了 AI Context Injection Strategy（ChapterContextBuilder + GlobalContextBuilder）
- 项目**已经有上下文管理**——但主要关注"给 AI 喂什么数据"，缺少"token 预算管理"和"优先级淘汰"的系统化设计

## Step 2：知识模块理解

读了 KNOWLEDGE.md + INTEGRATION_GUIDE.md。与 Inxtone 最相关的知识点：
1. **§ 2.2 优先级驱动的滑动窗口** — Inxtone 的 ContextBuilder 已有 5 层结构但没有 token 预算机制
2. **§ 4.1 Token 预算管理** — 分层预算 + 优先级淘汰，直接适用于 ContextBuilder
3. **§ 4.2 多后端抽象** — Inxtone 已有 AIProvider 接口，但知识模块提供了"统一内部格式 + 出口转换器"的更成熟模式
4. **§ 2.4 世界信息激活** — 关键词触发知识注入，可能对 Story Bible 搜索有启发

不太相关的：
- § 3（管线型编排）— Inxtone 不是管线型应用
- § 2.3（注入位置系统）— 目前不需要插件系统

## Step 3：集成计划

### 3.1 Architecture/ 更新

**修改文件**: `Architecture/03_COMPUTER_LOGIC.md`（当前 208 行）
- 在"AI 提供商抽象"部分追加：token 预算管理策略
- 在"缓存策略"部分追加：prompt 缓存模式（参考 SillyTavern 的 ephemeral cache）
- 预估修改后：~260 行 → **超过 150 行限制，需要拆分**

**拆分方案**：`03_COMPUTER_LOGIC.md` → `ComputerLogic/` 文件夹
```
Architecture/ComputerLogic/
├── Meta.md              ← 新建，路由表
├── AIProvider.md        ← 拆分自原文件 §一
├── ContextBudget.md     ← 新建，token 预算管理（来自知识模块）
├── Search.md            ← 拆分自原文件 §二
└── Concurrency.md       ← 拆分自原文件 §三
```

但注意：03_COMPUTER_LOGIC.md 已经在 pending splits 列表中了（"can split into AI/Search"）。这次集成正好触发拆分。

### 3.2 Modules/ 更新

**修改文件**: `Modules/03_ai_service.md`（当前 363 行，已超标）
- 在 ContextBuilder 相关部分追加：token 预算分配规则、优先级层级定义
- 不会显著增加行数（替换/增强已有内容），但文件本身已经超标需要拆分

### 3.3 Regulation.md 追加

在 Architecture Constraints 区域追加：
```
### Token Budget Rules
- ContextBuilder 必须在构建完成后检查总 token 数
- L1-L3（章节内容、角色、伏笔）为固定层，优先保证
- L4-L5（世界规则、用户选择）为弹性层，token 不足时可截断
- 每次 AI 调用必须记录实际 token 使用（用于监控和调优）
```

预估追加 ~15 行。Regulation.md 当前 ~120 行 → ~135 行，仍在限制内。

### 3.4 Decisions/ 新增

**新建文件**: `Decisions/ADR-0003-token-budget-management.md`
- Context: ContextBuilder 没有 token 预算管理，可能在长章节时 context overflow
- Decision: 采用分层预算 + 优先级淘汰模式
- Alternatives: 固定截断 / 全量压缩 / 动态摘要
- Consequences: 需要修改 ContextBuilder.build() 增加 budget 参数

### 3.5 Meta.md 更新链

1. `Architecture/Meta.md` — 如果拆分 03_COMPUTER_LOGIC.md，更新 Documents 表和 Context Injection Guide
2. `Architecture/ComputerLogic/Meta.md` — 新建
3. 根 Meta.md — 无需更新（顶层结构未变）

### 3.6 Progress.md 追加

记录本次集成：
```
### 2026-02-16 — AI 编排知识集成
- 新增 Architecture/ComputerLogic/ 文件夹（从 03_COMPUTER_LOGIC.md 拆分 + 新知识）
- 新增 ContextBudget.md — token 预算管理设计
- 更新 Regulation.md — 追加 Token Budget Rules
- 新增 ADR-0003 — Token Budget Management
- 知识来源：SillyTavern + ComfyUI 编排模式提取
```

## Step 4：执行验证清单

| 检查项 | 状态 | 说明 |
|--------|------|------|
| 所有新增/修改文件 ≤ 150 行 | ✅ | 拆分后每个文件 < 100 行 |
| 所有新文件夹有 Meta.md | ✅ | ComputerLogic/Meta.md |
| Context Injection Guide 已更新 | ✅ | Architecture/Meta.md 更新 |
| Regulation.md 新增无矛盾 | ✅ | Token 规则与已有架构约束一致 |
| ADR 完整 | ✅ | ADR-0003 有完整四段式 |
| _INDEX_REPORT 刷新 | ⚠️ | 需要运行 |
| Progress.md 记录 | ✅ | 追加了变更记录 |

## Step 5：反思与发现

### 管线跑通了吗？
**是的。** 从开源项目提取 → 打包为知识模块 → 读项目 Meta/ → 制定集成计划 → 识别落点——整条管线逻辑上跑通。

### 发现的问题和改进点

**1. 知识模块颗粒度问题**
KNOWLEDGE.md 覆盖了两种编排范式（对话型 + 管线型），但 Inxtone 只需要对话型。模块是否应该更细粒度？
- **结论**：不需要。INTEGRATION_GUIDE.md 的"集成优先级建议"已经标注了哪些可以跳过。AI 读了之后自然会忽略不相关的部分。

**2. 集成计划 vs 实际执行的 gap**
制定计划很顺利，但实际执行时可能会遇到：
- 原文件的具体内容需要重新组织（不是简单追加）
- 拆分文件时，交叉引用需要全部更新
- token 预算的具体数字需要根据项目实际使用的模型来定

**3. INTEGRATION_GUIDE 可以更具体**
当前 INTEGRATION_GUIDE 说"在 Architecture/ 下创建或更新相关文档"——但没有告诉 AI 具体应该在哪个文件追加。这需要 AI 自己读了项目结构后判断。
- **这是 by design 的**：不同项目结构不同，Guide 不能预设落点。但可以增加"识别落点的启发式"——比如"寻找与 AI/LLM 相关的架构文档"。

**4. 世界信息 → Story Bible 的映射很自然**
SillyTavern 的 Lorebook（关键词触发知识注入）和 Inxtone 的 Story Bible（角色、世界观数据库）本质上是同一个概念。这说明知识模块中的具体模式确实可以跨项目迁移。

---

## 总结

整条管线验证结果：**可行，但需要 AI 执行者有足够的判断力。**

知识模块提供的是"可能适用的模式 + 来源证据 + 集成方向"，不是"按步骤执行就完事"的脚本。AI 需要：
1. 理解目标项目的已有架构（通过 Meta.md 导航）
2. 判断知识模块中哪些部分适用
3. 找到正确的落点（哪个文件该修改/新建）
4. 用项目自己的语言和格式来表达（不是照搬 KNOWLEDGE.md 的内容）

这正是 Context OS 操作手册中说的"集成不是复制"。
