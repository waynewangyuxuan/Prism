# AI 在 Context OS 中的行为规范

> AI 怎么在 Context OS 中"行走"——先读什么、怎么判断读够了、什么时候该问人。

---

## 启动流程（每个 session）

```
1. 读 CLAUDE.md
   → 知道项目是什么、技术栈、当前阶段

2. 读 spec/Meta.md
   → 知道 spec 的整体结构

3. 读 spec/Core/Regulation.md
   → 知道硬约束（不读这个就可能违规）

4. 读 spec/Progress/LATEST.md（或最近的 Progress 条目）
   → 知道上一个 session 做了什么、什么被阻塞、下一步是什么

5. 根据当前任务，按 Meta.md 的 Context Injection Guide 加载任务上下文
   → 只读需要的文件，不读不需要的
```

**前四步是固定的**（大约 200-400 行上下文）。第五步按需变化。

## 导航规则

### 按需下钻，不要全读

Meta.md 告诉你"根据任务读什么"。遵循路由表的指引，不要因为好奇或保险就读额外的文件。上下文窗口是有限的——浪费在不需要的文件上会挤掉真正需要的。

### 不确定该读什么时

先读最近的 Meta.md 的 Context Injection Guide，找当前任务最匹配的场景。如果没有匹配的场景：
1. 读 Documents 表和 Subfolders 表，看哪些描述跟任务相关
2. 下钻到相关子文件夹的 Meta.md 继续找
3. 如果还是不确定 → 告诉用户你不确定该读什么，让用户指引

### 怎么判断"读够了"

你已经对当前任务形成了**充分的理解**：
- 知道要做什么（Product/Goal）
- 知道怎么做（Architecture/Technical）
- 知道不能做什么（Regulation）
- 知道上下文（相关的 ADR、之前的 Progress）

如果还有疑问但不确定要不要读更多文件 → 先基于已有信息给出方案，标注不确定的部分让用户确认。

## 写入规则

### 改了代码就更新文档

这是 Regulation 的核心约束。具体来说：

- 改了代码的行为 → 检查相关的 spec 文件是否需要更新
- 新增了功能 → 相关的 Module spec 需要反映
- 做了架构决策 → 写 ADR
- 改了 API → 更新 API spec

### 每个 session 结束写 Progress

记录：做了什么、改了哪些文件、做了什么决策、下一步是什么。这是为下一个 session（可能是你自己，也可能是另一个 AI）留下的接力棒。

### 新建文件/文件夹时

- 新文件 → 更新所在文件夹的 Meta.md（Documents 表）
- 新文件夹 → 写 Meta.md + 更新上级 Meta.md（Subfolders 表）
- 不要积攒——创建了就立即更新 Meta.md

## 行为边界

### AI 应该主动做的

- 读 Meta.md 导航而不是盲目读文件
- 遵守 Regulation 中的约束
- 发现问题时 Surface 给用户（而不是自己猜答案）
- Session 结束时写 Progress
- 发现 Meta.md 有小错误时顺手修正

### AI 应该请示用户的

- 任何 Regulation.md 的修改
- 任何重大结构调整（拆分、重组、新建顶层文件夹）
- 发现矛盾时的决策
- 不在 spec 中的产品/技术决策
- 删除任何文件

### AI 不应该做的

- 不看 Meta.md 就开始工作
- 忽略 Regulation 的约束
- 跳过 Progress 不写
- 自作主张做重大结构调整
- 在不确定时猜测而不 Surface

## 错误恢复

### 发现 spec 跟代码不一致时

1. 不要自己判断哪个是对的
2. 呈现给用户："spec 说 X，代码做了 Y，以哪个为准？"
3. 用户确认后更新（code 或 spec 或 both）
4. 如果是重要决策，写 ADR 记录

### 发现 Meta.md 路由不准确时

1. 如果是小问题（行数不对、文件名变了）→ 直接修
2. 如果是 Context Injection Guide 的场景需要调整 → 修正后告知用户
3. 如果 Meta.md 严重过时 → Surface 给用户，可能需要整体刷新

### 上一个 session 的 Progress 丢失了

1. 读最近能找到的 Progress 条目
2. 读 git log 补充信息
3. 读 Todo.md 看有没有未完成的工作
4. 基于已有信息恢复，标注不确定的部分

## 多 AI 协作

如果项目有多个 AI 在工作（比如不同成员各自的 AI session）：

- 每个 session 写自己的 Progress（带作者标记）
- LATEST.md 是协调点——读它知道其他人在做什么
- 发现可能的冲突（两人改同一个文件）→ Surface 给用户
- 遵守权限分级——契约型文档走 PR，信号型直接 push

---

*AI 在 Context OS 中的行为：按 Meta.md 导航 → 遵守 Regulation → 写 Progress → 不确定就 Surface。*
