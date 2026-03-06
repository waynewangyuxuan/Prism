# Research Context OS

> 科研项目的 Context OS 适配——从 fork 开源项目到跑 benchmark 的完整工程规范

## 内容

- **[KNOWLEDGE.md](KNOWLEDGE.md)** — 科研 Context OS 的 spec 结构、Experiments/、Infra/ 设计
- **[KNOWLEDGE_EXTENDED.md](KNOWLEDGE_EXTENDED.md)** — 配置模板、结果存储、Progress 模板
- **[EVIDENCE.md](EVIDENCE.md)** — MiroFlow + open_deep_research 的工程模式证据
- **[INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md)** — MiroFlow fork 的具体接入方案（4 轮执行）

## 来源项目

| 项目 | 关注点 |
|------|--------|
| MiroFlow (MiroMind) | Hydra 配置组合、MCP tool 可插拔、benchmark 编排 |
| open_deep_research (LangChain) | Pydantic 配置、LLM-as-judge 评测、CLAUDE.md 用法 |

## 与其他模块的关系

- 基于 [context-os-bootstrap](../context-os-bootstrap/) 的六阶段模型
- 科研版 Regulation 扩展自产品版的 [spec-driven-collaboration](../spec-driven-collaboration/)
- Experiments/ 结构参考了 Graphex 的 [Prompt_Engineering_Log 实践](上传文件)
