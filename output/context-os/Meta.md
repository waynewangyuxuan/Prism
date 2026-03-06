# Context OS — 知识文件夹

> AI 辅助开发的上下文操作系统。完整的设计、搭建、使用、维护知识。

## 文件清单

| 文件 | 内容 | 什么时候读 |
|------|------|----------|
| [01-what-is-it.md](01-what-is-it.md) | 定义、MMU+ABI 隐喻、五个设计目的、哲学 | 想理解 Context OS 是什么 |
| [02-three-rules.md](02-three-rules.md) | 三条递归规则、150 行、拆分决策、八项原则 | 想理解核心生成规则 |
| [03-claude-md.md](03-claude-md.md) | CLAUDE.md 的完整写法和模板 | 要写或更新 CLAUDE.md |
| [04-meta-md.md](04-meta-md.md) | Meta.md 的格式、CIG 写法、层级导航 | 要写或更新 Meta.md |
| [05-spec-structure.md](05-spec-structure.md) | spec/ 标准结构、各组件职责、演化时间线 | 想理解 spec/ 应该长什么样 |
| [06-mechanisms.md](06-mechanisms.md) | Regulation/Progress/ADR/Todo/Milestone 详解 | 想理解各组件怎么用 |
| [07-bootstrap.md](07-bootstrap.md) | 六阶段接管流程、Triage 四分法、Surface 机制 | 要搭建或接管一个项目 |
| [08-knowledge-loading.md](08-knowledge-loading.md) | 知识模块集成流程、冲突处理 | 要向项目注入新知识 |
| [09-variants.md](09-variants.md) | 产品/团队/工程科研/探索科研/个人项目变体 | 不同场景怎么调整 |
| [10-maintenance.md](10-maintenance.md) | 日常维护、拆分决策、过时处理、重组 | 项目在长大，怎么维护 |
| [11-ai-behavior.md](11-ai-behavior.md) | AI 的启动流程、导航规则、写入规则、行为边界 | AI 应该怎么在 Context OS 中工作 |

## 阅读路径

**快速理解**：01 → 02 → 03 + 04

**完整学习**：01 → 02 → 03 → 04 → 05 → 06 → 07

**要搭建项目**：07 → 05 → 03 + 04

**要给 Skill 用**：全读

## 与其他模块的关系

本文件夹是**方法论本体**。Prism output/ 中的其他模块是具体场景的落地：

- [context-os-bootstrap](../context-os-bootstrap/) — 接管流程的精简版（≤150 行）
- [spec-driven-collaboration](../spec-driven-collaboration/) — 团队协作叠加层
- [research-context-os](../research-context-os/) — 工程化科研变体
- [exploratory-research-os](../exploratory-research-os/) — 探索性科研变体
- [research-dashboard](../research-dashboard/) — 科研的可视化层
