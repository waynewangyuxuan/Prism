# Meta.md 写作指南

> Phase 3 写 Meta.md 时读这个。包含固定格式和 Context Injection Guide 写法。

## 本质

Meta.md 是文件夹的**压缩表示**——不存储内容，存储"去哪里找内容"的指引。等同于操作系统的页表。

## 固定格式模板

```markdown
# [Title]
> [One-line description]
**Documents**: N | **Subfolders**: M

## Context Injection Guide
| Task Scenario | Read These Files | Lines |
|---------------|------------------|-------|
| {具体任务} | {文件列表} | ~{行数} |

## Documents
| File | Lines | Summary | When to Read |
|------|-------|---------|--------------|
| {文件名} | ~{行数} | {一句话} | {什么时候读} |

## Subfolders
| Folder | Purpose | Start With |
|--------|---------|------------|
| {文件夹} | {管什么} | {文件夹}/Meta.md |

## See Also
- [{相关文档}]({路径}) - {为什么相关}
```

## Context Injection Guide：怎么写

这是整个 Meta.md 最重要的部分——**任务到上下文的路由表**。

### 决定列哪些 Task Scenario

- **覆盖 80% 的常见任务**，不需要穷举
- **具体到可执行**：不是"做后端开发"，而是"给 payment service 加新端点"
- **每个场景的 Read These Files 是充分且最小的**：去掉任何一个文件就不够了
- **随项目演化更新**

### Lines 列的作用

告诉 AI 这次上下文注入的"代价"。500+ 行说明可能需要进一步拆分。

## 常见错误

- **写成 README**：Meta.md 不是介绍文档，是路由表。表格+链接就够。
- **CIG 太笼统**："后端开发→读 Backend/ 所有文件"没用。要具体到 service + 文件。
- **忘记更新 Lines 列**：拆分后行数变了但 Meta.md 还是旧数字。
- **一个文件的文件夹也写 Meta.md**：等文件夹长大了再加。

## 什么时候更新

- 文件夹内新增文件 → 更新 Documents 表
- 新增子文件夹 → 更新 Subfolders 表
- 发现新的常见任务场景 → 更新 CIG
- 文件行数显著变化 → 更新 Lines 列

**关键纪律：新建文件/文件夹时立即更新相关 Meta.md。不积攒。**
