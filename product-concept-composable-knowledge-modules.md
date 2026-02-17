# 产品概念：可组合的软件知识模块

## 一句话

**从顶级开源项目中提炼出来的架构/设计/业务知识，打包成可组合的 context 模块。用户选取模块、系统合成项目上下文、AI 直接开发。**

这不是又一个代码库或模板市场——代码可以生成，但指导生成的*知识*才是稀缺品。


---

## 核心比喻

| 传统模式 | 我们的模式 |
|---------|-----------|
| npm install express | 选取"RESTful API 设计模块"（包含路由、中间件、错误处理的最佳实践 context） |
| 从 GitHub 找模板 copy | 选取"支付系统业务逻辑模块"（包含支付流程建模、幂等设计、对账策略的 context） |
| 读完 12 Factor App 再写 | 选取"云原生应用架构模块"（把 12 Factor 变成可执行的具体指导） |

**传统模式给你代码片段，我们给你"生成高质量代码"的知识。**


---

## 核心概念

### Knowledge Module（知识模块）

一个知识模块是一个**自包含的、prompt-ready 的上下文包**，包含 AI 在实现系统某个方面时所需的全部指导。

每个模块包含四层内容：

```
┌─────────────────────────────────────┐
│  ① 设计哲学 (Philosophy)             │
│  "我们相信什么"                       │
│  例: "错误是值，不是异常"              │
├─────────────────────────────────────┤
│  ② 具体原则 (Principles)             │
│  "遇到 X 情况，倾向 Y 做法"           │
│  例: "每个错误都应该包含足够的上下文     │
│      让调用者知道哪里出了错"            │
├─────────────────────────────────────┤
│  ③ 参考模式 (Patterns)               │
│  "这是具体怎么做的"                   │
│  例: 代码示例、目录结构、API 签名       │
├─────────────────────────────────────┤
│  ④ 约束清单 (Constraints)            │
│  "绝对不要做什么"                     │
│  例: "不要用 panic 处理业务错误"        │
└─────────────────────────────────────┘
```

**关键设计决策：** 模块的最终形态就是一段精心编写的 prompt/context 文本。上面的四层是生产这段文本的结构，但用户拿到手的就是一个可以直接注入给 AI 的上下文块。

### Module Interface（模块接口）

模块不是孤岛——它们需要组合。每个模块声明：

```yaml
module:
  id: "go-style-error-handling"
  name: "Go 风格错误处理"
  category: "error-handling"  # 功能分类

  # 这个模块提供什么
  provides:
    - capability: "error-handling-strategy"
    - capability: "error-type-design"

  # 这个模块需要什么（由其他模块提供）
  requires:
    - capability: "type-system"  # 需要知道目标语言的类型系统
    - capability: "logging-strategy"  # 错误处理和日志有耦合

  # 兼容性
  compatible_with:
    languages: ["go", "rust", "typescript"]
    paradigms: ["imperative", "functional-light"]

  # 与哪些模块有冲突
  conflicts:
    - "exception-based-error-handling"  # 不能同时用两种错误处理风格
```

### Composition（组合）

组合是把多个模块合成一份连贯项目上下文的过程。这不是简单拼接——需要：

1. **冲突检测**：两个模块是否有矛盾的指导
2. **依赖补全**：模块 A 需要的 capability，是否有模块 B 提供
3. **上下文连贯化**：确保合成后的文档读起来是一个整体，不是碎片拼贴
4. **优先级仲裁**：当原则冲突时，哪个优先（用户可配置）


---

## 模块分类体系

