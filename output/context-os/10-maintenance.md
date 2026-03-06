# Context OS 的维护与演化

> 项目在长大，Context OS 要跟着长。不维护的文档系统会退化成废物。

---

## 日常维护

### 每个 session 结束时

- 写 Progress 条目（做了什么、改了哪些文件、下一步）
- 更新 Todo.md（新发现的待办、完成的打勾）
- 如果新建了文件/文件夹 → 更新相关 Meta.md

这是最小维护成本。如果只做一件事，做这个。

### 每周或每个 sprint

- 检查有没有明显过长的文件需要考虑拆分
- 检查 Meta.md 的 Context Injection Guide 是否还准确（新增的功能有没有对应的任务场景）
- Milestone 更新（进度、优先级变化、新发现的风险）

### 每个 Milestone 结束时

- 回顾 Decisions/——有没有需要记录但漏掉的 ADR
- 检查 Regulation.md——有没有在实践中发现需要调整的约束
- 检查整体结构——有没有文件夹长得太大需要重组

## 拆分的决策

### 什么时候该拆

- 文件超过 150 行是一个信号，但**不是自动触发器**
- 更重要的信号：**你在同一个文件里找信息变困难了**
- 如果内容逻辑紧密、拆了反而破坏可读性，180 行也可以不拆
- 如果内容松散、每次只需要读其中一部分，120 行也可以考虑拆

### 怎么决定拆分维度

问自己：**拆完之后，每个小文件是不是能独立消费？**

- 读 A 还是必须同时读 B 才能理解 → 拆分维度不对
- 读 A 就能完整理解 A 的主题 → 拆分维度正确

常见的拆分维度：
- **按关注点**：Regulation.md → CodeStyle + Testing + Architecture + Security
- **按功能模块**：Product.md → UserStories + Interfaces + MVP
- **按时间**：Progress.md → Progress/ 目录，每 session 一文件

### 拆分流程

1. 决定拆分维度
2. 创建文件夹，把内容分到各个文件
3. 写该文件夹的 Meta.md（Context Injection Guide + 文件清单）
4. 更新上级 Meta.md（新增 Subfolder 条目）
5. 删除原来的长文件

## 处理过时内容

### Stale 的信号

- Progress 里提到的文件已经不存在
- Meta.md 里列的文件行数跟实际差很多
- Regulation 里的约束在实践中已经不再遵守
- ADR 里的决策已经被推翻但没有新 ADR

### 处理方式

**更新优于删除**。如果内容过时了，先更新；如果完全无用了，移到 archive/；尽量不直接删除。

**Meta.md 是清理的入口**。如果你定期维护 Meta.md（检查链接是否有效、行数是否准确），过时内容自然会被发现。

## 结构重组

### 什么时候需要重组

- 项目方向有重大变化（比如从 B2C 转 B2B）
- 技术栈有重大变化（比如从 monolith 转 microservice）
- 团队规模变化（从 1 人变 4 人，需要加协作机制）

### 怎么重组

把重组当作一次局部的 Bootstrap——Audit 现有结构 → Triage 每个组件 → 重新 Structure。

记录一个 ADR 解释为什么重组、重组了什么。

## AI 作为维护者

Context OS 的一个独特优势：**AI 既是使用者也是维护者**。

AI 在每个 session 中天然地读 Meta.md、读 Progress、按 Regulation 工作。如果发现：
- Meta.md 有错误 → 可以顺手修
- 某个文件明显超标 → 可以提议拆分
- Regulation 跟实际不符 → 可以 Surface 给用户

**但 AI 不应该自作主张做重大结构调整**——这需要用户确认。AI 的角色是发现问题和提议，不是单方面决策。

---

*维护的核心：每个 session 结束写 Progress + 更新 Meta.md。定期检查过长文件和过时内容。AI 是天然的维护者。*
