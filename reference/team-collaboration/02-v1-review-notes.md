# Spec-Driven GitHub 协作方案 — 审阅意见

> 核心评判标准：一个会 AI coding 的新人拿到 "work on issue #16"，能否在 10 分钟内投入思考问题本身？

---

## 整体评价

文档在 **Git 机制层面** 做得很完整——分仓、submodule、权限、CI、分支策略，照着做就能搭起来。

但它缺了 **认知流转层面** 的设计——新人进来之后，**脑子里发生什么**、AI 怎么引导他走对路。Git 机制是管道，认知流转才是水。

---

## 一、最大的 Gap：缺少 "Issue → Spec → Code" 的导航路径

文档的 Session 启动协议是：

```
1. git pull spec
2. 读最近 5 条 Progress
3. 读 Todo.md
4. 读 Meta.md
5. 按 Context Injection Guide 加载 spec
6. 开始工作
```

问题是：**第 4 步到第 5 步之间有一个巨大的认知跳跃。**

新人看到 Meta.md 的 Context Injection Guide：

| Task Scenario | Read These | Lines |
|---|---|---|
| Product requirements | Core/Product/Meta.md | ~40 |
| Architecture | Architecture/Meta.md | ~40 |
| Module details | Modules/Meta.md | ~40 |

他的问题是："我要做 issue #16（修复 OAuth 回调），这属于哪个 Task Scenario？"

**缺失的环节**：Issue 和 Spec 之间的映射。

### 建议补充：Issue 模板中自带 Spec 指针

```markdown
## Issue #16: OAuth callback broken after redirect

**Spec Context** (由创建 issue 的人填写):
- Architecture: `Architecture/03_COMPUTER_LOGIC.md` §一 AI Provider 抽象
- Module: `Modules/03_ai_service.md` Auth 部分
- Regulation: 注意 `§5 Architecture Constraints` 中的 EventBus 通信规则

**Estimated Context Load**: ~180 lines
```

这样新人打开 issue 就知道要读什么 spec。不需要自己从 Meta.md 根节点一路导航。

如果 issue 创建者没填 Spec Context → AI 也可以帮忙。`/start-session` 的时候，AI 读 issue 描述 + Meta.md，自动推荐需要加载的 spec 文件。

---

## 二、CLAUDE.md Bootloader 是最关键的文件，但内容没给

文档说 CLAUDE.md 是 "指向 spec repo 的 bootloader"，但没写内容。对新人来说，这是他的 AI 看到的 **第一个文件**，决定了整个 session 的质量。

### 建议的 CLAUDE.md 结构

```markdown
# {Project Name}

> {一句话描述}

Tech: TypeScript, Node.js, SQLite, Claude API
Stage: M2 开发中

## Spec 系统
本项目使用 spec-driven 开发。所有设计文档在 spec/ 子模块中。

**开始任何工作之前**：
1. `cd spec && git pull`
2. 读 spec/Meta.md 找到你需要的上下文
3. 读 spec/Regulation.md 了解硬约束

**⚠️ 规则**：
- 改代码前先确认 spec 是否已覆盖这个变更
- 如果 spec 没覆盖 → 先更新 spec（契约型走 PR）
- 如果 spec 已覆盖 → 按 spec 实现
- 实现完成后更新 Progress/

## Quick Reference
- Spec 根路由: spec/Meta.md
- 开发约束: spec/Regulation.md
- 最近进展: `ls spec/Progress/ | tail -5`
- 当前延期: spec/Todo.md
```

关键是：**CLAUDE.md 不只是给人看的，更是给 AI 看的。** AI 读到这个文件后，就知道在生成代码之前应该先去读 spec。

---

## 三、Progress 目录化 — 好主意，但上下文恢复变贵了

原来的单文件 Progress.md，AI 一次 `cat` 就能读到全部历史。现在变成目录，AI 要 `ls` 然后读 N 个文件。

### 问题

3-4 人团队，每天每人 2-3 个 session → 每天 6-12 个 Progress 文件。一周后 Progress/ 有 50+ 个文件。AI 的 "读最近 5 条" 可能跨越不同人的不同功能线，信噪比低。

### 建议：加一个 LATEST.md 摘要文件

```
Progress/
├── LATEST.md                    ← 自动生成/AI 维护，最近 48h 的摘要
├── 2026-02-17_1430_wayne_xxx.md
├── 2026-02-17_1545_alex_xxx.md
└── ...
```

LATEST.md 内容：

```markdown
# Recent Activity (auto-updated)

## Last 48 hours
- **Wayne**: Auth module complete (Feb 17 14:30), OAuth fix (Feb 17 16:20)
- **Alex**: API endpoint refactor (Feb 17 15:45)
- **Chris**: Dashboard UI first pass (Feb 18 09:10)

## Active branches
- feat/user-auth (Wayne) — ready for review
- feat/api-redesign (Alex) — in progress
- feat/dashboard (Chris) — in progress

## Blockers
- Dashboard depends on API redesign (Chris blocked by Alex)
```

`/end-session` skill 自动更新 LATEST.md。新 session 只需读这一个文件就够了，需要深入再去读具体的 Progress 文件。

---

## 四、三条递归规则没出现

文档在 CI 里检查了 150 行限制，但没有解释 **为什么**。新人看到 CI 报错 "file exceeds 150 lines" 会懵。

文档缺少这套系统的 **操作哲学**——三条递归规则：
1. Everything is a file
2. Too long → becomes a folder
3. Every folder gets a Meta.md

### 建议：在 Regulation.md 或单独的 SPEC_GUIDE.md 中加入

