# CLAUDE.md：项目入口

> AI 看到的第一个文件。它是 ABI（行为契约），不是文档——不重复 spec 内容，只给指引。

---

## 本质

CLAUDE.md 回答一个问题：**AI 第一次进入这个项目，需要知道什么才能正确开始工作？**

它不是 README（面向人类用户），不是 PRD（面向产品定义），不是 Contributing Guide（面向贡献者）。它是**给 AI 的启动指令**。

## 必须包含的内容

### 1. 项目一句话定义

AI 需要在一句话内知道"这个项目是什么"。这决定了它后续所有行为的上下文基调。

```markdown
这是 **Inxtone**，一个 AI 原生的 SaaS 产品，核心功能是 AI 对话生成。
```

不需要长篇介绍。一句话。

### 2. 技术栈

AI 需要知道用什么语言、什么框架，才能生成正确的代码。

```markdown
## 技术栈
- Frontend: Next.js 14 + TypeScript + Tailwind
- Backend: Node.js + Express
- Database: PostgreSQL + Prisma
- Testing: Vitest + Playwright
```

列表形式，快速扫描。

### 3. 当前阶段

项目是在 MVP 阶段还是 production？这影响 AI 的决策——MVP 阶段可以走捷径，production 阶段必须严格。

```markdown
## 当前阶段
Phase 2: 核心功能开发（MVP 已完成，正在添加支付和团队功能）
```

### 4. "先读 Spec 再写代码"铁律

这是最关键的行为约束。没有这条，AI 会直接开始写代码而不看 spec。

```markdown
## 铁律
**先读 Spec，再写代码。** 不要基于猜测开发。所有产品定义、架构约束、编码规范都在 spec/ 中。
```

### 5. 开始工作的步骤

具体的启动流程，不是"建议"，是"必须"。

```markdown
## 开始工作
1. 读 spec/Meta.md（了解项目全貌和上下文路由）
2. 读 spec/Core/Regulation.md（了解硬约束）
3. 读 spec/Progress/LATEST.md（了解最近发生了什么）
4. 根据当前任务，按 Meta.md 的 Context Injection Guide 加载需要的上下文
```

### 6. 团队信息（如有）

多人协作时，AI 需要知道谁在做什么。

```markdown
## 团队
| 成员 | 角色 | 负责领域 |
|------|------|---------|
| Wayne | Lead | Architecture, AI |
| Alex | Dev | Frontend, UI |
```

## 可选包含的内容

- **快速参考表**：常用路径、常用命令
- **当前 Milestone**：正在做什么阶段性目标
- **已知问题/注意事项**：特殊情况提醒

## 不该包含的内容

- **不重复 spec 内容**：不要把 Product.md 的内容复制进来。指向它。
- **不写详细架构**：那是 Architecture/ 的事。
- **不写代码规范**：那是 Regulation.md 的事。
- **不写历史**：那是 Progress/ 的事。

CLAUDE.md 是**指针**，不是**数据**。

## 什么时候更新

- 技术栈变了
- 项目阶段变了
- 团队成员变了
- spec 的目录结构有重大重组（比如从 Meta/ 改名为 spec/）
- 工作流程有重大变化

不需要频繁更新。CLAUDE.md 是相对稳定的——它描述的是项目的"元信息"，不是项目的"进度"。

## 位置

**项目根目录**。这是约定。AI tools（Claude Code、Cursor 等）会自动读取根目录的 CLAUDE.md。

```
my-project/
├── CLAUDE.md          ← 这里
├── spec/
├── src/
├── ...
```

## 完整模板

```markdown
# {项目名}

> {一句话定义}

## 技术栈
- {列出主要技术}

## 当前阶段
{Phase N: 描述}

## 铁律
**先读 Spec，再写代码。** 详细 spec 在 spec/ 目录。

## 开始工作
1. 读 spec/Meta.md
2. 读 spec/Core/Regulation.md
3. 读 spec/Progress/LATEST.md
4. 按 Meta.md 的 Context Injection Guide 加载任务上下文

## 团队（如有）
| 成员 | 角色 | 负责领域 |

## 快速参考
| 路径 | 内容 |
|------|------|
| spec/Meta.md | 项目全貌路由 |
| spec/Core/Regulation.md | 开发硬约束 |
| spec/Progress/LATEST.md | 最近 48h 进展 |
| spec/Todo.md | 延期任务 |
```

## 与 Meta.md 的关系

CLAUDE.md 是**入口**——"进来先读这个"。
Meta.md 是**导航**——"接下来按需读这些"。

CLAUDE.md 告诉 AI "去读 spec/Meta.md"，Meta.md 告诉 AI "根据你的任务，去读这些具体文件"。

两者配合完成从"AI 冷启动"到"AI 有了足够上下文可以开始工作"的完整路径。

---

*CLAUDE.md = 项目入口 = AI 的第一句话。简短、指令式、指向 spec/ 不重复 spec/。*
