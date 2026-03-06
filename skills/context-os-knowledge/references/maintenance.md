# 维护与演化

## 日常维护（最低要求）

**每个 session 结束**：写 Progress + 更新 Todo + 新建文件则更新 Meta.md。

**每周/sprint**：检查过长文件、CIG 准确性、Milestone 更新。

**每个 Milestone 结束**：回顾 Decisions/、检查 Regulation、检查整体结构。

## 过时内容

### Stale 信号
- Progress 提到的文件已不存在
- Meta.md 行数与实际差距大
- Regulation 约束已不再遵守
- ADR 决策已推翻但没新 ADR

### 处理
更新优于删除。完全无用 → 移 archive/。Meta.md 是清理入口——定期检查链接和行数。

## 结构重组

项目方向/技术栈/团队规模重大变化时需要。当作局部 Bootstrap（Audit → Triage → Structure），记 ADR。

## AI 作为维护者

AI 每个 session 天然读 Meta.md、Progress、Regulation。发现小错可顺手修，重大调整需用户确认。
