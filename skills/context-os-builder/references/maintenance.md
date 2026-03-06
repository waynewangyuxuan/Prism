# 维护与演化指引

> Phase 5 交付时作为后续维护建议给用户。

## 日常维护（最低要求）

### 每个 session 结束时
- 写 Progress 条目（做了什么、改了哪些文件、下一步）
- 更新 Todo.md（新待办、完成的打勾）
- 新建了文件/文件夹 → 更新相关 Meta.md

### 每周或每个 sprint
- 检查有没有过长文件需要考虑拆分
- Context Injection Guide 是否还准确
- Milestone 更新（进度、优先级变化）

### 每个 Milestone 结束时
- 回顾 Decisions/——漏掉的 ADR
- Regulation 是否需要调整
- 整体结构是否需要重组

## 处理过时内容

### Stale 的信号
- Progress 提到的文件已不存在
- Meta.md 里的行数跟实际差很多
- Regulation 约束在实践中已不再遵守
- ADR 的决策已被推翻但没有新 ADR

### 处理方式
- **更新优于删除**：过时了先更新；完全无用了移到 archive/
- **Meta.md 是清理入口**：定期检查链接和行数，过时内容自然会被发现

## 结构重组

### 什么时候需要
- 项目方向重大变化
- 技术栈重大变化
- 团队规模变化

### 怎么做
当作一次局部 Bootstrap——Audit → Triage → Structure。记录 ADR 解释重组原因。

## AI 作为维护者

AI 每个 session 天然读 Meta.md、Progress、Regulation。发现问题时：
- Meta.md 小错误 → 顺手修
- 文件明显超标 → 提议拆分
- Regulation 跟实际不符 → Surface 给用户
- **重大结构调整 → 必须用户确认**
