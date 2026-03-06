# Integration Guide (续): P1 & P2 Patterns

> 承接 [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) 的 P1/P2 优先级 patterns

---

## 5. P1: 社区检测

### 5.1 依赖

Python `graspologic` 包含 Leiden 实现。

### 5.2 接入方式

在 Entity Resolution 之后、输出前执行：

```
Phase 5: Community Detection
  input: merged graph (nodes + edges)
  algorithm: hierarchical_leiden(max_cluster_size=10)
  output: community assignments per node, multi-level
```

### 5.3 与 Graphex UI 的映射

```
Community Level 0 (全图) → 课程/文集视图
Community Level 1 (大社区) → 主题区域
Community Level 2 (子社区) → 概念群
叶节点 → 单个概念
```

### 5.4 参数调优

`max_cluster_size` 应与认知健康指标对齐：Miller's Law 建议单视图核心节点 5-7 个，推荐 `max_cluster_size = 10`（社区内 ≤10 个实体，单屏可展示）。

## 6. P1: 存储抽象

### 6.1 接口定义

```typescript
interface GraphStorage {
  upsertNode(id: string, props: NodeProps): Promise<void>
  upsertEdge(src: string, tgt: string, props: EdgeProps): Promise<void>
  getNode(id: string): Promise<Node | null>
  getNeighbors(id: string, edgeType?: string): Promise<Node[]>
  hasNode(id: string): Promise<boolean>
  nodeDegree(id: string): Promise<number>
}
```

### 6.2 upsert 语义

关键是 `upsert` 而非 `insert`——同一 ID 第二次调用时**合并**而非覆盖。这使得多 chunk 和多文档的实体合并变成存储层的天然行为。

### 6.3 默认实现

MVP 阶段用内存图即可（Map + adjacency list）。当需要持久化时，接口不变，只需替换实现。

## 7. P2: 社区报告

每个社区生成一段自然语言描述：

```
input: community 内所有 nodes 和 edges 的 label + definition
prompt: "概括这组概念的核心主题和它们之间的关系"
output: 2-4 句话的社区摘要
```

可用 cheap model 生成，对 Graphex 来说这就是每个"主题区域"的标题和简介。

## 8. P2: 异步并发

当处理长文档或多文档时：

```
const semaphore = new Semaphore(MAX_CONCURRENT_LLM_CALLS)  // 建议 4-8
const results = await Promise.all(
  chunks.map(chunk => semaphore.run(() => extract(chunk)))
)
```

关键是 semaphore 控制，避免 LLM API rate limiting。

## 9. 不采纳的 Pattern

| Pattern | 原因 |
|---------|------|
| 分隔符输出格式 | Graphex 已有 typed schema + JSON 输出，分隔符更适合无 schema 场景 |
| 词法去重 | 太粗糙，Graphex 需要别名感知的合并 |
| 无类型关系 (free-form) | Graphex 已有 10 种边类型，不需要退化为自由描述 |

## 10. 验证清单

- [ ] Entity Resolution 后重复实体数降至 0
- [ ] Gleaning 后核心节点召回率 >60%
- [ ] 社区数量 3-8 个（单文档场景）
- [ ] 每个社区大小 ≤ max_cluster_size
- [ ] 健康指标仍在推荐范围内（压缩率 200-350, 密度 1.2-1.8）
- [ ] 多文档场景: 跨文档实体被正确合并

*集成顺序: P0 (实体合并 + Gleaning) → P1 (社区检测 + 存储抽象) → P2 (社区报告 + 并发)*
