# 证据与来源

> 本知识模块中每个核心论断的具体来源。

---

## 来源项目

| 项目 | 版本/时间 | GitHub Stars | 语言 |
|------|-----------|-------------|------|
| SillyTavern | 2026-02 clone | 20k+ | JavaScript/Node.js |
| ComfyUI | 2026-02 clone | 60k+ | Python |

---

## § 1 对话型编排证据

### 多层装配管线
- **来源**: SillyTavern `/src/prompt-converters.js`（1,422 行）
- **具体**: `PROMPT_PROCESSING_TYPE` 枚举定义了 MERGE/SEMI/STRICT/SINGLE 四种处理模式
- **代码位置**: lines 37-41, 函数 `mergeMessages()` lines 824-952

### 优先级驱动的滑动窗口
- **来源**: SillyTavern `/public/scripts/PromptManager.js`（2,000+ 行）
- **具体**: `Prompt` 类定义了 `injection_position`（RELATIVE=0/ABSOLUTE=1）、`injection_depth`、`injection_order` 三维定位
- **代码位置**: Prompt class lines 80-196, PromptCollection lines 201-298

### 世界信息激活
- **来源**: SillyTavern `/src/endpoints/worldinfo.js`（158 行）
- **具体**: 条目结构包含 `key`（主关键词数组）、`secondkey`（次关键词）、`selective`（是否需要同时匹配）、`use_regex`（正则支持）、`insertion_order`（优先级）
- **代码位置**: readWorldInfoFile() lines 17-35

### 多后端抽象
- **来源**: SillyTavern `/src/endpoints/backends/chat-completions.js`（109KB）
- **具体**: 每个 provider 独立的发送函数：`sendClaudeRequest()`（lines 205-385）、`sendMakerSuiteRequest()`（lines 392-721）、`sendMistralRequest()` 等
- **代码位置**: Provider routing 在文件中部 switch/case 结构

### Token 计数系统
- **来源**: SillyTavern `/src/endpoints/tokenizers.js`（600+ 行）
- **具体**: SentencePieceTokenizer（llama/mistral/yi）、WebTokenizer（claude/llama3）、fallback 3.35 chars/token
- **代码位置**: tokenizer classes lines 147-240, CHARS_PER_TOKEN line 60

### Claude 推理预算计算
- **来源**: SillyTavern `/src/prompt-converters.js` lines 1117-1147
- **具体**: `calculateClaudeBudgetTokens()` — min=10%, low=10%, medium=25%, high=50%, max=95%，最低 1024 token，非流式上限 21333

### Prompt 缓存机制
- **来源**: SillyTavern `/src/prompt-converters.js` lines 985-1011
- **具体**: `cachingAtDepthForClaude()` — 从最近消息向前遍历，在指定深度和 depth+2 处注入 `cache_control: {type: 'ephemeral', ttl: '5m'|'1h'}`

---

## § 2 管线型编排证据

### 声明式节点定义
- **来源**: ComfyUI `/nodes.py` lines 58-79
- **具体**: `CLIPTextEncode` 类展示完整模式——INPUT_TYPES classmethod、RETURN_TYPES tuple、FUNCTION string、CATEGORY string
- **代码位置**: NODE_CLASS_MAPPINGS 全局字典 lines 2030-2098

### 自定义节点加载
- **来源**: ComfyUI `/nodes.py` lines 2245-2251
- **具体**: 检查 module 是否有 `NODE_CLASS_MAPPINGS` 属性，有则合并到全局字典。零基类要求。

### 动态拓扑排序
- **来源**: ComfyUI `/comfy_execution/graph.py` lines 107-193
- **具体**: `TopologicalSort` 类使用 `blockCount` 字典 + `blocking` 邻接表。`get_ready_nodes()` 返回 blockCount==0 的节点，`pop_node()` 递减依赖节点的 blockCount。

### ExecutionList 增量执行
- **来源**: ComfyUI `/comfy_execution/graph.py` lines 194-319
- **具体**: 继承 TopologicalSort，增加 `staged_node_id`（当前执行节点）、`execution_cache`（节点间输出传递）、`externalBlocks`（异步阻塞计数）+ asyncio.Event

### UX 友好调度
- **来源**: ComfyUI `/comfy_execution/graph.py`
- **具体**: `ux_friendly_pick_node()` 优先选 OUTPUT_NODE=True 的节点和 async 协程函数的节点

### 类型系统
- **来源**: ComfyUI `/comfy_execution/validation.py`
- **具体**: `validate_node_input()` — 字符串类型用逗号分隔表示联合类型，"*" 是 Any，strict 模式要求子集关系，非 strict 只要交集非空

### 自定义类型声明
- **来源**: ComfyUI `/comfy_api/latest/_io.py` lines 84-128
- **具体**: `@comfytype(io_type="MY_TYPE")` 装饰器 + `Custom("MY_TYPE")` 动态创建

### 队列系统
- **来源**: ComfyUI `/execution.py` lines 1143-1285
- **具体**: `PromptQueue` — 线程安全 min-heap，`put()` 入队 + `get()` 阻塞出队 + `task_done()` 移入 history。FIFO 淘汰超限 history。

### 输入签名缓存
- **来源**: ComfyUI `/comfy_execution/caching.py`
- **具体**: 缓存键 = hash(class_type + IS_CHANGED 返回值 + 输入值 + 祖先签名)。层级缓存通过 parent_id 追踪子图。

### Workflow JSON 格式
- **来源**: ComfyUI `/comfy_execution/graph.py` lines 22-63
- **具体**: `DynamicPrompt` 类 — original_prompt（用户静态图）+ ephemeral_prompt（执行时动态创建的节点）+ ephemeral_parents（父子关系追踪）
