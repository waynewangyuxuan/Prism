# Research Context OS：扩展细节

> KNOWLEDGE.md 的补充——模板示例和配置细节

---

## A. config/ 与 spec/Infra/ 的映射关系

```
config/                          spec/Infra/
├── agent_llm_*.yaml       →    Models.md (可选项汇总)
├── tool/*.yaml            →    Tools.md (可选项汇总)
├── benchmark/*.yaml       →    Benchmarks.md (数据集汇总)
└── agent_{bench}_{model}  →    Experiments/EXP-NNN/Config.md
```

MiroFlow 的命名约定 `agent_{benchmark}_{model}.yaml` 使得"哪个模型×哪个 benchmark"一目了然。可直接映射为实验编号。

## B. 配置组合模式（Hydra Defaults）

```yaml
# agent_gaia-validation_custom.yaml
defaults:
  - benchmark: gaia-validation    # 从 benchmark/*.yaml 继承
  - _self_

main_agent:
  llm:
    provider_class: "CustomAPIClient"
  tool_config:
    - tool-searching-custom       # 从 tool/*.yaml 选择
    - tool-reading
```

结果：单个 resolved config = benchmark 参数 + agent 参数 + tool 参数。

## C. 自有 Infra 接入配置模板

### C.1 新增 LLM Provider

```yaml
# config/agent_llm_custom.yaml
main_agent:
  llm:
    provider_class: "CustomAPIClient"
    model_name: "your-model-name"
    api_key: "${oc.env:CUSTOM_API_KEY}"
    base_url: "${oc.env:CUSTOM_API_BASE_URL}"
```

需实现 `LLMProviderClientBase` 协议。

### C.2 新增 Search Tool

```yaml
# config/tool/tool-searching-custom.yaml
name: "tool-searching-custom"
tool_command: "python"
args: ["-m", "src.tool.mcp_servers.custom_search_mcp_server"]
env:
  CUSTOM_SEARCH_API_KEY: "${oc.env:CUSTOM_SEARCH_API_KEY}"
  CUSTOM_SEARCH_API_URL: "${oc.env:CUSTOM_SEARCH_API_URL}"
```

## D. Benchmark 结果存储约定

```
logs/{benchmark}/{config}_{timestamp}/
  run_N/
    .hydra/           ← 完整配置快照（自动）
    task_logs/        ← 每任务对话历史
    results.json      ← 聚合结果
    accuracy.txt      ← 分数
```

`.hydra/` 自动保存合并后的完整配置，确保任何结果可追溯到精确配置。

## E. Multi-run 脚本模式

```bash
for i in $(seq 1 $NUM_RUNS); do
    uv run main.py common-benchmark \
        --config_file_name=$CONFIG \
        output_dir="$DIR/run_$i"
done
uv run main.py avg-score "$DIR"
```

## F. Progress 科研模板

```markdown
# 2026-02-25 Session

## 实验进展
- EXP-003: 自建 search 替换，GAIA 72.4% → 69.1%（-3.3%）
- 原因：返回结果数限制（10 vs Serper 的 20）

## 配置变更
- 新增 config/tool/tool-searching-custom.yaml
- 更新 config/agent_gaia-validation_custom.yaml

## 下一步
- EXP-004: 调整返回数量到 20，重跑
```

## G. 评测框架分离

研究代码和评测代码应分离：
- `src/` — agent 核心逻辑
- `tests/` 或独立 `eval/` — 评测器（LLM-as-judge）、评分脚本

这样可以对已有结果重新评测，不需要重跑实验。

*本文件为 KNOWLEDGE.md 的补充细节，不独立使用。*
