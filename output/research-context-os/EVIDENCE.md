# Evidence: Research Context OS

> 每个设计决策的来源证据

---

## E1. 三层配置模型

**MiroFlow 实现**：
- Layer 1: `.env.template` 存 API key（`OPENROUTER_API_KEY`）
- Layer 2: Hydra YAML 组合（53 个配置文件），`${oc.env:VAR,default}` 语法引用环境变量
- Layer 3: CLI 覆盖 `benchmark.execution.max_concurrent=15`

**open_deep_research 实现**：
- Layer 1: `.env.example` 存 API key
- Layer 2: Pydantic Configuration 类，带 `x_oap_ui_config` metadata 驱动 UI
- Layer 3: `RunnableConfig` 运行时注入

两个项目独立采用相同的三层模型，说明这是该场景的自然解法。

## E2. 服务可插拔（MCP 模式）

**MiroFlow**：Tool 配置分两级——
1. `config/tool/*.yaml` 定义 MCP server 参数（command、args、env）
2. `agent config` 的 `tool_config` 列表选择使用哪些 tool

搜索服务切换示例：`tool-searching.yaml`（自建）vs `tool-searching-serper.yaml`（Serper），agent config 只需改一行。

**open_deep_research**：通过 `SearchAPI` 枚举选择搜索提供商（Tavily / OpenAI native / Anthropic native / None），LLM 通过 LangChain 的 `init_chat_model()` 统一初始化。

## E3. Benchmark 配置组合

**MiroFlow** 的 Hydra defaults 组合模式：
- `config/benchmark/default.yaml` 定义基线参数
- `config/benchmark/gaia-validation.yaml` 用 `defaults: [default]` 继承并覆盖
- `agent_gaia-validation_claude37sonnet.yaml` 用 `defaults: [benchmark: gaia-validation]` 组合

命名约定：`agent_{benchmark}_{model}.yaml`。这使得"哪个模型在哪个 benchmark 上的配置"一目了然。

## E4. 实验结果追溯

**MiroFlow 日志结构**：
```
logs/{benchmark}/{agent_config}_{timestamp}/
  run_N/
    .hydra/           ← 完整配置快照（自动生成）
    task_logs/        ← 每个任务的完整对话历史
    results.json      ← 聚合结果
    accuracy.txt      ← 最终分数
```

关键：`.hydra/` 自动保存了运行时的完整合并配置，使得任何结果都可以追溯到精确的配置状态。

**open_deep_research**：`tests/expt_results/deep_research_bench_{model}.jsonl` 按模型存储评测结果，包含 RACE score、cost、token 使用量。

## E5. Multi-run 与 Pass@K

**MiroFlow scripts**：
```bash
for i in $(seq 1 $NUM_RUNS); do
    uv run main.py common-benchmark ... output_dir="$RESULTS_DIR/run_$i"
done
uv run main.py avg-score "$RESULTS_DIR"
```

`pass_at_k` 配置支持多次尝试，取最佳结果。这对不确定性高的 agent 任务尤为重要。

## E6. open_deep_research 的 CLAUDE.md 用法

项目根目录和 `src/legacy/` 各有一份 CLAUDE.md：
- 根 CLAUDE.md：项目整体入口、技术栈、测试方法
- legacy/CLAUDE.md：记录两种实现的对比、演进历史、为什么保留旧代码

这印证了"CLAUDE.md 在科研项目中需要记录演进路径"的设计。

## E7. 评测框架分离

**open_deep_research**：评测代码在 `tests/` 下独立于研究代码（`src/`）：
- `evaluators.py`：6 个维度的 LLM-as-judge 评分器
- `run_evaluate.py`：评测运行器
- `pairwise_evaluation.py`：A/B 对比评测

**MiroFlow**：评测逻辑在 `common_benchmark.py` + `src/utils/eval_answer_from_log.py`。

两者都将"运行实验"和"评测结果"作为独立步骤，支持重新评测已有结果。

## E8. 配置命名约定

**MiroFlow**：`agent_{benchmark}_{model}.yaml` 命名约定，使得：
- 按 benchmark 搜索：`ls config/agent_gaia-*` → 所有 GAIA 实验配置
- 按模型搜索：`ls config/agent_*mirothinker*` → 所有 MiroThinker 配置
- 组合唯一标识实验

这种命名约定可以直接映射到 Experiments/ 的 EXP-NNN 编号。

*证据来源：MiroFlow v0.3 源码、open_deep_research 主分支源码。2026-02 审阅。*
