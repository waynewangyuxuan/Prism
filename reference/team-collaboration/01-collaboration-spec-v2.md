# Spec-Driven GitHub 协作方案 v2

### 3-4 人 AI Coder 团队 · Submodule 架构 · Context OS 驱动

---

## 零、操作哲学：三条递归规则

整套 Spec 系统建立在三条简单规则上：

**规则 1：Everything is a file。** 一个概念——产品定义、架构设计、一条规范——先写成一个 Markdown 文件。

**规则 2：Too long → becomes a folder。** 文件超过 **150 行**就拆成文件夹，内容分布到多个小文件中。150 行是 AI 一次能完整消费、不遗漏细节的量。

**规则 3：Every folder gets a Meta.md。** Meta.md 是文件夹的"封面"——告诉 AI（和人）里面有什么、什么任务该读什么文件、大概多少行。

结构不是预先规划的，是内容长出来的。文件胖了就分裂，分裂后加封面。就这样。

---

## 一、核心架构：代码与 Spec 分仓

```
your-project/                    ← Code Repo
├── src/
├── tests/
├── .github/
│   ├── workflows/
│   └── ISSUE_TEMPLATE/
│       └── feature-or-bug.yml   ← Issue 模板（含 Spec Context 字段）
├── .githooks/
│   ├── post-checkout            ← 自动 pull spec submodule
│   └── pre-commit               ← 检查 spec 是否有未提交变更
├── CLAUDE.md                    ← AI Bootloader（最关键的文件）
└── spec/                        ← Spec Repo（Git Submodule）
    ├── Meta.md                  ← 根路由表
    │
    ├── Core/                    ← 产品定义 + 团队规范
    │   ├── Meta.md
    │   ├── Product/             ← PRD（长了就拆 folder）
    │   ├── Technical.md         ← 技术栈快速参考
    │   └── Regulation.md        ← 硬约束（含协作规范）
    │
    ├── Architecture/            ← 系统级设计：各部分如何组合
    │   └── Meta.md
    │
    ├── Frontend/                ← 前端：设计体系 + 组件 + 页面
    │   ├── Meta.md
    │   ├── DesignLanguage/      ← 色彩、字体、间距等
    │   ├── Components/          ← 组件 spec
    │   └── Pages/               ← 页面 layout + 路由
    │
    ├── Backend/                 ← 后端服务 + 业务逻辑
    │   ├── Meta.md
    │   └── {ServiceName}/       ← 每个服务一个 folder
    │
    ├── Data/                    ← 数据层：Schema + 迁移
    │   └── Meta.md
    │
    ├── API/                     ← 层间通信契约（可选，长大后从 Backend 独立）
    │   └── Meta.md
    │
    ├── Decisions/               ← ADR（架构决策记录）
    │   ├── Meta.md
    │   └── _TEMPLATE.md
    │
    ├── Milestone/               ← 开发计划 + 可并行任务分配
    │   ├── Meta.md
    │   └── M1/
    │       ├── Meta.md
    │       ├── Goal.md          ← Milestone 目标
    │       └── Tasks/           ← 可并行任务（每人一个文件）
    │
    ├── Progress/                ← Session 日志（目录化）
    │   ├── LATEST.md            ← 最近 48h 摘要（自动维护）
    │   └── {date}_{time}_{author}_{slug}.md
    │
    ├── Skills/                  ← 预置 AI 工具配置（信号型）
    │   ├── claude/              ← Claude Code skills
    │   └── cursor/              ← Cursor rules
    │
    ├── Todo.md                  ← 延期任务
    └── _INDEX_REPORT.md         ← 文档健康自检
```

**为什么分仓？**

| 维度 | Code Repo | Spec Repo |
|------|-----------|-----------|
| Commit 节奏 | Feature 粒度 | Session 粒度 |
| 合并策略 | PR + Review + CI | 信号型直接 push，契约型走 PR |
| Git log 语义 | 代码变更史 | 项目认知演化史 |

---

## 二、CLAUDE.md — AI Bootloader

这是 AI 看到的**第一个文件**，决定了整个 session 的质量。

