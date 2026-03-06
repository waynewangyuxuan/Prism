# 集成指南：Spec-Driven 协作（全量版）

## § 适用场景

- AI Coder 团队，需要多人并行开发且保持 spec 与代码同步
- 项目已有 Context OS spec 结构（可能是早期版本）
- 准备引入新成员，需要标准化协作流程

---

## § 前置条件

```
□ 有 CLAUDE.md
□ 有 spec/ 目录（或准备分仓）
□ spec/ 中有 Meta.md 根路由
□ spec/ 中有 Core/Regulation.md
□ GitHub 仓库（用于 Rulesets、Issue 模板、CI）
```

---

## § 影响面分析

### Code Repo

| 区域 | 变更 | 说明 |
|------|------|------|
| CLAUDE.md | 修改 | 追加 session 协议 + 快速参考表 |
| .github/ISSUE_TEMPLATE/ | 新增 | 含 Spec Context 字段的 issue 模板 |
| .github/pull_request_template.md | 新增 | Code PR 模板 |
| .githooks/ | 新增 | post-checkout + pre-commit |
| .github/workflows/ | 修改 | CI 加 submodules: true |

### Spec Repo

| 区域 | 变更 | 说明 |
|------|------|------|
| Meta.md | 修改 | 追加 Progress/、Skills/ 路由 |
| Core/Regulation.md | 拆分 + 追加 | 拆为 folder，追加协作条款 |
| Progress/ | 新增 | 替代 Progress.md，含 LATEST.md |
| Skills/ | 新增 | start-session + end-session skill |
| Todo.md | 保留 | 已有则保留 |
| _INDEX_REPORT.md | 保留 | 已有则保留 |
| Decisions/ | 追加 ADR | 记录采用协作模式的决策 |
| Frontend/ | 重组 | 从 Design/ 迁移（如果需要） |
| Backend/ | 重组 | 从 Modules/ 按前后端拆分（如果需要） |
| Milestone/ | 调整 | 标准化为 M{n}/Goal.md + Tasks/ |
| .github/ | 新增 | Spec PR 模板 |
| CI workflow | 新增 | 150 行检查 + Meta.md 检查 |

---

## § 与已有内容的潜在冲突

**Regulation.md 拆分**：拆分后所有引用 `Regulation.md` 的地方需要更新为 `Regulation/` 路径。
**已有 PR 模板**：需要融入 Spec Reference 字段而非替换。
**已有 CI**：code CI 需追加 submodules: true，不替换已有步骤。
**Design/ → Frontend/ 重组**：所有引用 Design/ 的 Meta.md 和 CLAUDE.md 需更新路径。
**Progress.md → Progress/**：所有引用 Progress.md 的文件需更新。

---

## § 执行顺序

### Round 1 — 结构升级（不影响当前工作）

```
1. □ Regulation.md 拆分为 Regulation/ folder
2. □ Progress.md 迁移为 Progress/ 目录 + LATEST.md
3. □ Design/ → Frontend/ 重组（如果适用）
4. □ Modules/ → Frontend/ + Backend/ 重组（如果适用）
5. □ 新增 Skills/ 目录 + start-session + end-session
6. □ 更新所有受影响的 Meta.md 路由
7. □ 更新 CLAUDE.md 引用路径
```

### Round 2 — 协作基础设施

```
8. □ 分仓：创建独立 Spec Repo + 设为 submodule
9. □ 配置 .githooks/（post-checkout + pre-commit）
10. □ 创建 Issue 模板（含 Spec Context）
11. □ 创建 Code PR 模板 + Spec PR 模板
12. □ Regulation/ 追加协作条款（Spec-First、Session 纪律、PR 规范）
13. □ 创建 ADR — 采用 Spec-Driven 协作模式
```

### Round 3 — 自动化 + 保护

```
14. □ 配置 GitHub Rulesets（信号型 vs 契约型）
15. □ Spec Repo CI（150 行 + Meta.md + Progress 命名）
16. □ Code Repo CI 追加 submodules: true
17. □ Milestone 结构标准化（Goal.md + Tasks/）
```

### Round 4 — 验证

```
18. □ 每人走一遍完整流程：认领 issue → /start-session → 改动 → /end-session → PR
19. □ 确认 hooks 生效、CI 通过、LATEST.md 更新
20. □ 确认所有文件 ≤ 150 行、所有 folder 有 Meta.md
```

---

## § 验证清单

```
结构
- [ ] Regulation 已拆为 folder，每个文件 ≤ 150 行
- [ ] Progress 已迁移为目录，LATEST.md 存在
- [ ] 所有 folder 有 Meta.md
- [ ] Frontend/ 结构正确（如果重组了）

协作
- [ ] Spec 是 Code Repo 的 submodule
- [ ] .githooks 正常工作
- [ ] Issue 模板含 Spec Context 字段
- [ ] Code PR 和 Spec PR 模板就位
- [ ] Regulation/ 含协作条款

自动化
- [ ] GitHub Rulesets 配置完成
- [ ] Spec CI 三项检查通过
- [ ] Code CI 含 submodules: true

端到端
- [ ] 完整流程跑通（issue → session → PR）
- [ ] LATEST.md 正确反映最近活动
```