```
knowledge-modules/
│
├── 🏗 architecture/           # 系统架构层
│   ├── monolith-modular        # 模块化单体
│   ├── microservices            # 微服务
│   ├── event-driven             # 事件驱动
│   ├── hexagonal                # 六边形架构
│   └── serverless               # 无服务器
│
├── 🔌 api-design/              # API 设计层
│   ├── restful-pragmatic        # 务实的 RESTful
│   ├── graphql-relay-style      # Relay 风格 GraphQL
│   ├── grpc-service-mesh        # gRPC + 服务网格
│   └── api-versioning           # API 版本化策略
│
├── 💾 data-modeling/            # 数据建模层
│   ├── relational-normalized    # 关系型范式化
│   ├── document-oriented        # 文档型
│   ├── event-sourcing           # 事件溯源
│   └── cqrs                     # 命令查询分离
│
├── 🔐 auth-and-security/       # 认证与安全层
│   ├── jwt-stateless            # JWT 无状态认证
│   ├── session-based            # 会话认证
│   ├── oauth2-provider          # OAuth2 提供者
│   └── rbac                     # 基于角色的访问控制
│
├── 🖥 frontend/                 # 前端层
│   ├── react-hooks-patterns     # React Hooks 模式
│   ├── state-management-zustand # 轻量状态管理
│   ├── state-management-redux   # Redux 全家桶
│   ├── component-design-system  # 设计系统
│   └── a11y-first               # 无障碍优先
│
├── 🔄 data-flow/               # 数据流动层
│   ├── middleware-pipeline      # 中间件管道
│   ├── pub-sub                  # 发布订阅
│   ├── saga-orchestration       # Saga 编排
│   └── stream-processing        # 流处理
│
├── 🧪 testing/                  # 测试策略层
│   ├── testing-trophy           # Testing Trophy 模式
│   ├── contract-testing         # 契约测试
│   ├── property-based           # 属性测试
│   └── snapshot-testing         # 快照测试
│
├── 📊 observability/            # 可观测性层
│   ├── structured-logging       # 结构化日志
│   ├── distributed-tracing      # 分布式追踪
│   ├── metrics-red-use          # RED/USE 指标
│   └── alerting-strategy        # 告警策略
│
├── 💰 business-logic/           # 业务逻辑层
│   ├── payment-processing       # 支付处理
│   ├── subscription-billing     # 订阅计费
│   ├── inventory-management     # 库存管理
│   ├── notification-system      # 通知系统
│   └── multi-tenancy            # 多租户
│
├── ⚙️ error-handling/           # 错误处理层
│   ├── result-type-pattern      # Result 类型模式
│   ├── exception-hierarchy      # 异常层次结构
│   └── retry-circuit-breaker    # 重试与熔断
│
└── 🚀 evolution/                # 演进策略层
    ├── database-migration       # 数据库迁移
    ├── feature-flags            # 功能开关
    ├── blue-green-deploy        # 蓝绿部署
    └── api-deprecation          # API 废弃策略
```


---

## 用户使用流程

### 场景：从零搭建一个 SaaS 应用

```
用户: "我要做一个 SaaS 项目管理工具，技术栈 Next.js + PostgreSQL"

→ 系统推荐模块组合:
  ✅ architecture/hexagonal
  ✅ api-design/restful-pragmatic
  ✅ data-modeling/relational-normalized
  ✅ auth-and-security/jwt-stateless + rbac
  ✅ frontend/react-hooks-patterns + state-management-zustand
  ✅ data-flow/middleware-pipeline
  ✅ testing/testing-trophy
  ✅ observability/structured-logging
  ✅ business-logic/subscription-billing + multi-tenancy
  ✅ error-handling/result-type-pattern
  ✅ evolution/database-migration + feature-flags

→ 用户可以:
  - 替换某些模块 (用 redux 替代 zustand)
  - 移除不需要的 (暂时不需要 multi-tenancy)
  - 添加未推荐的 (加上 a11y-first)
  - 调整优先级 (当模块间有张力时，偏向哪一方)

→ 系统合成:
  一份连贯的项目上下文文档，覆盖:
  - 整体架构
  - 目录结构约定
  - 核心类型和接口定义
  - API 设计规范
  - 数据模型指导
  - 错误处理策略
  - 测试策略
  - 部署策略
  ...全部以 AI 可执行的 prompt/context 形式呈现

→ AI 开发:
  基于合成的上下文，AI 生成:
  - 项目脚手架
  - 核心模块的初始实现
  - API 定义
  - 数据库 schema
  - 测试框架搭建
  - CI/CD 配置
  ...所有生成的代码都遵循选定模块的原则和模式
```

### 场景：给现有项目加新能力

