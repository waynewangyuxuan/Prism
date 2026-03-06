# KG Extraction Pipeline Patterns

> 从 GraphRAG + nano-graphrag 提炼的知识图谱提取管线模式

## 内容

- **[KNOWLEDGE.md](KNOWLEDGE.md)** — 8 个核心 pattern（多阶段 Pipeline、Gleaning、实体合并、社区检测、多文档综合、存储抽象、异步并发、Prompt 工程）
- **[EVIDENCE.md](EVIDENCE.md)** — 每个 pattern 的源码级证据
- **[INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md)** — Graphex 集成方案（P0 优先级）
- **[INTEGRATION_GUIDE_P1_P2.md](INTEGRATION_GUIDE_P1_P2.md)** — P1/P2: 社区检测、存储抽象、并发

## 来源项目

| 项目 | 规模 | 特点 |
|------|------|------|
| GraphRAG (Microsoft) | ~20K LOC | 企业级、Parquet 持久化、社区报告 |
| nano-graphrag | ~1.1K LOC | 轻量、async、插件式存储 |

## 与 Graphex 先前研究的关系

- Node_Edge_Schema.md → 本模块的实体合并策略利用了 typed schema
- Prompt_Engineering_Log.md → Gleaning 与三阶段 Pipeline 互补
- Knowledge_Graph_Health_Metrics.md → 社区检测参数与认知指标对齐
