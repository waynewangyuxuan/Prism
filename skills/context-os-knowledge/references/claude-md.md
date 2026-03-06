# CLAUDE.md 规范

## 本质

AI 看到的第一个文件。回答"这个项目是什么、我怎么开始工作"。
是 ABI（行为契约）——**指针不是数据**，指向 spec/ 不重复 spec/。

## 必须包含

1. **项目一句话定义**：`这是 **{名}**，{一句话}`
2. **技术栈**：列表形式
3. **当前阶段**：影响 AI 决策（MVP vs production）
4. **"先读 Spec 再写代码"铁律**：没有这条 AI 会直接写代码
5. **开始工作的步骤**：spec/Meta.md → Regulation → Progress/LATEST.md → 按需加载
6. **团队信息**（如有）：谁在做什么

## 可选包含
- 快速参考表（常用路径）
- 当前 Milestone
- 已知问题/注意事项

## 不该包含
- 不重复 spec 内容
- 不写详细架构（Architecture/ 的事）
- 不写代码规范（Regulation 的事）
- 不写历史（Progress/ 的事）

## 模板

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
```

## 什么时候更新

技术栈变了、阶段变了、团队变了、spec 有重大重组。相对稳定，不需频繁更新。

## 与 Meta.md 的关系

CLAUDE.md 是**入口**（"进来先读这个"），Meta.md 是**导航**（"接下来按需读这些"）。两者配合完成从冷启动到有上下文可以工作的完整路径。

## 位置

项目根目录。这是约定——Claude Code、Cursor 等工具会自动读取。
