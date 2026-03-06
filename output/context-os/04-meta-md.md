# Meta.md：文件夹导航

> 每个文件夹的"封面"。Context OS 的核心接口——任务到上下文的路由表。

---

## 本质

Meta.md 是文件夹的**压缩表示**。7000 行 spec 压缩成 40 行 Meta.md——压缩比 175:1。但这不是有损压缩（信息没有丢失），也不是无损压缩（没有编码算法还原）。它是**导航压缩**——不存储内容，存储"去哪里找内容"的指引。

这和操作系统的页表完全同构：页表不存储数据，存储"数据在哪里"。大小是整个内存空间的极小比例。查询成本极低。

## 固定格式

每个 Meta.md 遵循同一个模板：

```markdown
# [Title]
> [One-line description]
**Documents**: N | **Subfolders**: M

## Context Injection Guide
| Task Scenario | Read These Files | Lines |
|---------------|------------------|-------|
| 做 AI 对话功能 | 03_COMPUTER_LOGIC.md | ~208 |
| 改支付流程 | PaymentProcessing/StateMachine.md, Core/Regulation.md §Payment | ~180 |
| 修 UI bug | Frontend/Components/Meta.md → 按组件找 | ~100 |

## Documents
| File | Lines | Summary | When to Read |
|------|-------|---------|--------------|
| Product.md | ~120 | PRD 核心定义 | 需要理解产品需求时 |
| Technical.md | ~80 | 技术栈参考 | 需要技术决策时 |

## Subfolders
| Folder | Purpose | Start With |
|--------|---------|------------|
| Architecture/ | 系统设计 | Architecture/Meta.md |
| Frontend/ | 前端设计+组件 | Frontend/Meta.md |

## See Also
- [Regulation.md](Core/Regulation.md) - 跨模块的硬约束
```

## Context Injection Guide：核心接口

**这是整个系统的关键。** 它不是目录，不是索引——它是一个**任务到上下文的路由表**。

AI 读到它时的操作：
1. 我当前的任务是什么？（比如"实现 AI 对话生成"）
2. 匹配路由表的哪个场景？（"AI/Search → 03_COMPUTER_LOGIC.md"）
3. 那个场景需要注入多少上下文？（"208 行"）
4. 只注入那 208 行。

### 怎么决定列哪些 Task Scenario

这是写 Meta.md 时最需要判断的决策。原则：

**覆盖 80% 的常见任务**。不需要列出所有可能的任务场景——列出团队最常做的事。

**具体到可执行**。不是"做后端开发"（太宽泛），而是"给 payment service 加新端点"（可以直接对应文件）。

**每个场景的 Read These Files 是充分且最小的**。充分 = 只读这些就能开始工作，最小 = 去掉任何一个文件就不够了。

**随着项目演化更新**。项目初期可能只有两三个场景，后来加到十几个。这是正常的。

### Lines 列为什么重要

Lines 列告诉 AI 这次上下文注入的"代价"。如果一个场景需要 500+ 行，说明可能需要进一步拆分。AI 也可以据此判断"我的上下文窗口还能容纳多少其他信息"。

## Documents 表

列出文件夹内所有文件。每个条目四列：

- **File**：文件名（带链接）
- **Lines**：行数（用 ~ 表示近似值，不需要精确到个位）
- **Summary**：一句话说这个文件是什么
- **When to Read**：什么任务场景下该读它

When to Read 是 Context Injection Guide 的补充——CIG 是从任务找文件，When to Read 是从文件角度说"我在什么情况下有用"。

## Subfolders 表

列出子文件夹。每个条目三列：

- **Folder**：文件夹名（链接到其 Meta.md）
- **Purpose**：这个文件夹管什么
- **Start With**：进入这个文件夹该先读什么（通常是它的 Meta.md）

## See Also

交叉引用。指向其他文件夹中相关的文档。这解决了"知识跨文件夹关联"的问题——比如 Architecture/ 的 Meta.md 可能 See Also 指向 Core/Regulation.md 的架构约束部分。

## 层级导航

Meta.md 构成一个导航树：

```
spec/Meta.md（根 Meta）
    ↓ 按任务匹配
spec/Architecture/Meta.md（二级 Meta）
    ↓ 按任务匹配
spec/Architecture/PaymentProcessing/Meta.md（三级 Meta）
    ↓ 找到具体文件
spec/Architecture/PaymentProcessing/StateMachine.md
```

AI 从根开始，沿着任务匹配的路径逐层下钻。每一层只需要读几十行 Meta.md 就能决定下一步读什么。这就是**多级页表**——不需要一次性加载整个页表，按需遍历就够了。

**Meta.md 本身也受 150 行限制。** 如果一个文件夹下有太多文件导致 Meta.md 超标，说明这个文件夹该进一步拆子文件夹了。

## 什么时候更新 Meta.md

- 文件夹内新增了文件 → 更新 Documents 表
- 新增了子文件夹 → 更新 Subfolders 表
- 发现新的常见任务场景 → 更新 Context Injection Guide
- 文件行数有显著变化 → 更新 Lines 列
- 文件被删除或重组 → 清理过时条目

**关键纪律：每次新建文件/文件夹时，立即更新相关 Meta.md。不要积攒。**

## 常见错误

**把 Meta.md 写成 README**：Meta.md 不是给人类阅读的介绍文档，它是给 AI 的路由表。不需要叙述性文字，表格 + 链接就够了。

**Context Injection Guide 太笼统**：写"后端开发 → 读 Backend/ 所有文件"没有用。要具体到"给 user service 加端点 → 读 Backend/UserService/API.md + Core/Regulation.md §API"。

**忘记更新 Lines 列**：文件拆分后行数变了但 Meta.md 还是旧数字，会误导 AI 对上下文量的预估。

**每个文件夹只有一个文件却也写了 Meta.md**：一个文件的文件夹不需要 Meta.md——Meta.md 本身就比那个文件的价值还低。等文件夹长大了再加。

---

*Meta.md = 文件夹封面 = 上下文路由表。固定格式，核心是 Context Injection Guide。每个文件夹一个，随内容演化更新。*
