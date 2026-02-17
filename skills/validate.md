# /validate — 检查知识模块是否符合规范

## 触发

```
/validate output/{module-name}/
```

## 输入

- output/ 下的知识模块文件夹

## 执行流程

### 1. 结构检查

```
□ KNOWLEDGE.md 存在
□ EVIDENCE.md 存在
□ INTEGRATION_GUIDE.md 存在
□ 每个文件 ≤ 150 行
```

### 2. KNOWLEDGE.md 质量检查

```
□ 有标题和一句话描述
□ 标注了来源项目
□ 按 § 组织（每个 § 独立可理解）
□ 包含具体模式描述（不只是抽象原则）
□ 最后有"设计决策与取舍"章节
□ 不出现源项目的具体类名/函数名（已去项目化）
□ 包含 tradeoffs（什么时候用、什么时候不用）
```

### 3. EVIDENCE.md 质量检查

```
□ 每个 KNOWLEDGE.md 核心论断有对应证据
□ 证据有具体文件路径和行号
□ 有 commit hash
□ 来源项目表完整（项目名、版本、Stars、语言）
```

### 4. INTEGRATION_GUIDE.md 质量检查

```
□ 有适用场景描述
□ 有影响面分析（用"区域"不用具体文件名）
□ 有潜在冲突描述
□ 有验证清单（可勾选格式）
□ 有集成优先级建议
```

### 5. INDEX.md 一致性

```
□ output/INDEX.md 中有这个模块的条目
□ 条目信息与模块内容一致
```

## 输出

```markdown
## Validation Report: {module-name}

### Structure: ✅ / ❌
{详细结果}

### KNOWLEDGE.md: ✅ / ⚠️ / ❌
{详细结果，列出不合格项}

### EVIDENCE.md: ✅ / ⚠️ / ❌
{详细结果}

### INTEGRATION_GUIDE.md: ✅ / ⚠️ / ❌
{详细结果}

### INDEX.md: ✅ / ❌
{是否已索引}

### Overall: PASS / NEEDS FIXES
{如果 NEEDS FIXES，列出需要修正的具体项}
```

## 约束

- 只读操作，不自动修复
- 发现问题后报告给用户，由用户决定是否修正
- ⚠️ 表示"建议改进但不阻塞"，❌ 表示"必须修正"
