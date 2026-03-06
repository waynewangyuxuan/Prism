---
name: context-os-knowledge
description: >
  Context OS 的概念百科和操作指南。解答关于 Context OS 设计理念、核心机制、
  文件格式、维护规范的一切问题。当用户问"Context OS 是什么"、"三条规则是什么"、
  "Meta.md 怎么写"、"CLAUDE.md 应该包含什么"、"文件太长了怎么拆"、"Regulation
  怎么写才有效"、"Progress 怎么记"时触发。也适用于 AI 在 Context OS 项目中工作时
  需要查阅操作规范的场景——比如"这个文件该不该拆"、"Meta.md 要不要更新"、
  "ADR 格式是什么"。如果用户的问题是关于理解或使用 Context OS（而不是从零搭建），
  用这个 skill 而不是 context-os-builder。
---

# Context OS Knowledge

这个 skill 是 Context OS 的认知层——回答"是什么"、"为什么"、"怎么做"。
不执行搭建流程（那是 context-os-builder 的事），而是提供概念解释和操作指导。

## 两种使用场景

### 场景 A：用户在学习 Context OS
用户提问 → 在 references/ 中找到对应知识 → 用自己的话解释（不照搬原文）。

重点是**让用户理解 why**，不是背诵规则。比如用户问"为什么是 150 行"，
不只是说"这是 AI 注意力的有效页大小"，而是解释背后的认知——AI 消费 150 行内的
文档时完整性最高，超过就开始遗漏细节，这个数字在实践中被反复验证。

### 场景 B：AI 在 Context OS 项目中工作，需要查规范
AI 遇到具体操作问题 → 加载对应 reference → 给出明确的操作指导。

这种场景下要**直接给答案**，不需要解释哲学。比如"Meta.md 的 Context Injection
Guide 该列几个场景"→ 答：覆盖 80% 常见任务即可，不需要穷举。

## 知识地图

Context OS 的知识分布在以下维度，每个维度对应一个 reference 文件：

| 问题域 | Reference | 典型问题 |
|--------|-----------|---------|
| 是什么 | `references/concepts.md` | "Context OS 是什么"、"MMU+ABI 是什么意思"、"跟普通文档有什么区别" |
| 怎么写 CLAUDE.md | `references/claude-md.md` | "CLAUDE.md 要包含什么"、"什么不该写进去"、"什么时候更新" |
| 怎么写 Meta.md | `references/meta-md.md` | "Meta.md 格式是什么"、"CIG 怎么写"、"常见错误" |
| 三条规则 + 拆分 | `references/rules-and-splitting.md` | "什么时候该拆文件"、"按什么维度拆"、"150 行是硬限制吗" |
| spec/ 结构 | `references/spec-and-mechanisms.md` | "spec/ 里应该有什么"、"Regulation 怎么写"、"ADR 格式" |
| 项目变体 | `references/variants.md` | "科研项目怎么用"、"个人项目需要这么复杂吗"、"团队协作要加什么" |
| 日常维护 | `references/maintenance.md` | "怎么维护文档不退化"、"过时内容怎么处理"、"什么时候重组" |
| AI 行为 | `references/ai-behavior.md` | "AI 启动该读什么"、"改了代码要更新什么"、"不确定时怎么办" |

## 回答策略

### 精确匹配
用户问的是具体操作（"Meta.md 格式是什么"）→ 加载对应 reference → 给模板/规则。

### 概念解释
用户问的是理念（"为什么用纯文件系统"）→ 加载 concepts.md → 用类比和 why 解释。

### 判断题
用户给了具体情况问"该怎么做"（"这个 200 行文件要拆吗"）→ 加载 rules-and-splitting.md → 结合用户的具体情况给建议，不机械套规则。

### 对比题
用户问区别（"CLAUDE.md 跟 Meta.md 什么关系"）→ 可能需要加载多个 references → 给清晰的对比。

## 与 context-os-builder 的关系

| 维度 | context-os-knowledge | context-os-builder |
|------|---------------------|-------------------|
| 角色 | 百科 + 顾问 | 施工队 |
| 触发 | 问概念、问规范、查操作 | 要搭建/接管一个项目 |
| 输出 | 解释和建议 | 文件和目录结构 |
| references | 8 个知识文件 | 7 个操作指南 |

如果用户先问"Context OS 是什么"（触发 knowledge），然后说"帮我建一个"
（触发 builder），这是正常的 skill 切换。

## References

以下 reference 文件按需加载——根据用户问题匹配知识地图表格中的问题域。

| 文件 | 行数 | 覆盖 |
|------|------|------|
| `concepts.md` | ~80 | 定义、MMU+ABI、设计哲学、边界 |
| `claude-md.md` | ~70 | 模板、必须/不该包含、更新时机 |
| `meta-md.md` | ~65 | 固定格式、CIG 写法、常见错误 |
| `rules-and-splitting.md` | ~60 | 三条规则、拆分维度、判断标准 |
| `spec-and-mechanisms.md` | ~110 | spec/ 骨架、Regulation/Progress/ADR/Todo/Milestone |
| `variants.md` | ~70 | 五种变体、变体关系 |
| `maintenance.md` | ~50 | 日常/周/Milestone 维护、过时内容、重组 |
| `ai-behavior.md` | ~70 | 启动流程、导航/写入规则、行为边界、错误恢复 |