```markdown
# {Project Name}

> {一句话描述}

**Tech**: TypeScript, Node.js, SQLite, Claude API
**Stage**: M2 开发中
**Team**: Wayne (lead), Alex, Chris

## Spec 系统

本项目使用 spec-driven 开发。所有设计文档在 `spec/` 子模块中。

**⚠️ 铁律：先读 Spec，再写代码。**

### 开始任何工作前
1. `cd spec && git pull origin main && cd ..`
2. 读 `spec/Meta.md` — 找到当前任务需要的上下文
3. 读 `spec/Core/Regulation.md` — 了解必须遵守的硬约束
4. 读 `spec/Progress/LATEST.md` — 了解最近发生了什么

### 核心规则
- **Spec 未覆盖的功能不允许实现** — 先更新 spec，再写代码
- **改代码 → 必须更新相关 spec**（双向绑定）
- **每个文件 ≤ 150 行** — 超过就拆成文件夹 + Meta.md
- **Session 结束必须写 Progress** — 这是下个人恢复上下文的唯一途径

### 快速参考
| 需要什么 | 去哪里 |
|---------|--------|
| 项目全貌 | `spec/Meta.md` |
| 产品需求 | `spec/Core/Product/Meta.md` |
| 开发约束 | `spec/Core/Regulation.md` |
| 架构设计 | `spec/Architecture/Meta.md` |
| 模块详情 | `spec/Modules/Meta.md` |
| 最近进展 | `spec/Progress/LATEST.md` |
| 延期任务 | `spec/Todo.md` |
| 历史决策 | `spec/Decisions/Meta.md` |
```

---

## 三、Issue → Spec → Code 导航

### 核心问题

新人拿到 issue #16，他需要知道：**读哪些 spec、遵守哪些约束、改完之后更新什么。**

### 解法：Issue 模板内置 Spec Context

`.github/ISSUE_TEMPLATE/feature-or-bug.yml`:

```yaml
name: Feature / Bug
description: Create a new feature request or bug report
body:
  - type: input
    id: title
    attributes:
      label: Title
      placeholder: "OAuth callback broken after redirect"
    validations:
      required: true

  - type: textarea
    id: description
    attributes:
      label: Description
      placeholder: "Describe the feature or bug..."
    validations:
      required: true

  - type: textarea
    id: spec_context
    attributes:
      label: "Spec Context (开始工作前读这些)"
      description: "列出相关的 spec 文件路径，帮助接手人快速加载上下文"
      placeholder: |
        - Architecture: spec/Architecture/03_COMPUTER_LOGIC.md §一
        - Module: spec/Modules/03_ai_service.md
        - Regulation: spec/Core/Regulation.md §5
        - Estimated context: ~200 lines
    validations:
      required: false

  - type: textarea
    id: acceptance
    attributes:
      label: Acceptance Criteria
      placeholder: |
        - [ ] OAuth callback correctly handles redirect
        - [ ] Unit test covers the fix
        - [ ] Related spec updated if design changed
```

**如果 Spec Context 没填**：/start-session 的 AI 会根据 issue 描述 + Meta.md 自动推荐。

### 新人工作流

```
拿到 issue #16
    ↓
打开 issue → 看 Spec Context 字段 → 知道要读哪些 spec 文件
    ↓
读 spec（~200 行）→ 理解设计意图和约束
    ↓
思考怎么解决 → 写代码
    ↓
如果发现 spec 有误 → 先开 spec PR（见 §七）
如果 spec 正确 → 直接实现
    ↓
写 Progress → 开 code PR → Done
```

**目标：从打开 issue 到开始思考问题，不超过 10 分钟。**

---

## 四、Spec Repo 两级权限

### 信号型：直接 push to main

频繁更新、低风险、不影响代码行为。

| 文件 | 说明 |
|------|------|
| `Progress/*` | Session 日志 |
| `Progress/LATEST.md` | 摘要（自动维护） |
| `Todo.md` | 延期任务 |
| `_INDEX_REPORT.md` | 文档健康自检 |

### 契约型：必须 PR + 1 Approval

改动直接影响所有人的 AI 行为方式。

| 文件 | 说明 |
|------|------|
| `Core/Regulation.md` | 行为契约 |
| `Architecture/**` | 架构 spec |
| `Modules/**` | 模块 spec |
| `Core/Product/**` | PRD |
| `Decisions/**` | ADR |
| `**/Meta.md` | 路由表 |

### GitHub Rulesets 配置

```
Ruleset: "Protect Contract Docs"
  Target: main branch
  Bypass: none
  Rules:
    - Require PR with 1 approval for:
      - Core/Regulation.md
      - Architecture/**
      - Modules/**
      - Core/Product/**
      - Decisions/**
      - **/Meta.md

Ruleset: "Allow Signal Docs"
  Target: main branch
  Bypass: all team members
  Rules:
    - Allow direct push for:
      - Progress/**
      - Todo.md
      - _INDEX_REPORT.md
```

