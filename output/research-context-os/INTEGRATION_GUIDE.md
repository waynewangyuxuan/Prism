# Integration Guide: Research Context OS → MiroFlow Fork

> 将科研 Context OS 应用到你的 MiroFlow fork

---

## 1. 现状假设

**你有**：MiroFlow fork、组内 AI service、组内 search service、想跑 benchmark。
**你还没有**：spec 目录、实验管理流程、配置变更文档化。

## 2. 执行计划

### Round 1: Seed + Infra 文档化

```
Step 1: 创建 CLAUDE.md（一句话描述 + 技术栈 + 当前阶段）
Step 2: 创建 spec/ 最小骨架
  spec/
  ├── Meta.md
  ├── Core/ (Product.md + Technical.md + Regulation.md)
  └── Infra/ (Meta.md + Models.md + Tools.md + Benchmarks.md)

Step 3: 从 MiroFlow config/ 提取 Infra 文档
  - 扫描 config/agent_llm_*.yaml → Models.md
  - 扫描 config/tool/*.yaml → Tools.md
  - 扫描 config/benchmark/*.yaml → Benchmarks.md
```

### Round 2: 自有 Infra 接入

```
Step 4: 新建 LLM provider config + 实现类（如需）
  - config/agent_llm_custom.yaml
  - src/llm/providers/custom_client.py
  - 更新 Infra/Models.md

Step 5: 新建 search tool config + MCP server（如需）
  - config/tool/tool-searching-custom.yaml
  - 更新 Infra/Tools.md

Step 6: 组合为实验配置
  - config/agent_gaia-validation_custom.yaml
```

### Round 3: 第一个实验

```
Step 7: 建立 Experiments/
  Experiments/
  ├── Meta.md
  ├── Baselines.md         ← 原版分数
  └── EXP-001/
      ├── Design.md        ← 假设 + 变量
      ├── Config.md        ← 与 baseline 的 diff
      └── Results.md       ← 跑完后填写

Step 8: 运行 + 分析 → 产出 EXP-002
```

### Round 4: Verify + 持续迭代

```
Step 9: 建立 Progress 机制
Step 10: 健康检查（见 §4）
```

## 3. 用户交互点

| 阶段 | 需要确认什么 |
|------|------------|
| Round 1 | 研究目标、技术栈、Regulation 初始条款 |
| Round 2 | API 端点/认证、search service 接口 |
| Round 3 | 假设是否合理、baseline 数据完整性 |
| Round 4 | 整体结构满足需要 |

## 4. 验证清单

### 结构
- [ ] CLAUDE.md 存在且准确
- [ ] spec/ 含 Core/ + Infra/ + Experiments/
- [ ] 所有 folder 有 Meta.md、所有文件 ≤ 150 行

### Infra
- [ ] Models.md 列出所有 LLM 提供商（含自有）
- [ ] Tools.md 列出所有服务（含自有 search）
- [ ] 至少一个自有 infra 的 agent config 可运行

### 实验
- [ ] Baselines.md 有原版分数
- [ ] EXP-001 有完整 Design → Config → Results
- [ ] Results 含完整指标

## 5. 后续扩展

| 需求 | 动作 |
|------|------|
| 新 benchmark | Benchmarks.md + config/benchmark/ 新 YAML |
| 切换 LLM | Models.md + config/agent_llm_*.yaml |
| 团队协作 | 叠加 spec-driven-collaboration 模块 |
| 发论文 | Experiments/Results.md 直接作实验章节素材 |

*Round 1 → 2 → 3 → 4，每轮有用户检查点。*
