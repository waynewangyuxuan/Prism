# CLAUDE.md 写作指南

> Phase 3 写 CLAUDE.md 时读这个。包含必须内容、模板和 AI 行为规范。

## 本质

CLAUDE.md 回答：**AI 第一次进入这个项目，需要知道什么才能正确开始工作？**

它是 ABI（行为契约），不是文档。是**指针**不是**数据**——指向 spec/ 不重复 spec/。

## 必须包含

### 1. 项目一句话定义
```markdown
这是 **{项目名}**，{一句话描述}。
```

### 2. 技术栈
列表形式，快速扫描。

### 3. 当前阶段
影响 AI 决策——MVP 可走捷径，production 必须严格。

### 4. "先读 Spec 再写代码"铁律
没有这条 AI 会直接写代码不看 spec。

### 5. 开始工作的步骤
```markdown
## 开始工作
1. 读 spec/Meta.md
2. 读 spec/Core/Regulation.md
3. 读 spec/Progress/LATEST.md
4. 按 Meta.md 的 Context Injection Guide 加载任务上下文
```

### 6. 团队信息（如有）
谁在做什么。

## 可选内容
- 快速参考表（常用路径、常用命令）
- 当前 Milestone
- 已知问题/注意事项

## 不该包含
- 不重复 spec 内容（指向它）
- 不写详细架构（那是 Architecture/ 的事）
- 不写代码规范（那是 Regulation 的事）
- 不写历史（那是 Progress/ 的事）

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
| spec/Progress/LATEST.md | 最近进展 |
```

## AI 行为规范（写进 CLAUDE.md 的内容）

这些规范应该体现在 CLAUDE.md 的"开始工作"和"铁律"中：

**启动流程**：CLAUDE.md → spec/Meta.md → Regulation → Progress/LATEST.md → 按需加载。

**导航规则**：
- 按 Meta.md 路由下钻，不盲目全读
- 不确定读什么 → 告诉用户，让用户指引

**写入规则**：
- 改了代码就检查相关 spec 是否需要更新
- Session 结束写 Progress
- 新建文件/文件夹立即更新相关 Meta.md

**行为边界**：
- 应该主动做：遵守 Regulation、写 Progress、发现问题 Surface 给用户
- 应该请示：修改 Regulation、重大结构调整、发现矛盾时的决策
- 不应该做：不看 Meta.md 就开始、忽略 Regulation、跳过 Progress

## 什么时候更新 CLAUDE.md

技术栈变了、阶段变了、团队变了、spec 有重大重组。不需要频繁更新。
