# Evidence: Context OS Bootstrap

> 每个设计决策的来源与实践验证

---

## E1. 六阶段模型的来源

**直接经验**：Inxtone 项目的 Context OS 搭建过程。初始状态是散乱的 spec 文件（单文件 1639 行的 BUSINESS_LOGIC.md、不统一的命名、缺失的 Meta.md），经过多轮整理迁移到当前结构。实际过程中反复经历了"以为整理完了→发现新的材料→重新分诊"的循环。

**Operations Manual 验证**：reference/context-os/02-operations-manual.md 的 Part 1 描述了"从零构建"的理想路径（Phase 0→1→2→3），但实际项目往往不是"从零"而是"从乱"。六阶段模型在其基础上增加了 Audit 和 Triage 两个阶段来处理存量混乱。

## E2. Triage 四分法

**来源**：GTD (Getting Things Done) 的 capture → process → organize 模型，适配到文档迁移场景。

**Adopt/Distill/Archive/Surface 的区分来自 Inxtone 实践**：
- Adopt：Inxtone 已有的 Regulation.md 内容基本成熟，可以直接整理进 spec
- Distill：BUSINESS_LOGIC.md (1639 行) 需要大量提炼才能拆成合理的 spec 结构
- Archive：早期的设计探索文档，有参考价值但不应进入活跃 spec
- Surface：在整理过程中发现 Progress 没有标准化、Design 和 Frontend 职责不清——这些是用户之前没想到的问题

## E3. Surface（暴露空白）的价值

**认知科学依据**：外化 (externalization) 降低认知负荷。当知识被组织到可视的结构中时，"哪里缺了"变得显而易见。

**Inxtone 实际发现的 Gap**：
- 整理协作规范时发现缺少双仓分离策略 → 产生了 spec-driven-collaboration 模块
- 整理目录结构时发现 Design/ 和 Frontend/ 的边界模糊 → 产生了 Frontend/ 重组方案
- 整理 Progress 时发现单文件无法支撑多人 → 产生了 Progress 目录化 + LATEST.md 方案

这些都是用户在 early stage "还没 think about" 的事情，通过结构化整理自然浮现。

## E4. 最小播种（Seed 只建两个文件）

**来源**：Context OS 设计哲学的"渐进式采用"原则（01-design-philosophy.md §5.2）。

> "不需要'安装'或'初始化'。你可以只写一个 Meta.md 放在项目根目录——这就已经是这套系统了。"

**反面证据**：曾尝试一次性生成完整 spec 结构（所有目录 + 空文件），效果很差——大量空文件夹让 Meta.md 路由表充满了"TODO"，AI 看到时无法判断哪些是真实内容。

## E5. 循环迭代

**经验**：Inxtone 的 Context OS 搭建经历了至少 3 轮完整的 Audit→Verify 循环。每轮范围递减：第一轮处理核心产品定义和架构，第二轮处理协作规范和工作流，第三轮处理技术细节和测试策略。

**原因**：用户的认知也是渐进的。第一轮整理后，用户对项目的理解更清晰了，能回答之前回答不了的问题（Gap → 决策）。强制一轮完成会导致大量低质量的"占位"决策。

## E6. 150 行限制作为分裂触发器

**来源**：01-design-philosophy.md §2。

> "150 行是 AI 注意力的有效页大小。超过这个量，AI 开始'走神'——遗漏细节、混淆概念。"

**在 Bootstrap 中的特殊作用**：150 行限制不仅是格式约束，还是"何时需要更深思考"的信号。当一份材料被提炼后仍然超过 150 行，说明它包含了多个关注点，需要进一步分离——这往往暴露新的 Gap。

## E7. 交互式确认的必要性

**反面案例**：尝试让 AI 自动完成全部 Triage（不等用户确认），产生了错误：将一份"暂时搁置的设计方案"误判为"废弃内容"归档，实际上用户打算在下个 milestone 启用它。

**结论**：Adopt/Archive 的判断需要用户对项目未来方向的知识，AI 没有这个上下文。Surface/Gap 的优先级判断更是纯粹的产品决策。

*证据来源：Context OS 设计哲学文档、Operations Manual、Inxtone 项目迁移实践。*