---

## 五、Progress 目录化 + LATEST.md 摘要

### 文件命名

```
Progress/
├── LATEST.md                                          ← 最近 48h 摘要
├── 2026-02-17_1430_wayne_auth-module-complete.md
├── 2026-02-17_1545_alex_api-endpoint-refactor.md
└── ...
```

命名规则：`{YYYY-MM-DD}_{HHMM}_{author}_{title-slug}.md`

### 单条 Progress 内部结构

```markdown
# {Title}

- **Author**: {name}
- **Time**: {YYYY-MM-DD HH:MM}
- **Issue**: #{issue-number}
- **Branch**: {branch-name}

## What happened
简述本次 session 完成的工作。

## Files changed
- src/services/auth.ts (updated)
- spec/Architecture/Auth.md (updated)

## Decisions made
- 决策内容（重大决策引用 ADR）

## Next up
- 下一步需要做什么
- 推迟了什么（同步到 Todo.md）
```

### LATEST.md — 上下文恢复入口

由 /end-session 自动维护，滚动保留最近 48 小时：

```markdown
# Recent Activity

> Auto-updated by /end-session. Last refresh: 2026-02-18 10:30.

## Active Work

| Who | Working on | Branch | Status |
|-----|-----------|--------|--------|
| Wayne | Auth module (#16) | feat/16-oauth-fix | PR open |
| Alex | API redesign (#12) | feat/12-api-v2 | In progress |
| Chris | Dashboard UI (#18) | feat/18-dashboard | Blocked by #12 |

## Last 48h Summary

### Feb 18
- **Chris** 09:10 — Dashboard UI first pass. Basic layout done, API integration pending.

### Feb 17
- **Wayne** 16:20 — Fixed OAuth callback. Updated Auth.md. PR ready.
- **Alex** 15:45 — API endpoint refactor. 3/7 endpoints migrated.
- **Wayne** 14:30 — Auth module complete. 12 tests passing.

## Blockers
- Chris: Dashboard depends on API redesign (blocked by Alex's #12)

## Deferred (from Todo.md)
- i18n support → deferred to M3
- Performance benchmarks → after M2 feature-complete
```

新 session 只需读 LATEST.md（~40 行）就能完全恢复上下文。需要深入再读具体 Progress 文件。

---

## 六、Session 协议

### /start-session

```
触发：每次开始 AI coding session 时调用
输入：issue 编号（可选）

执行流程：
1. [Auto] cd spec && git pull origin main
2. [Auto] 读 Progress/LATEST.md → 输出最近动态
3. [Auto] 读 Todo.md → 输出与当前人相关的待办

4. [If issue 提供]
   → 读 GitHub issue description
   → 从 issue 的 Spec Context 字段提取文件列表
   → 加载对应 spec 文件
   → 读 Regulation.md 提取相关约束
   → 输出：
     "Working on #16: OAuth callback fix
      已加载上下文 (~180 lines):
      - Architecture/Auth.md
      - Modules/03_ai_service.md §Auth
      相关约束:
      - EventBus-only 通信
      - 必须有 unit test
      Ready to go."

5. [If issue 未提供]
   → 读 Meta.md
   → 输出 Context Injection Guide
   → 问 "你今天要做什么？"
```

### /end-session

```
触发：每次结束 AI coding session 时调用

执行流程：
1. [交互] "本次 session 完成了什么？"
2. [Auto] 读 git diff --stat → 生成 Files changed
3. [交互] "做了什么设计决策？（可跳过）"
4. [交互] "下一步是什么？有什么被推迟了？"
5. [Auto] 生成 Progress/{date}_{time}_{author}_{slug}.md
6. [Auto] 更新 LATEST.md（追加本次记录，清理 48h 之前的）
7. [Auto] 如有新 deferred task → 追加到 Todo.md
8. [Auto] cd spec && git add . && git commit -m "progress: {slug}" && git push
9. [Check] 如果本次改了契约型文档 →
   提醒："你修改了 Architecture/Auth.md，这是契约型文档，需要开 spec PR。"
10. [Check] 如果有文件超过 150 行 →
    提醒："Auth.md 现在有 178 行，需要拆分。要现在处理吗？"
```

---

## 七、Spec 变更与 Code 变更的时序

这是团队协作中最容易混乱的地方。三种场景，三种处理方式：

