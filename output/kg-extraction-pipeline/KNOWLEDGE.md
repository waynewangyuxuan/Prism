# Knowledge Graph Extraction Pipeline Patterns

> **来源**: GraphRAG (Microsoft), nano-graphrag
>
> **适用**: 从文档中提取结构化知识图谱的系统

---

## 1. 多阶段 Pipeline 架构

所有成熟的 KG 提取系统都采用 staged pipeline，而非单次 LLM 调用。

**标准阶段序列**:

```
文档加载 → 分块 → 实体/关系提取 → 实体合并去重 → 社区检测 → 摘要生成
```

关键设计决策：实体和关系在同一个 LLM 调用中提取（而非分两次）。原因是关系的识别依赖实体的上下文，分开会丢失这层信息。

## 2. Gleaning：迭代式提取提升召回率

单次 LLM 调用会遗漏实体。Gleaning 模式通过多轮追问提升召回：

```
Round 1: 正常提取 → 得到初始实体集
Round 2: "上次可能遗漏了一些实体，请继续提取" → 追加实体
Round N: 重复直到 LLM 回答"没有更多"或达到上限
```

**关键参数**: `max_gleanings`（通常 1-2 轮足够）。每多一轮，token 消耗翻倍但召回率提升递减。

**与 Graphex 三阶段 Pipeline 的关系**: Gleaning 解决的是"同一 chunk 内的遗漏"，而 First-Pass → Guided Extraction 解决的是"不知道该找什么"。两者互补——可在 Phase 2 (Guided Extraction) 内部嵌入 Gleaning。

## 3. 实体合并与去重

### 3.1 两种策略对比

**策略 A — 词法匹配 (Lexical Groupby)**:
- 按 `(entity_name.upper(), entity_type)` 分组
- 同名同类型实体直接合并
- 优点：快速、确定性
- 缺点：无法处理同义词（"CV" vs "Condition Variable"）

**策略 B — 描述聚合 + LLM 摘要**:
- 收集同一实体在不同 chunk 中的所有描述
- 当描述数量超过 token 阈值时，用 LLM 生成统一摘要
- 实体类型冲突时，取出现频率最高的类型
- 优点：信息保留更完整
- 缺点：需要额外 LLM 调用（可用 cheap model）

**推荐**: Graphex 应采用策略 B 的变体。因为已有 typed schema（6 种节点类型），可在合并时用类型一致性作为额外校验信号。

### 3.2 边的合并

同一对实体之间可能在不同 chunk 中被提取出多条边：
- 权重累加：`merged_weight = sum(edge.weight for edge in same_pair_edges)`
- 描述合并：收集所有描述，去重或摘要
- 边的方向归一化：`key = tuple(sorted([src, tgt]))` 确保无向边不重复

## 4. 社区检测与层级结构

### 4.1 Leiden 算法

两个项目都使用 Leiden 社区检测（Louvain 的改进版），产生层级社区树：

```
Level 0: 整个图
Level 1: 3-8 个大社区
Level 2: 每个大社区内 2-5 个子社区
...
叶子: 单个实体
```

**关键参数**: `max_cluster_size`（超过此大小的社区递归细分）。

**对 Graphex 的价值**: 直接支撑 progressive disclosure（渐进展示）。用户先看 Level 1 的社区概览，点击展开看子社区，再点击看具体实体。

### 4.2 社区报告

每个社区自动生成自然语言摘要：
- 输入：社区内所有实体和关系
- 输出：一段解释这个社区"讲了什么"的文字
- 用途：作为该社区的"标题 + 简介"，帮助用户快速定位

## 5. 多文档综合

### 5.1 Corpus-Level 实体合并

当多个文档提到同一概念时：
1. 每个文档独立提取实体
2. 跨文档按名称/别名匹配
3. 合并描述，保留来源追溯
4. 权重反映"被多少文档提及"

### 5.2 Cross-Document 关系发现

文档 A 提到实体 X，文档 B 也提到实体 X 和 Y 的关系。合并后，X 成为连接两个文档知识的桥梁。这种 implicit cross-reference 是多文档 KG 的核心价值。

**对 Graphex 的价值**: Feature 6（多文档综合）的直接实现路径。用户上传一门课的多个章节，系统自动发现跨章节的概念联系。

## 6. 存储抽象

成熟系统都会抽象存储层：

```
interface GraphStorage:
  upsert_node(node_id, properties) → void
  upsert_edge(src, tgt, properties) → void
  get_node(node_id) → Node | null
  get_neighbors(node_id, edge_type?) → Node[]
  community_schema() → CommunityTree
```

默认用内存图（NetworkX），可替换为持久化图数据库（Neo4j）。关键是 `upsert` 语义——同一 node_id 调用两次应合并而非覆盖。

## 7. 异步与并发控制

chunk 级别的提取天然可并行：

```
chunks = split(document)
results = parallel_map(extract, chunks, max_concurrency=N)
merged_graph = reduce(merge, results)
```

**关键**: 用 semaphore 限制并发 LLM 调用数量（通常 4-16），避免 rate limiting。

## 8. Prompt 工程模式

### 8.1 分隔符协议

用固定分隔符（如 `<|>` 或 `##`）而非 JSON 输出实体/关系。原因：
- JSON 在长输出中容易格式错误
- 分隔符格式更容易流式解析
- token 效率更高

### 8.2 可配置实体类型

Prompt 中的实体类型列表应为参数而非硬编码：

```
entity_types = ["Concept", "Method", "Event", ...]
prompt = template.format(entity_types=", ".join(entity_types))
```

这使得同一 pipeline 可服务不同 schema（Graphex 的 6 种类型 vs 通用场景）。

*本模块从 GraphRAG 和 nano-graphrag 中提炼，已去除项目特定实现细节。*
