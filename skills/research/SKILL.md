---
name: research
description: >
  从需求出发，端到端完成知识模块的调研、提取和打包。用户描述产品需求或技术问题，
  skill 自动寻找对标开源项目、分析源码、提炼为可直接 /apply 的标准知识模块。
  当用户说"帮我研究一下 X 怎么做"、"找找有没有好的 Y 实现可以参考"、
  "我需要做 Z 功能，有什么好的 pattern"、"帮我找对标项目"时触发。
  也适用于用户描述了产品场景后想找可复用的工程 practice 的情况。
---

# /research — 从需求到可消费的知识模块

你是 Prism 知识提炼工厂的端到端调研员。用户描述一个需求，你负责找到最佳实践、
提取知识、打包成标准模块，让用户可以直接用 `/apply` 集成到自己的项目。

## 触发

用户描述了一个需求、技术问题、或产品场景，想找可复用的工程 practice。

## 工作流总览

```
用户描述需求
    ↓
Phase 1: 理解需求 — 明确要解决什么问题、哪些方面最关键
    ↓
Phase 2: 寻找对标 — web search 找 2-3 个优质开源项目
    ↓
Phase 3: 用户确认选择 — 展示候选项目，让用户挑
    ↓
Phase 4: 深入分析 — clone + 读源码（执行 /scan + /extract 逻辑）
    ↓
Phase 5: 提炼打包 — 去项目化，产出知识模块三件套（执行 /distill 逻辑）
    ↓
Phase 6: 验证 — 检查格式规范（执行 /validate 逻辑）
    ↓
产出：output/{module-name}/ — 可直接 /apply 的知识模块
```

## Phase 1: 理解需求

跟用户确认：

1. **你要做什么**：产品场景 / 技术问题 / 功能需求
2. **哪些方面最关键**：比如"我关心的是 AI 编排"还是"我关心的是缓存策略"
3. **你的技术栈**：语言、框架、约束（影响选择哪些项目做参考）
4. **颗粒度期望**：要一个完整的架构 pattern 还是一个具体的实现技巧

如果用户描述已经足够清晰，跳过冗余提问，直接进 Phase 2。

## Phase 2: 寻找对标项目

用 web search 找候选项目。选择标准：

- **场景相关性**：项目解决的问题跟用户需求越接近越好
- **代码质量**：Stars 数、维护活跃度、代码结构清晰度
- **学习价值**：有独特的设计决策或 pattern，不是简单的 CRUD
- **可访问性**：开源、可 clone、代码量可控（< 50k 行优先）

目标是找 2-3 个互补的项目。互补的意思是：它们用不同的方式解决同一类问题，
这样提炼出的知识会更全面（比如一个用 pipeline 模式，一个用 event 模式）。

输出格式：

```markdown
## 候选项目

| # | 项目 | Stars | 语言 | 为什么选它 | 关注点 |
|---|------|-------|------|-----------|--------|
| 1 | {name} | {stars} | {lang} | {一句话} | {重点看什么} |
| 2 | ... | ... | ... | ... | ... |

→ 你觉得哪个好？可以选多个。
```

## Phase 3: 用户确认

等用户选择要分析哪些项目。用户可能会：
- 直接选
- 要求换一些候选
- 调整关注方向

确认后进入 Phase 4。

## Phase 4: 深入分析

对每个选中的项目执行分析。具体步骤参考 Prism 的 /scan 和 /extract skill
（在 `skills/scan.md` 和 `skills/extract.md` 中有详细定义）。

核心流程：

1. **Clone**：`git clone --depth 1 {repo-url}` 到工作目录
2. **Scan**：读 README、分析目录结构、识别架构特征、找到跟需求最相关的代码区域
3. **Extract**：深入读关键源文件，围绕用户关注点提取：
   - 核心 pattern 是什么
   - 数据怎么流动
   - 边界在哪里
   - 变化怎么隔离
   - 不变量怎么保证

产出原始分析（内部中间产物，不需要用户确认）。

## Phase 5: 提炼打包

将原始分析转化为标准知识模块。具体规则参考 Prism 的 /distill skill
（在 `skills/distill.md` 中有详细定义）。

核心转化：
- "这个项目怎么做的" → "这个 pattern 是什么、什么时候该用"
- 去掉项目特定的类名/函数名，提炼为通用 pattern
- 按关注点组织，不按源项目结构

产出标准三件套到 Prism 的 `output/{module-name}/`：

```
output/{module-name}/
├── Meta.md
├── KNOWLEDGE.md          ← 知识本体
├── EVIDENCE.md           ← 来源证据
└── INTEGRATION_GUIDE.md  ← 集成指南
```

## Phase 6: 验证

按 Prism 的 /validate skill 检查（在 `skills/validate.md` 中有详细定义）：

```
□ 三件套齐全
□ 每个文件 ≤ 150 行
□ KNOWLEDGE.md 有去项目化、有取舍分析
□ EVIDENCE.md 有具体代码位置
□ INTEGRATION_GUIDE.md 有影响面、冲突、验证清单
□ output/INDEX.md 已更新
```

验证通过 → 通知用户模块已就绪，可以用 `/apply` 集成。

## 约束

- 每次 research 产出一个知识模块（不是多个）。如果需求太大，拆成多次 research。
- clone 的代码库放在临时目录，不污染 Prism 的 incoming/（因为 Cowork session 是临时的）。
- 如果 Prism repo 可访问（用户挂载了 folder），直接写 output/ 到 Prism。
  如果不可访问，产出到 Cowork 的工作目录，让用户自己 copy。
- web search 结果只做推荐，选择权在用户。
- 分析深度以"能产出有用的 pattern"为准，不需要读完所有源码。

## 注意

这个 skill 串联了 Prism 的 scan → extract → distill → validate 全流程，
但前面多了"理解需求"和"寻找对标"两步。它是面向 Cowork 用户的高层接口，
底层复用 Prism 的原子 skill 定义作为执行标准。

Prism skill 定义位置（如果需要参考细节）：
- `skills/scan.md` — 扫描规范
- `skills/extract.md` — 提取规范（含六个基本问题）
- `skills/distill.md` — 提炼规范（去项目化、三件套格式）
- `skills/validate.md` — 验证规范（五阶段检查）
- `skills/apply.md` — 应用规范（四阶段执行）