不需要长篇大论，3-5 行就够：

```markdown
## Spec 文件规范
- 每个文件 ≤ 150 行（AI 一次能完整消费的量）
- 超过 → 拆成文件夹，原文件内容分布到子文件中
- 每个文件夹必须有 Meta.md（Context Injection Guide + 文件清单）
- _INDEX_REPORT.md 追踪哪些文件超标
```

---

## 五、Submodule 是个摩擦点

Submodule 的操作繁琐是公认的。文档列了操作步骤，但实际使用中：
- 每个人都会忘 `git submodule update`
- `git pull` code repo 后 spec 指针没更新，看到的是旧 spec
- spec 改了但忘了在 code repo 里 `git add spec && git commit`

### 建议：用 git hook 自动化

```bash
# .githooks/post-checkout (code repo)
#!/bin/sh
git submodule update --remote --merge

# .githooks/pre-commit (code repo)
#!/bin/sh
# 自动检查 spec submodule 是否有 uncommitted changes
cd spec
if [ -n "$(git status --porcelain)" ]; then
  echo "⚠️  spec/ has uncommitted changes. Commit spec first."
  exit 1
fi
```

或者更激进：**不用 submodule，用 git subtree**。subtree 对使用者几乎透明——`git pull` 自动包含 spec 变更。代价是 spec 的独立 git history 变得不那么干净。

或者最简单的方案：**/start-session skill 里自动 pull spec**。把 submodule 的摩擦藏在自动化里。

---

## 六、缺少 "Spec 变更和 Code 变更的时序关系"

最常见的实际场景：

> 我在实现 issue #16，发现 spec 里的 Auth 流程设计有问题，需要改 spec 再改代码。

文档没有说这种情况怎么处理。两个 PR（spec PR + code PR）的时序是什么？能不能在同一个 session 里同时改？

### 建议明确这个 workflow

```
场景：实现过程中发现需要改 spec

1. 先在 spec repo 开 branch，修改契约型文档
2. 开 spec PR，标注 "blocks code-repo#16"
3. spec PR 获批合并后，再提 code PR
4. code PR 引用 spec PR："implements spec change from spec-repo#8"

场景：纯实现（spec 不需要改）

1. 直接开 code branch
2. 实现完成，开 code PR
3. 同时 push Progress（信号型，直接 push）
```

这个时序关系是新人最容易搞混的地方，必须明确写出来。

---

## 七、/start-session 和 /end-session 的内容应该更具体

文档说 "封装为 skill"，但 skill 的实际行为没定义。这两个 skill 是整个系统的 **用户界面**——团队成员日常接触最多的入口。

### /start-session 应该做的事

```
输入：issue 编号（可选）
输出：

1. Auto: cd spec && git pull
2. Auto: 读 Progress/LATEST.md → 输出最近动态摘要
3. Auto: 读 Todo.md → 输出与我相关的待办
4. If issue 提供了:
   → 读 issue description
   → 从 issue 的 Spec Context 字段加载 spec
   → 输出："你要做 #16，我已加载 Auth 和 API 相关 spec，Regulation 约束如下：..."
5. If issue 没提供:
   → 读 Meta.md → 输出 Context Injection Guide → 问 "你今天要做什么？"
```

### /end-session 应该做的事

```
交互式引导：
1. "本次 session 完成了什么？" → 生成 What happened
2. Auto: git diff --stat → 生成 Files changed
3. "做了什么决策？（如无可跳过）" → 生成 Decisions made
4. "下一步是什么？有什么被推迟了？" → 生成 Next up，同步到 Todo.md
5. Auto: 生成 Progress 文件，commit & push
6. Auto: 更新 LATEST.md
7. If 改了契约型文档 → 提醒 "你改了 Architecture/Auth.md，需要开 spec PR"
```

---

## 八、小改进

### 8.1 PR 模板

Code PR 和 Spec PR 应该有不同的模板。

**Code PR 模板**应包含：
- Related issue: #xx
- Spec files referenced: (列出读了哪些 spec)
- Spec changes needed: Yes/No（如果 Yes → link to spec PR）

**Spec PR 模板**应包含：
- What changed and why
- Files added/modified/deleted
- Context Injection Guide still accurate? Yes/No
- All files ≤ 150 lines? Yes/No

### 8.2 分支命名加 issue 号

`feat/16-oauth-callback-fix` 而不是 `fix/login-bug`

让每个分支和 issue 可追溯。

### 8.3 Regulation 中加 "Spec-first" 规则

```markdown
## Spec-Code Sync
- 不允许实现 spec 中未描述的功能
- 如果实现中发现 spec 有误 → 先改 spec（PR），再改代码
- 每次 code PR 必须引用相关 spec 文件
```

这条规则把 "spec-driven" 从理念变成可检查的硬约束。

---

## 总结：核心缺失 vs 细节优化

### 核心缺失（没有这些，新人还是不知道怎么开始）

1. **Issue → Spec 的映射机制**（issue 模板里的 Spec Context 字段）
2. **CLAUDE.md 的实际内容**（AI 的 bootloader）
3. **三条递归规则**（为什么 150 行、怎么拆分、Meta.md 是什么）
4. **Spec 变更 vs Code 变更的时序关系**

### 有了会更好（降低摩擦、提高效率）

5. Progress/LATEST.md 摘要文件
6. /start-session 和 /end-session 的具体行为定义
7. Git hook 自动化 submodule 操作
8. 分开的 Code PR / Spec PR 模板
9. 分支命名包含 issue 号
