# 证据与来源

## 来源

| 来源 | 类型 | 说明 |
|------|------|------|
| Context OS 设计哲学 | 方法论 | 三条递归规则、MMU+ABI 架构 |
| Inxtone 项目实践 | 实际项目 | 首个完整应用 Context OS 的项目 |
| spec-driven-collaboration-v2.md | 规范文档 | 经两轮迭代的协作方案 |

---

## § 1 Context OS 结构升级 的证据

**Design/ → Frontend/ 拆分动机**：Inxtone 的 Design/ 混合了设计体系（色彩、字体）和组件 spec（交互逻辑），AI 加载时无法按任务精确选择。拆成 DesignLanguage/、Components/、Pages/ 后，Meta.md 可以按"改 UI" vs "改交互逻辑"精确路由。

**Modules/ 重组动机**：原 Modules/ 按业务模块编号（01_story_bible 到 10_database），不区分前后端。团队协作时，前端和后端开发者需要加载不同的 context，混在一起浪费 token。

**Progress 目录化动机**：Inxtone 的 Progress.md 已达 1160 行，严重违反 150 行规则。单文件无法按日期/作者筛选。目录化 + LATEST.md 摘要解决了两个问题。

---

## § 2 双仓架构 的证据

**分仓收益观察**：Inxtone 实践中，spec 每个 AI session 至少 1 次 Progress push，而代码每个 feature 1-3 次 commit。混在一起导致 git log 50%+ 是 spec 变更，淹没代码历史。

**Git hooks 选择**：post-checkout + pre-commit 两个 hook 覆盖了 submodule 最常见的两个痛点——切分支忘记同步、提交代码时 spec 有未提交变更。

---

## § 3 AI Bootloader 的证据

**"先读 Spec 再写代码"的效果**：未设置此规则前，AI 经常基于通用知识而非项目约束写代码。设置后一致性显著提高。CLAUDE.md 作为 ABI 的核心价值在于：AI 每次 session 都会读它，所以放在这里的规则执行率最高。

---

## § 4 Issue 导航 的证据

**Spec Context 字段的价值**：v1 review 发现核心缺失——新人拿到 issue 后没有"该读什么"指引。字段强制 issue 创建者提前规划上下文，本身提高了 issue 质量。

---

## § 5 两级权限 的证据

**分级逻辑**：观察 Inxtone 变更模式——Progress 每 session 变，Architecture 很少变。相同审批流程会严重拖慢日常工作。GitHub Rulesets 的 path-based 规则比 CODEOWNERS 更精确。

---

## § 6 Session 协议 的证据

**标准化动机**：AI session 最大浪费是上下文加载。/start-session 标准化后 AI 自动加载最近动态 + issue 上下文。/end-session 把写 Progress 变成流程一部分而非额外负担。

---

## § 7-8 变更时序与 PR 规范 的证据

**"Spec PR 先于 Code PR"**：无此规则时，代码和 spec 不一致状态进入 main，后续开发者基于错误 spec 工作。

**300 行 PR 限制**：AI Coder 产出速度远快于人工，不控制 PR 大小导致 reviewer 无法有效审查。基于"15 分钟能完成 review"估算。

---

## § 9 迁移指引 的证据

**Regulation.md 拆分**：Inxtone 的 Regulation.md 已 283 行，违反 150 行规则。按关注点拆分后每个文件 30-50 行，AI 可按任务精确加载（如只读 CodeStyle 或只读 Testing）。

**Progress.md 迁移**：1160 行单文件无法按日期/作者查询，且每次加载全量浪费 token。目录化后 LATEST.md 只需 ~40 行即可恢复上下文。