```
用户: "我的项目需要加支付功能"

→ 系统分析现有项目 context，推荐:
  ✅ business-logic/payment-processing
  (自动检测到项目已有 error-handling/result-type-pattern，确认兼容)

→ 合成增量 context:
  只包含支付相关的新增指导，与已有架构对齐

→ AI 开发:
  在已有项目中添加支付模块，代码风格和架构与现有代码一致
```


---

## 单个模块的完整示例

### 模块：`structured-logging`（结构化日志）

**元信息：**
```yaml
module:
  id: structured-logging
  name: "结构化日志"
  version: "1.0"
  source_projects:
    - "Kubernetes（klog + 结构化迁移）"
    - "Uber Zap"
    - "Go 标准库 slog"
  category: observability
  provides:
    - capability: logging-strategy
  requires:
    - capability: error-handling-strategy  # 日志和错误处理关联紧密
  compatible_with:
    languages: ["go", "typescript", "python", "rust", "java"]
  conflicts:
    - "printf-style-logging"
```

**Prompt 形态（AI 实际接收的内容）：**

```markdown
## 日志系统设计指导

### 核心理念
日志是给机器读的数据，不是给人看的文字。每条日志是一个结构化事件，
包含固定的字段集合，可以被搜索、聚合和告警。

### 原则

1. **结构化优先**：所有日志输出为 JSON 格式的结构化字段，
   而非拼接的字符串。不要 `log("user " + userId + " logged in")`，
   要 `log.Info("user logged in", "userId", userId)`。

2. **上下文传播**：通过 context 或 logger 实例携带请求级别的信息
   （request_id, user_id, trace_id），避免在每个日志调用中重复传递。

3. **级别有语义**：
   - ERROR: 需要人介入处理的问题
   - WARN: 异常但系统可以自动处理
   - INFO: 业务关键事件（用户操作、状态转换）
   - DEBUG: 开发调试信息，生产环境默认关闭

4. **不记录敏感数据**：密码、token、信用卡号绝不出现在日志中。
   需要关联时记录脱敏后的标识符。

5. **高性能路径零分配**：在 hot path 中，使用预分配的 logger
   和零分配的编码方式。如果某条日志在关闭的级别下，不应产生
   任何格式化开销。

### 模式

目录结构：
  pkg/log/         - 封装日志库，提供统一接口
  pkg/log/logger.go  - Logger 接口定义
  pkg/log/context.go - 从 context 提取/注入 logger

Logger 接口设计：
  - 提供 Info/Warn/Error/Debug 方法
  - 支持 With(key, value) 创建子 logger
  - 支持 WithContext(ctx) 从请求上下文获取 logger

中间件集成：
  - HTTP/gRPC 入口处创建带 request_id 的 logger
  - 注入到 context 中，后续代码通过 context 获取
  - 请求结束时自动记录 duration、status_code

### 约束

- 禁止：在生产代码中使用 fmt.Println / console.log 记录信息
- 禁止：在日志消息中拼接字符串（用结构化字段）
- 禁止：在循环内部记录 INFO 级别日志（防日志洪水）
- 禁止：记录完整的请求/响应体（用摘要或采样）
```

上面这段 prompt 形态的文本就是模块的**核心交付物**。它是从 Kubernetes 的 klog 迁移经验、Uber Zap 的性能设计、Go slog 的 API 设计中提炼出来的——但用户不需要去读这些项目，AI 也不需要。知识已经被蒸馏成了可执行的指导。


---

## 合成引擎的设计思路

当用户选了 N 个模块，合成引擎需要做：

### Step 1: 兼容性检查
```
输入: [module-A, module-B, module-C, ...]
检查:
  - 是否有 conflicts 冲突
  - 每个 requires 是否被某个模块的 provides 覆盖
  - 是否有未满足的依赖
输出: 通过 / 冲突报告 / 缺失依赖建议
```

### Step 2: 排序与组织
```
输入: 通过兼容性检查的模块列表
排序逻辑:
  1. architecture 层最先（定全局基调）
  2. data-modeling 层次之（定数据结构）
  3. api-design 层跟随（定接口契约）
  4. 其他层按依赖关系排列
  5. evolution 层最后（定演进策略）
输出: 有序的模块列表
```

