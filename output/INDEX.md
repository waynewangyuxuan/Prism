# Knowledge Module Catalog

> 已产出的知识模块索引。每个模块是一个文件夹，包含 KNOWLEDGE + EVIDENCE + INTEGRATION_GUIDE 三件套。

## Modules

| Module | Domain | Source Projects | Commit | Date | Status |
|--------|--------|----------------|--------|------|--------|
| [ai-context-orchestration](ai-context-orchestration/) | AI 编排（上下文调度 + 管线组合） | SillyTavern, ComfyUI | HEAD@2026-02-17 | 2026-02-17 | ✅ Complete |
| [spec-driven-collaboration](spec-driven-collaboration/) | 团队协作（双仓架构 + session 协议） | Context OS 实践 | HEAD@2026-02-17 | 2026-02-17 | ✅ Complete |
| [kg-extraction-pipeline](kg-extraction-pipeline/) | KG 提取管线（实体合并、Gleaning、社区检测） | GraphRAG, nano-graphrag | HEAD@2026-02-18 | 2026-02-18 | ✅ Complete |
| [context-os-bootstrap](context-os-bootstrap/) | Context OS 搭建（混乱→结构的渐进式迁移） | Context OS 实践 + Inxtone | HEAD@2026-02-19 | 2026-02-19 | ✅ Complete |
| [research-context-os](research-context-os/) | 科研 Context OS（实验管理 + Infra 可插拔 + Benchmark） | MiroFlow, open_deep_research | HEAD@2026-02-25 | 2026-02-25 | ✅ Complete |
| [exploratory-research-os](exploratory-research-os/) | 探索性科研 Context OS（文献→概念→原型） | eLabFTW, Zotero, Sacred | HEAD@2026-02-25 | 2026-02-25 | ✅ Complete |
| [research-dashboard](research-dashboard/) | Markdown-driven 极简研究仪表盘 | Evidence.dev, MDX, Tufte | HEAD@2026-02-25 | 2026-02-25 | ✅ Complete |
| [context-os](context-os/) | Context OS 完整知识体系（11 篇，非标准三件套） | Context OS 实践 | HEAD@2026-03-06 | 2026-03-06 | ✅ Complete |

## Skills

| Skill | Location | Description |
|-------|----------|-------------|
| [context-os-builder](../skills/context-os-builder/) | skills/context-os-builder/ | 交互式项目接管：把乱的文档变成 Context OS（SKILL.md + 7 references） |
| [context-os-knowledge](../skills/context-os-knowledge/) | skills/context-os-knowledge/ | Context OS 概念百科 + 操作指南：回答设计理念、文件格式、维护规范（SKILL.md + 8 references） |

## Planned

| Topic | Candidate Sources | Priority |
|-------|------------------|----------|
| 支付幂等性设计 | Stripe Ruby, Shopify | — |
| 状态管理边界 | React, Zustand, Jotai | — |
| 插件系统设计 | VS Code Extensions, Obsidian | — |
| 测试策略 | Playwright, Vitest | — |

## How to Use

1. 浏览上表找到需要的知识模块
2. 读 KNOWLEDGE.md 了解核心内容
3. 在目标项目中用 `/apply` 集成到目标项目
