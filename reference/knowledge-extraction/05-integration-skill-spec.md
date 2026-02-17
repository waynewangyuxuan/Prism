# 知识集成 Skill 接口规范

> `/integrate-knowledge` — 让项目的 coding agent 消化外部知识模块并融入 spec 结构。

---

## 接口概览

```
输入：一个知识模块文件夹（标准三件套）
输出：更新过的项目 spec 文件 + ADR + Progress 记录
触发：手动调用 /integrate-knowledge {path-to-module}
```

---

## 1. 知识模块的标准格式（输入接口）

任何要被集成的知识模块，必须包含以下三个文件：

```
{module-name}/
├── KNOWLEDGE.md           ← 必须。知识本体。
├── EVIDENCE.md            ← 必须。来源和证据。
└── INTEGRATION_GUIDE.md   ← 必须。集成指南。
```

### KNOWLEDGE.md 规范

```markdown
# {知识领域名称}

> {一句话描述这个模块覆盖什么知识}
> 来源：{从哪些项目/论文/实践中提取}

---

## § 1 {主题一}
{按关注点组织的知识内容}

## § 2 {主题二}
...

## § N {设计决策与取舍}
{什么时候该用、什么时候不该用、tradeoffs}
```

**规则：**
- 按关注点组织，**不按目标项目的结构组织**（因为每个项目结构不同）
- 每个 § 应该是一个可独立理解的知识块
- 包含具体的模式/代码示例，不只是抽象原则
- 包含 tradeoffs（什么时候该用、不该用）

### EVIDENCE.md 规范

```markdown
# 证据与来源

## 来源项目
| 项目 | 版本 | Stars | 语言 |
|------|------|-------|------|
| ... | ... | ... | ... |

## § 1 {主题一} 的证据
- **来源**: {项目名} `{文件路径}`
- **具体**: {函数名/类名/代码位置}
- **代码位置**: lines {N}-{M}
```

**规则：**
- 每个 KNOWLEDGE.md 中的核心论断都应该有对应的证据
- 证据指向具体的代码位置（文件 + 行号），不只是项目名
- 集成后不进入项目 spec 正文，但可追溯

### INTEGRATION_GUIDE.md 规范

```markdown
# 集成指南

## § 适用场景
{什么类型的项目适合集成这个知识}

## § 影响面分析
{这个知识会影响项目 spec 的哪些区域}
- Architecture/ 区域：...
- Regulation.md 区域：...
- Backend/ 区域：...
- Decisions/ 区域：...

## § 与已有内容的潜在冲突
{如果项目已有类似的设计，可能的冲突点}

## § 集成后的验证清单
- [ ] ...

## § 集成优先级建议
{如果不能一次性集成，建议的顺序}
```

**规则：**
- 影响面用"区域"描述，**不指定具体文件名**（因为不知道目标项目的文件结构）
- 潜在冲突必须写——这是 AI 判断"该不该集成这部分"的关键输入
- 验证清单是可勾选的 checklist

---

## 2. Skill 执行流程（处理逻辑）

当 agent 调用 `/integrate-knowledge spec/incoming/event-driven-architecture/` 时：

### Phase 1: 理解（只读，不修改任何文件）

```
1. 验证输入：检查 KNOWLEDGE.md / EVIDENCE.md / INTEGRATION_GUIDE.md 三件套是否齐全
2. 读项目 spec：
   - spec/Meta.md → 理解项目整体结构
   - 按需下钻到 Architecture/Meta.md, Backend/Meta.md 等
   - 读 Core/Regulation.md → 了解已有约束
3. 读知识模块：
   - KNOWLEDGE.md → 理解知识内容
   - INTEGRATION_GUIDE.md → 了解影响面和冲突
4. 产出：集成计划（纯文本，展示给用户确认）
```

### Phase 2: 计划（展示给用户，等待确认）

```
集成计划输出格式：

## 集成计划：{知识模块名}

### 将新增的文件
| 文件 | 位置 | 预估行数 | 内容摘要 |
|------|------|---------|---------|
| EventArchitecture.md | Architecture/ | ~80 | 事件驱动架构设计 |

### 将修改的文件
| 文件 | 变更类型 | 预估新增行数 | 变更摘要 |
|------|---------|------------|---------|
| Regulation.md | 追加 | ~15 | 事件通信约束 |

### 将创建的 ADR
| ADR | 主题 |
|-----|------|
| ADR-00XX | Event Communication Strategy |

### 潜在风险
- {与已有内容冲突的具体描述}

### 需要用户确认
- {任何需要用户做决策的点}

→ 确认后执行？(y/n)
```

### Phase 3: 执行（用户确认后）

```
1. 按计划创建/修改文件
2. 每修改一个文件后检查行数：
   - > 150 行 → 立即拆分 + 写 Meta.md
3. 更新受影响的 Meta.md 的 Context Injection Guide
4. 创建 ADR（如果计划中有）
5. 更新 Regulation.md（如果计划中有）
```

### Phase 4: 验证

```
1. 跑 INTEGRATION_GUIDE.md 中的验证清单
2. 检查所有文件 ≤ 150 行
3. 检查所有新文件夹有 Meta.md
4. 检查 Regulation.md 新增条款与已有条款无矛盾
5. 刷新 _INDEX_REPORT.md
6. 写 Progress 记录
7. 输出验证结果摘要
```

---

## 3. 输出接口（产出物）

执行完成后，skill 产出：

| 产出物 | 位置 | 说明 |
|--------|------|------|
| 更新的 spec 文件 | 项目 spec/ 各位置 | 新知识已融入 |
| 新的 ADR | Decisions/ | 关键设计决策 |
| 更新的 Regulation.md | Core/ | 新增约束条款 |
| 更新的 Meta.md(s) | 各级文件夹 | 路由表更新 |
| 更新的 _INDEX_REPORT | spec/ 根 | 文档健康状态 |
| Progress 记录 | Progress/ | 本次集成的详细记录 |

---

## 4. 错误处理

| 情况 | 处理 |
|------|------|
| 三件套不齐 | 报错，告知缺什么 |
| 知识与已有 spec 严重冲突 | 在计划阶段标注，等用户决策 |
| 修改后文件超 150 行 | 自动触发拆分流程 |
| 用户拒绝计划 | 回到 Phase 2，调整计划 |

---

## 5. 使用示例

```bash
# 团队获得了一个新的知识模块
# （比如从开源项目提取的"支付系统幂等性设计"）

# 1. 把知识模块放到 spec 的 incoming 文件夹
cp -r payment-idempotency/ spec/incoming/

# 2. 调用 skill
/integrate-knowledge spec/incoming/payment-idempotency/

# 3. AI 读取项目结构 + 知识模块 → 输出集成计划
# 4. 用户确认
# 5. AI 执行集成 → 更新 spec 文件
# 6. AI 跑验证 → 输出结果
# 7. 用户 review → 如果改了契约型文档 → 开 spec PR
```

---

## 6. 为什么需要这个接口

没有标准接口时：每次集成新知识，AI 需要从零理解"知识模块长什么样、该怎么消化"。这依赖 AI 的判断力，质量不稳定。

有了标准接口后：
- **知识模块的生产者**知道要输出什么格式（三件套）
- **项目的 AI agent**知道要 expect 什么输入、执行什么流程
- **验证是自动化的**（行数检查、Meta.md 检查、清单检查）
- **质量可控**——不是"AI 自由发挥"，是"AI 按接口执行"