### 场景 A：纯实现（Spec 正确，不需要改）

最常见的情况。

```
1. 开 code branch: feat/16-oauth-fix
2. 按 spec 实现
3. 写 Progress（信号型，直接 push spec）
4. 开 code PR
   → PR 描述引用 spec: "Implements per spec/Architecture/Auth.md"
5. Review → Merge → Done
```

### 场景 B：实现中发现 Spec 需要修改

```
1. 正在实现 #16，发现 Auth 流程设计有问题
2. 暂停代码工作

3. 开 spec branch: spec/16-auth-flow-update
4. 修改 Architecture/Auth.md
5. 开 spec PR，标注：
   → title: "update: Auth flow — add retry on callback failure"
   → body: "Discovered during #16 implementation. Auth flow needs retry."
6. 通知 team review

7. spec PR 合并后 → 回到 code branch
8. 基于新 spec 继续实现
9. 开 code PR，引用 spec PR:
   → "Implements updated Auth flow (spec-repo#5)"
```

**关键规则：Spec PR 先于 Code PR 合并。** 不允许代码和 spec 不一致的状态进入 main。

### 场景 C：紧急修复（Spec 变更很小）

```
如果 spec 变更极小（修正一个字段名、补一个遗漏的错误码）：
1. 可以在 code PR 中同时提 spec 变更
2. PR 描述标注："Minor spec correction included"
3. Reviewer 需要同时 review spec 和 code 变更
```

仅限 < 10 行的 spec 修正。超过就走场景 B。

---

## 八、Code Repo 协作流程

### 分支策略：GitHub Flow

```
main (永远可部署)
  ├── feat/16-oauth-fix       ← Wayne
  ├── feat/12-api-v2          ← Alex
  └── feat/18-dashboard       ← Chris
```

分支命名：`{type}/{issue-number}-{short-description}`

type: `feat` | `fix` | `refactor` | `docs` | `chore`

### Commit Message

```
{type}: {简短描述} (#{issue-number})

{可选的详细说明}
```

示例：`feat: add OAuth callback retry (#16)`

### PR 约束

- 每个 PR **≤ 300 行**变更。AI Coder 产出快，更要控制粒度。
- **至少 1 人 Review** 通过
- CI 通过
- PR 描述必须填 **Spec Reference**（读了哪些 spec）

### Code PR 模板

```markdown
## What
{简述这个 PR 做了什么}

## Why
Closes #{issue-number}

## Spec Reference
- `spec/Architecture/Auth.md` — Auth flow design
- `spec/Core/Regulation.md` §5 — Architecture constraints

## Spec Changes
- [ ] No spec changes needed
- [ ] Spec updated (spec-repo PR #{number})
- [ ] Minor spec correction included in this PR

## Checklist
- [ ] Tests pass
- [ ] Lint pass
- [ ] Progress written
- [ ] Related spec up to date
```

### Spec PR 模板

```markdown
## What changed
{简述改了哪些 spec 文件、为什么}

## Triggered by
- Discovered during #{code-issue-number}
- OR: Planned spec improvement

## Files
| File | Action | Lines After |
|------|--------|-------------|
| Architecture/Auth.md | Updated | 128 |

## Checklist
- [ ] All files ≤ 150 lines
- [ ] New folders have Meta.md
- [ ] Context Injection Guide updated (if routing changed)
- [ ] No contradiction with Regulation.md
```

---

## 九、Submodule 自动化

### Git Hooks（Code Repo）

`.githooks/post-checkout`:

```bash
#!/bin/sh
# 切换分支后自动更新 spec submodule
git submodule update --remote --merge 2>/dev/null
```

`.githooks/pre-commit`:

```bash
#!/bin/sh
# 检查 spec 有没有未提交的变更
if [ -d "spec" ]; then
  cd spec
  if [ -n "$(git status --porcelain)" ]; then
    echo "⚠️  spec/ has uncommitted changes."
    echo "   Run: cd spec && git add . && git commit && git push"
    echo "   Then come back and commit code."
    exit 1
  fi
  cd ..
fi
```

### 初始化

```bash
# 首次克隆
git clone --recurse-submodules <code-repo-url>

# 启用 hooks
git config core.hooksPath .githooks

# 设置 submodule 自动递归
git config submodule.recurse true
```

### 日常操作（如果 hook 不 work 时的 fallback）

