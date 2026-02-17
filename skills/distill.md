# /distill — 提炼原始分析为知识模块三件套

## 触发

```
/distill workspace/{analysis-file}.md
```

## 输入

- /extract 产出的原始分析文件

## 执行流程

1. **读原始分析**：理解提取出的模式、数据结构、设计决策
2. **去项目化**：
   - 把"SillyTavern 的 PromptManager 用 injection_depth 控制注入位置"
   - 变成"注入位置系统：用 position + depth + order 三维定位内容在 prompt 中的位置"
   - 核心转化：从"这个项目怎么做的" → "这个模式是什么、什么时候该用"
3. **按关注点组织**：不按源项目结构，按知识领域的逻辑关系组织
4. **写三件套**：

### KNOWLEDGE.md
- 每个 § 是一个可独立理解的知识块
- 包含具体模式描述 + 伪代码/示意图
- 最后一个 § 必须是"设计决策与取舍"（什么时候用、不用、tradeoffs）
- 不出现源项目的具体类名/函数名（已去项目化）

### EVIDENCE.md
- 每个 KNOWLEDGE.md 中的核心论断都有对应证据
- 证据格式：项目名 + 文件路径 + 行号 + commit hash
- 如果多个项目佐证同一个模式，都列出来

### INTEGRATION_GUIDE.md
- 适用场景（什么项目需要这个知识）
- 影响面分析（用"区域"描述，不用具体文件名）
- 潜在冲突（如果目标项目已有类似设计）
- 验证清单（可勾选的 checklist）
- 集成优先级（哪些先集成、哪些按需）

## 输出

保存到 `output/{module-name}/`

```
output/{module-name}/
├── KNOWLEDGE.md
├── EVIDENCE.md
└── INTEGRATION_GUIDE.md
```

同时更新 `output/INDEX.md`，追加新模块条目。

## 约束

- KNOWLEDGE.md 中不出现源项目的具体实现细节（类名、函数名）
- EVIDENCE.md 中必须有 commit hash
- INTEGRATION_GUIDE.md 的影响面用"区域"不用"文件名"
- 每个文件 ≤ 150 行（遵循 Context OS 规则）
