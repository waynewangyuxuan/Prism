# Evidence: KG Extraction Pipeline Patterns

> 每个 pattern 的来源证据与具体实现参照

---

## E1. 多阶段 Pipeline

**GraphRAG 实际阶段序列** (`graphrag/index/workflows/`):
`create_base_text_units → extract_graph → finalize_graph → create_communities → create_community_reports`

**nano-graphrag 阶段** (`_op.py`):
`chunking_by_token_size() → extract_entities() → _merge_nodes_then_upsert() → generate_community_report()`

两个项目独立演化出几乎相同的阶段序列，说明这是该问题域的 natural decomposition。

## E2. 实体+关系同步提取

**GraphRAG prompt** (`prompts/index/extract_graph.py`):
单个 prompt 同时要求输出 entities 和 relationships。输出格式 `("entity", name, type, description)` 和 `("relationship", src, tgt, description, weight)`，用 `<|>` 分隔字段。

**nano-graphrag**: 复用相同 prompt 模式，`_op.py` 中 `extract_entities()` 函数同时解析实体和关系。

## E3. Gleaning

**GraphRAG** (`graph_extractor.py` L60-90):
循环 `max_gleanings` 次，每次发送 `CONTINUE_PROMPT`（"上面可能遗漏了实体"），再用 `LOOP_PROMPT` 问"是否还需要继续"。如果 LLM 回答 "YES" 则继续，否则停止。

**nano-graphrag**: 相同逻辑，`_op.py` 中通过 `use_llm_func` + continuation prompt 实现。

## E4. 实体合并

**GraphRAG 词法合并** (`summarize_descriptions.py`):
`df.groupby(["title", "type"])` 将同名同类型实体分组。描述拼接后若超过 `max_input_tokens`，调用 LLM 摘要。

**nano-graphrag 描述聚合** (`_op.py` `_merge_nodes_then_upsert()`):
查询已有节点 → 合并描述列表 → 类型取众数 → 描述过长时用 `cheap_model_func` 摘要。关键代码模式：先 `get_node()`，存在则 append 描述，不存在则创建。

## E5. 边归一化

**nano-graphrag** (`_op.py`):
`src_id, tgt_id = tuple(sorted([src, tgt]))` — 对无向图，确保 (A,B) 和 (B,A) 归为同一条边。权重累加，描述合并。

**GraphRAG**: `df.groupby(["source", "target"])` 然后 `sum(weight)`。

## E6. Leiden 社区检测

**GraphRAG** (`graphs/hierarchical_leiden.py`):
调用 `graspologic_native.partition.hierarchical_leiden()`，参数 `max_cluster_size` 控制递归细分。返回 `(node, community_id, level)` 三元组列表。

**nano-graphrag**: 同样使用 graspologic 的 Leiden 实现，生成多层级社区。

两个项目都选择 Leiden 而非原始 Louvain，因为 Leiden 保证社区内连通性。

## E7. 社区报告

**GraphRAG** (`operations/summarize_communities/`):
输入社区内全部实体和边的描述，用 LLM 生成自然语言报告。报告包含：社区标题、摘要、关键发现、重要性排名。

## E8. 存储抽象

**nano-graphrag** (`base.py` 186 行):
定义 `BaseGraphStorage` 抽象类，方法包括 `upsert_node()`, `upsert_edge()`, `get_node()`, `node_degree()`, `edge_degree()` 等。默认实现 `NetworkXStorage`，可选 `Neo4jStorage`。

**GraphRAG**: 使用 DataFrame 作为中间存储（Parquet 持久化），社区阶段才转为图结构。

## E9. 异步并发

**nano-graphrag** (`_op.py`):
`limit_async_func_call(max_concurrent)` 返回带 semaphore 的 async 包装器。chunk 提取通过 `asyncio.gather()` 并行。

**GraphRAG**: 使用 `asyncio.Semaphore` 在 `graph_extractor.py` 中控制并发 LLM 调用。

## E10. 分隔符 vs JSON

**GraphRAG**: 实体输出格式 `("entity"<|>ENTITY_NAME<|>ENTITY_TYPE<|>ENTITY_DESCRIPTION)`，用正则 `record_delimiter_key` 解析。解析失败时 log warning 但不中断。

**nano-graphrag**: 复用相同分隔符格式，共享解析逻辑。

---

*证据来源：GraphRAG v1.x 源码、nano-graphrag 主分支源码。2026-02 审阅。*