### Step 3: 连贯化合成
```
输入: 有序模块列表 + 用户的项目描述
合成:
  - 用一段总述串联所有模块的核心理念
  - 生成统一的目录结构（融合各模块的目录约定）
  - 处理模块间的交叉引用（日志模块引用错误处理模块的错误类型等）
  - 用项目的具体技术栈替换模块中的通用描述
输出: 一份完整的、连贯的项目上下文文档
```

### Step 4: 项目上下文文档结构
```markdown
# 项目上下文：[项目名]

## 技术栈
[用户选择的具体技术]

## 整体架构
[architecture 模块内容，适配到具体技术栈]

## 目录结构
[综合所有模块的目录约定]

## 数据模型指导
[data-modeling 模块]

## API 设计规范
[api-design 模块]

## [其他模块...]

## 跨模块约定
[模块间的交互规则，如"错误处理与日志的协作方式"]

## 全局约束
[所有模块的约束汇总]
```

这份文档就是丢给 AI 的 system prompt 或 project context。


---

## 与提取框架的关系

提取框架（`software-knowledge-extraction-framework.md`）定义了**怎么从开源项目中挖出知识**。本文档定义了**怎么把知识打包成产品**。二者的关系是：

```
开源项目 →[提取框架]→ 结构化规则 →[产品化]→ 知识模块 →[合成引擎]→ 项目上下文 → AI 开发
```

提取框架的六个根本问题（Q1-Q6）对应到模块分类上：

| 根本问题 | 主要对应的模块分类 |
|---------|-----------------|
| Q1 核心概念 | data-modeling, business-logic |
| Q2 边界 | architecture, api-design |
| Q3 流动 | data-flow, api-design |
| Q4 独立变化 | architecture, frontend |
| Q5 一致性 | error-handling, auth-and-security, testing |
| Q6 演进 | evolution |


---

## 产品形态想象

### 界面体验

```
┌─────────────────────────────────────────────────────────┐
│  🧱 Project Builder                                     │
│                                                         │
│  项目: SaaS 项目管理工具                                  │
│  技术栈: Next.js 15 + PostgreSQL + Tailwind              │
│                                                         │
│  ┌─── 已选模块 ───────────────────────────────────────┐  │
│  │                                                     │  │
│  │  🏗 六边形架构          🔌 RESTful API (务实派)      │  │
│  │  💾 关系型范式化         🔐 JWT + RBAC              │  │
│  │  🖥 React Hooks 模式    📊 结构化日志               │  │
│  │  💰 订阅计费             ⚙️ Result 类型错误处理      │  │
│  │  🧪 Testing Trophy      🚀 数据库迁移 + Feature Flag │  │
│  │                                                     │  │
│  │  ⚠️ 建议添加: 状态管理 (检测到前端模块缺少此依赖)     │  │
│  │  ➕ Zustand (推荐)  |  Redux  |  Jotai              │  │
│  │                                                     │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                         │
│  [预览合成文档]     [导出项目上下文]     [开始 AI 开发]    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### MVP 路线

1. **Phase 0 — 手工打造 3-5 个高质量模块**，覆盖一个常见技术栈（如 Go + PostgreSQL + React），验证"AI 用这些模块生成的代码质量是否显著高于无模块引导"
2. **Phase 1 — 构建提取流水线**，半自动化地从更多项目中提取模块
3. **Phase 2 — 构建合成引擎**，实现模块的自动兼容性检查和连贯化合成
4. **Phase 3 — 开放社区贡献**，允许用户提交和审核模块


---

## 核心假设与风险

| 假设 | 验证方式 | 风险 |
|------|---------|------|
| 来自顶级项目的知识确实能提升 AI 生成质量 | A/B 对比测试（有模块 vs 无模块） | 可能 AI 已经内化了这些知识，模块的增量价值不大 |
| 模块之间可以有意义地组合 | 尝试组合 3-5 个模块生成项目，评估连贯性 | 模块间的交互可能比预想的复杂，合成质量下降 |
| 用户愿意在"选模块"上花时间 | 用户调研 + 观察 MVP 使用数据 | 用户可能只想说"帮我做一个 X"，不想选模块 |
| 模块可以跨技术栈适配 | 同一个模块在不同语言下测试 | 某些知识强绑定语言特性，无法迁移 |
