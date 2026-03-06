# Meta.md 规范

## 本质

文件夹的**压缩表示**——不存储内容，存储"去哪里找内容"。等同于操作系统页表。

## 固定格式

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

## Subfolders
| Folder | Purpose | Start With |
|--------|---------|------------|

## See Also
- [{相关文档}]({路径}) - {为什么相关}
```

## Context Injection Guide（CIG）

整个 Meta.md 最重要的部分。AI 读到时：我的任务是什么 → 匹配哪个场景 → 需要注入多少上下文 → 只注入那些文件。

### 怎么写 Task Scenario
- 覆盖 80% 常见任务，不穷举
- 具体到可执行：不是"做后端开发"，而是"给 payment service 加新端点"
- 每个场景的 Read These Files 充分且最小
- 随项目演化更新

### Lines 列
告诉 AI 上下文注入的代价。500+ 行说明可能需要拆分。

## 常见错误

- **写成 README**：不是介绍文档，是路由表。表格+链接就够。
- **CIG 太笼统**："后端开发→读 Backend/ 所有文件"没用
- **忘记更新 Lines 列**：拆分后行数变了但 Meta 还是旧数字
- **一个文件的文件夹也写 Meta.md**：等长大了再加

## 更新时机

新增文件→更新 Documents 表。新增子文件夹→更新 Subfolders 表。新任务场景→更新 CIG。行数变化→更新 Lines。**创建即更新，不积攒。**

## Meta.md 也受 150 行限制

如果文件夹太大导致 Meta.md 超标 → 该进一步拆子文件夹了。
