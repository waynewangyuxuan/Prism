# Spec-Driven 团队协作

> AI Coder 团队的完整协作模式：Context OS 结构升级 + 双仓架构 + session 协议 + 变更时序。
> 来源：Context OS 实践总结（Inxtone 项目验证）

---

## § 1 Context OS Spec 结构（最新版）

标准 spec 目录结构，按关注点分层：

```
spec/
├── Meta.md                 ← 根路由（Context Injection Guide）
├── Core/                   ← 产品定义 + 团队规范
│   ├── Product/            ← PRD（长了就拆 folder）
│   ├── Technical.md        ← 技术栈快速参考
│   └── Regulation.md       ← 硬约束（含协作条款）
├── Architecture/           ← 系统级设计
├── Frontend/               ← 设计体系 + 组件 + 页面
│   ├── DesignLanguage/
│   ├── Components/
│   └── Pages/
├── Backend/                ← 每个服务一个 folder
├── Data/                   ← Schema + 迁移
├── API/                    ← 层间通信契约（可选，从 Backend 长出来）
├── Decisions/              ← ADR
├── Milestone/              ← 每个 M 一个 folder（Goal.md + Tasks/）
├── Progress/               ← Session 日志（目录化） + LATEST.md
├── Skills/                 ← AI 工具配置（claude/ + cursor/）
├── Todo.md                 ← 延期任务
└── _INDEX_REPORT.md        ← 文档健康自检
```

升级要点：Design/ 拆为 Frontend/（含 DesignLanguage/Components/Pages/），Modules/ 按前后端重组到 Frontend/ 和 Backend/，新增 Data/、API/、Skills/，Progress 从单文件升级为目录，Milestone 内部标准化为 Goal.md + Tasks/。

---

## § 2 双仓架构

代码和 spec 分别用独立 Git 仓库，通过 submodule 关联。

分仓原因：commit 节奏不同（代码是 feature 粒度，spec 是 session 粒度）、合并策略不同（spec 信号型文档可直接 push）、git log 语义不同。

Submodule 配合 git hooks 自动同步：post-checkout 自动 pull spec，pre-commit 检查 spec 是否有未提交变更。初始化需设置 `git config core.hooksPath .githooks` 和 `git config submodule.recurse true`。

---

## § 3 AI Bootloader（CLAUDE.md）

AI 看到的第一个文件。内容：项目一句话描述 + 技术栈 + 当前阶段 + 团队成员 + "先读 Spec 再写代码"铁律 + 开始工作四步流程（pull spec → 读 Meta.md → 读 Regulation → 读 LATEST.md）+ 快速参考表。CLAUDE.md 是 ABI（行为契约），不重复 spec 内容。

---

## § 4 Issue → Spec → Code 导航

Issue 模板内置 Spec Context 字段（列出相关 spec 路径 + 预估行数）。新人拿到 issue 照着读，10 分钟内开始工作。未填时 AI 根据 issue + Meta.md 自动推荐。

---

## § 5 两级权限

**信号型（直接 push）**：Progress/、LATEST.md、Todo.md、_INDEX_REPORT.md。
**契约型（PR + 1 Approval）**：Regulation.md、Architecture/、Backend/、Frontend/、Product/、Decisions/、所有 Meta.md。
通过 GitHub Rulesets 强制执行。

---

## § 6 Session 协议 + Progress 目录化

**/start-session**：pull spec → 读 LATEST.md → 读 Todo.md → 加载 issue 的 Spec Context → 输出约束 → Ready。
**/end-session**：确认完成内容 → git diff 生成 files changed → 写 Progress/{date}_{time}_{author}_{slug}.md → 更新 LATEST.md（滚动 48h）→ push 信号型 → 检查契约型变更和 150 行限制。

LATEST.md 是上下文恢复入口，包含 Active Work 表 + Last 48h Summary + Blockers。

---

## § 7 Spec 与 Code 变更时序

**场景 A — 纯实现**：按 spec 写代码 → Progress → code PR。
**场景 B — 发现 Spec 需改**：暂停代码 → 开 spec PR → 合并后继续。**Spec PR 先于 Code PR 合并。**
**场景 C — 紧急小修**：< 10 行 spec 修正可随 code PR 一起提。

---

## § 8 PR 模板 + CI + 分支规范

**Code PR**：含 Spec Reference、Spec Changes 状态、每 PR ≤ 300 行。
**Spec PR**：含触发原因、文件行数表、行数 + Meta.md checklist。
**分支命名**：`{type}/{issue-number}-{description}`。
**Spec CI**：150 行检查 + Meta.md 存在检查 + Progress 命名检查。
**Code CI**：需配置 `submodules: true`。

---

## § 9 迁移指引

### Regulation.md 拆分

当 Regulation.md 超过 150 行 → 拆成 Regulation/ folder：

```
Core/Regulation/
├── Meta.md           ← 路由
├── CodeStyle.md      ← 原 §2
├── GitWorkflow.md    ← 原 §3 + 新协作条款
├── Testing.md        ← 原 §4 + §9
├── Architecture.md   ← 原 §5
├── i18n.md           ← 原 §6
├── Dependencies.md   ← 原 §7
└── Security.md       ← 原 §8
```

### Progress.md → Progress/ 目录迁移

1. 按日期标记拆成多个文件，命名 `{YYYY-MM-DD}_{HHMM}_{author}_{slug}.md`
2. 最近 48h 内容提取到 LATEST.md
3. 原 Progress.md 可保留为 Progress/archive.md 备查

### Design/ → Frontend/ 重组

Design/ 下的设计体系文档迁入 Frontend/DesignLanguage/，组件和页面分别建 folder。

---

## § 10 设计决策与取舍

**适用**：3-4 人 AI Coder 团队 + Context OS。
**不适用**：单人项目、纯人工团队、超大团队。

**Tradeoff — 分仓**：增加 submodule 维护成本，但 AI Coder 团队的 spec 变更频率使分仓收益明显。
**Tradeoff — Spec-first 严格度**：场景 C（< 10 行）提供安全阀。
**Tradeoff — LATEST.md 48h**：工作日连续开发假设，周末靠具体 Progress 文件补充。
