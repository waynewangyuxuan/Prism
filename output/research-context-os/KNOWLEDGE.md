# Research Context OS：科研项目的上下文操作系统

> 将 Context OS 适配到科研场景：fork 开源项目 → 替换 infra → 跑 benchmark → 迭代。
> 来源：MiroFlow + open_deep_research 的工程模式。

---

## 1. 科研 vs 产品：Context OS 的关键差异

| 维度 | 产品项目 | 科研项目 |
|------|---------|---------|
| 迭代单位 | Feature / Sprint | Experiment / Run |
| "完成"的定义 | 用户可用 | 结果可复现 |
| 核心产出 | 代码 + UI | 数据 + 论文 |
| 配置复杂度 | 低（一套环境） | 高（模型×工具×数据集组合） |
| 变更频率最高的 | 业务逻辑 | 配置 / Prompt / Pipeline 参数 |

科研 Context OS 额外需要：**实验配置管理**、**Benchmark 编排**、**结果追溯**。

## 2. Spec 结构：科研版

```
spec/
├── Meta.md
├── Core/
│   ├── Product.md          ← 研究目标（替代 PRD）
│   ├── Technical.md        ← 技术栈 + Infra 指针
│   └── Regulation.md       ← 代码规范 + 实验规范
├── Architecture/           ← Pipeline 设计、Agent 编排
├── Experiments/            ← 实验设计与结果（科研核心）
│   ├── Meta.md
│   ├── Baselines.md        ← 基线定义
│   └── {EXP-NNN}/         ← 每个实验一个 folder
├── Infra/                  ← 服务配置导航
│   ├── Meta.md
│   ├── Models.md           ← LLM 提供商
│   ├── Tools.md            ← 搜索/浏览/执行等
│   └── Benchmarks.md       ← 数据集定义
├── Decisions/
├── Progress/
└── Todo.md
```

区别：Product.md → 研究目标、新增 Experiments/ + Infra/、无 Frontend/Backend。

## 3. Experiments/：实验管理

每个实验一个 folder，包含设计、配置差异、结果：

```
EXP-NNN/
├── Design.md      ← 假设 + 自变量/控制变量/因变量 + 数据集 + 预期
├── Config.md      ← 与 Baselines.md 的 diff（不记录完整配置）
└── Results.md     ← 指标 + 分析 + 结论 + 下一步
```

**Design.md 模板**：
```
# EXP-NNN: {标题}
**假设**: {改变 X 会导致 Y}
**自变量**: {改了什么}  **控制变量**: {引用 Baselines.md}
**因变量**: {测什么}  **数据集**: {哪个 benchmark}
**预期**: {方向 + 量级}
```

**Config.md 只记 diff**：
| 配置项 | Baseline 值 | 本实验值 | 原因 |
|--------|------------|---------|------|

这样任何实验都可以从 Baselines.md + Config.md 精确复现。

## 4. Infra/：分层配置与可插拔服务

### 4.1 三层配置模型

```
Layer 1: 环境变量 (.env)        ← API Key、URL
Layer 2: 声明式配置 (YAML)      ← 模型选择、工具组合
Layer 3: 运行时覆盖 (CLI args)  ← 单次实验临时调整
```

### 4.2 Infra/ 文档的职责

Infra/ 不是代码文档，是**可选项导航**：

- **Models.md**：可用 LLM 提供商列表 + 切换方法
- **Tools.md**：可用服务列表 + MCP 配置方式
- **Benchmarks.md**：可用数据集 + 评测方式 + 添加方法

**config/ 是机器读的 YAML，Infra/ 是人/AI 读的导航**。

详见 → [KNOWLEDGE_EXTENDED.md](KNOWLEDGE_EXTENDED.md)

## 5. Regulation 的科研扩展

产品版管代码规范，科研版额外需要：

**实验规范**：先写 Design.md 再跑实验、Config 变更必须记录 diff、结果必须完整（不只报好看的数）、多次运行取平均（pass@k 策略）。

**可复现性规范**：配置文件入库、随机种子记录、依赖锁定（uv.lock）、保留原始 JSON 结果。

## 6. Progress / CLAUDE.md 的科研适配

**Progress 增加实验维度**：每条 session 日志标注相关 EXP 编号、配置变更、分数变化。

**CLAUDE.md Start Working 流程**：
1. 读 spec/Meta.md → 2. 读 Regulation.md → 3. 读 **Experiments/Meta.md**（当前焦点）→ 4. 读 LATEST.md

区别：Step 3 指向 Experiments/ 而非 Milestone/。

## 7. 与其他模块的关系

本模块是 context-os-bootstrap 的**科研特化版**：
1. 用 bootstrap 建基础 Context OS
2. Structure 阶段用本模块的 spec 结构
3. Experiments/ 和 Infra/ 从现有材料中 Triage

*核心理念：实验即文档，配置即规范，结果即进度。*
