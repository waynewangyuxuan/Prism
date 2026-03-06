# Integration Guide: KG Extraction Pipeline → Graphex

> 将提炼的 pipeline patterns 接入 Graphex 现有架构

---

## 1. 现状评估

### Graphex 已有

- 三阶段 Pipeline: First-Pass → Guided Extraction → Grounding Verification
- Typed Schema: 6 种节点类型 + 10 种边类型（MVP）
- 噪声过滤: 移除 RelatedTo，Grounding 验证
- 认知科学健康指标: Token-to-Node ratio, Edge-to-Node ratio 等

### Graphex 尚缺

- 实体去重/合并机制（EXP-001 发现重复实体问题）
- 多文档综合能力（Feature 6 需求）
- 社区检测/层级结构（Feature 1 progressive disclosure 需求）
- Gleaning（EXP-001 核心节点召回率仅 37.5%）
- 存储抽象层

## 2. 集成优先级

| 优先级 | Pattern | 解决的 Graphex 问题 | 复杂度 |
|--------|---------|-------------------|--------|
| P0 | 实体合并 (§3) | 重复实体 + 多文档基础 | 中 |
| P0 | Gleaning (§4) | 核心节点召回不足 | 低 |
| P1 | 社区检测 → [P1_P2.md §5](INTEGRATION_GUIDE_P1_P2.md#5-p1-社区检测) | Progressive disclosure | 中 |
| P1 | 存储抽象 → [P1_P2.md §6](INTEGRATION_GUIDE_P1_P2.md#6-p1-存储抽象) | 技术债 + 扩展性 | 中 |
| P2 | 社区报告 / 异步并发 → [P1_P2.md §7-8](INTEGRATION_GUIDE_P1_P2.md#7-p2-社区报告) | 体验 + 性能 | 低 |

## 3. P0: 实体合并机制

### 3.1 策略选择

Graphex 有 typed schema，应采用**类型感知的描述聚合**策略：

```
function merge_entity(existing, new):
  if existing.type != new.type:
    log_warning("type conflict", existing, new)
    existing.type = most_frequent([existing.type, new.type])
  existing.descriptions.append(new.description)
  if token_count(existing.descriptions) > THRESHOLD:
    existing.definition = llm_summarize(existing.descriptions)
  existing.sources.append(new.source)
  existing.aliases = union(existing.aliases, new.aliases)
```

### 3.2 匹配键设计

考虑 Graphex schema 中已有 `aliases` 字段：

```
match_keys(entity) = [entity.label.lower()] + [a.lower() for a in entity.aliases]
```

两个实体如果 `match_keys` 有交集且类型兼容，则视为同一实体。

### 3.3 与现有 Pipeline 的接入点

在 Grounding Verification (Phase 3) **之后**增加 Phase 4: Entity Resolution。

```
Phase 1: First-Pass → concept_candidates
Phase 2: Guided Extraction → raw entities per chunk
Phase 3: Grounding Verification → verified entities
Phase 4: Entity Resolution → deduplicated, merged entities   ← 新增
```

## 4. P0: Gleaning 嵌入

### 4.1 接入方式

在 Phase 2 (Guided Extraction) 内部嵌入：

```
function guided_extract(chunk, context):
  entities = llm_extract(chunk, context)          # Round 1
  for i in range(MAX_GLEANINGS):                  # Gleaning
    more = llm_continue("还有遗漏的实体吗？", chunk, entities)
    if more.is_empty or more.answer == "NO":
      break
    entities.extend(more.entities)
  return entities
```

### 4.2 参数建议

- `MAX_GLEANINGS = 1`（单轮追问，投入产出比最高）
- 仅对长 chunk (>500 tokens) 启用 gleaning
- 短 chunk 信息密度低，gleaning 价值不大

### 4.3 预期效果

基于 GraphRAG 实践，1 轮 gleaning 可提升约 10-20% 召回率。结合 Graphex 已有的 First-Pass 引导，预期核心节点召回率从 ~37% 提升至 55-65%。

---

*P1/P2 详见 → [INTEGRATION_GUIDE_P1_P2.md](INTEGRATION_GUIDE_P1_P2.md)*