```bash
# 拉取 spec 最新
cd spec && git pull origin main && cd ..

# 更新 spec 后同步到 code repo
cd .. && git add spec && git commit -m "chore: sync spec submodule" && git push
```

---

## 十、CI 检查

### Code Repo CI

```yaml
name: CI
on:
  pull_request:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: true
      - run: npm ci
      - run: npm test
      - run: npm run lint
```

### Spec Repo CI

```yaml
name: Spec Health
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Check 150-line limit
        run: |
          echo "Files exceeding 150 lines:"
          found=0
          while IFS= read -r f; do
            lines=$(wc -l < "$f")
            if [ "$lines" -gt 150 ]; then
              echo "  ❌ $f: $lines lines (limit: 150)"
              echo "     → Split into folder + Meta.md"
              found=1
            fi
          done < <(find . -name "*.md" -not -path "./Progress/*")
          [ "$found" -eq 0 ] && echo "  ✅ All files within limit"
          exit $found

      - name: Check Meta.md in folders
        run: |
          echo "Checking Meta.md presence:"
          found=0
          for dir in */; do
            case "$dir" in
              Progress/|.github/) continue ;;
            esac
            if [ ! -f "${dir}Meta.md" ]; then
              echo "  ❌ Missing Meta.md in $dir"
              found=1
            fi
          done
          [ "$found" -eq 0 ] && echo "  ✅ All folders have Meta.md"
          exit $found

      - name: Validate Progress naming
        run: |
          for f in Progress/*.md; do
            [ "$f" = "Progress/LATEST.md" ] && continue
            [ "$f" = "Progress/*.md" ] && continue
            base=$(basename "$f")
            if [[ ! "$base" =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}_[0-9]{4}_ ]]; then
              echo "❌ Invalid Progress filename: $base"
              echo "   Expected: YYYY-MM-DD_HHMM_author_title.md"
              exit 1
            fi
          done
          echo "✅ All Progress files correctly named"
```

---

## 十一、Regulation.md 增补条款

以下条款需要追加到项目的 Regulation.md 中：

```markdown
## Spec-Code Sync（团队协作）

### Spec-First 规则
- 不允许实现 spec 中未描述的功能
- 发现 spec 有误 → 先开 spec PR，合并后再提 code PR
- 仅限 < 10 行的 spec 修正可随 code PR 一起提

### Session 纪律
- 每个 AI session 必须以 /start-session 开始
- 每个 AI session 必须以 /end-session 结束（写 Progress）
- 结束时检查：是否有文件超 150 行需要拆分

### PR 规范
- Code PR 必须填写 Spec Reference（读了哪些 spec）
- Code PR ≤ 300 行变更
- 分支命名：{type}/{issue-number}-{description}
- Commit 格式：{type}: {描述} (#{issue})

### 文档健康
- 每个 Milestone 结束时刷新 _INDEX_REPORT.md
- 超过 150 行的文件在下一个 session 中拆分
- 拆分后：内容分到子文件 + 写 Meta.md + 更新上级 Meta.md
```

---

## 十二、Day 1 行动清单

```
基础设施（1-2 小时）
1. □ 创建 Spec Repo（独立 GitHub 仓库）
2. □ 创建 Code Repo，添加 spec 为 submodule
3. □ 配置 .githooks/（post-checkout + pre-commit）
4. □ 在 Spec Repo 设置 Rulesets（信号型 vs 契约型）
5. □ 在 Code Repo 设置 branch protection（PR + Review + CI）

内容初始化（2-3 小时）
6. □ 编写 CLAUDE.md（按 §二 模板）
7. □ 初始化 Spec Repo 结构：
     - Meta.md（根路由表，Context Injection Guide）
     - Core/Regulation.md（含团队协作条款）
     - Core/Product/Meta.md（PRD）
     - Progress/LATEST.md（初始为空模板）
     - Todo.md
     - Decisions/_TEMPLATE.md
8. □ 创建 Issue 模板（含 Spec Context 字段）
9. □ 创建 Code PR 模板 + Spec PR 模板
10. □ 设置 CI（Code Repo + Spec Repo）

工具封装（1-2 小时）
11. □ 封装 /start-session skill（按 §六 定义）
12. □ 封装 /end-session skill（按 §六 定义）

验证（30 分钟）
13. □ 每人走一遍完整流程：
     → 认领一个 test issue
     → /start-session #test
     → 做一个小改动
     → /end-session
     → 开 PR → Review → Merge
14. □ 确认所有人的 hook 生效、CI 通过、LATEST.md 正确更新
```
