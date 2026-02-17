# 代码质量维度框架 (Code Quality Dimension Framework) v0.1

> **设计原则**: 每个维度必须满足三个条件：
> 
> 1. **可评估** - 能对开源项目打分（1-5）
> 2. **可提取** - 能从优秀实现中提取 pattern
> 3. **可转化** - 能变成 coding agent 可用的 prompt/rule

---

## 🏗️ Level 1: 项目基础设施 (Project Infrastructure)

### 1.1 项目结构 (Project Structure)

**评估维度**:

- 目录组织是否清晰、可预测
- 关注点分离是否明确
- 命名约定是否一致

**常见 Patterns**:

- Monorepo vs Polyrepo
- Feature-based vs Layer-based 目录结构
- src/, lib/, pkg/ 等约定

**Prompt 转化示例**:

```markdown
# Project Structure
- Use feature-based directory structure: src/features/{feature}/
- Each feature contains: components/, hooks/, utils/, types.ts, index.ts
- Shared code goes in src/shared/
- No circular dependencies between features
```

---

### 1.2 依赖管理 (Dependency Management)

**评估维度**:

- 依赖版本锁定策略
- 依赖更新频率/自动化程度
- 依赖审计（安全漏洞）

**常见 Patterns**:

- Lockfile 策略 (package-lock.json, pnpm-lock.yaml)
- Renovate/Dependabot 配置
- 依赖分组（prod vs dev vs peer）

**Prompt 转化示例**:

```markdown
# Dependency Management
- Use pnpm with strict lockfile
- Group dependencies: runtime, dev, build, test
- Pin exact versions for critical deps, use ^ for others
- Run `pnpm audit` before releases
```

---

### 1.3 构建系统 (Build System)

**评估维度**:

- 构建速度/增量构建支持
- 构建配置的可维护性
- 多环境构建支持

**常见 Patterns**:

- Turborepo/Nx 配置
- esbuild/swc/vite 选择
- 环境变量管理

---

### 1.4 环境配置 (Environment Configuration)

**评估维度**:

- 配置与代码分离程度
- 多环境支持
- Secrets 管理

**常见 Patterns**:

- .env 文件层级 (.env.local > .env.development > .env)
- 12-factor app 原则
- 配置验证 (zod schema)

---

## 📝 Level 2: 代码规范 (Code Conventions)

### 2.1 代码风格 (Code Style)

**评估维度**:

- 自动化格式化程度
- 风格一致性
- Linter 规则完整度

**常见 Patterns**:

- ESLint + Prettier 配置
- 命名约定 (camelCase, PascalCase, SCREAMING_SNAKE)
- 文件命名约定

**Prompt 转化示例**:

```markdown
# Code Style
- Use camelCase for variables/functions, PascalCase for types/classes
- File names: kebab-case for general files, PascalCase for components
- Max line length: 100 characters
- Use trailing commas in multi-line
- Prefer const over let, never use var
```

---

### 2.2 类型系统 (Type System)

**评估维度**:

- 类型覆盖率
- 类型严格程度 (strict mode)
- 类型复用/组织

**常见 Patterns**:

- Zod schema → TypeScript 类型
- 全局类型 vs 模块类型
- Generic 使用模式

**Prompt 转化示例**:

```markdown
# Type System
- Enable TypeScript strict mode
- Define domain types in src/types/domain/
- Use Zod for runtime validation, infer types from schemas
- Prefer interface for public API, type for internal/union types
- No `any` except in type assertions with comment explaining why
```

---

### 2.3 错误处理 (Error Handling)

**评估维度**:

- 错误类型层次结构
- 错误传播策略
- 用户友好的错误消息

**常见 Patterns**:

- Custom Error classes with error codes
- Result/Either pattern
- Error boundaries (React)
- Retry 策略

**Prompt 转化示例**:

```markdown
# Error Handling
- Define custom error classes extending BaseError with code, message, cause
- Use Result<T, E> pattern for operations that can fail expectedly
- Throw exceptions only for unexpected/programmer errors
- All errors must have: machine-readable code, human-readable message
- Wrap external API errors in domain-specific errors
```

---

### 2.4 日志与可观测性 (Logging & Observability)

**评估维度**:

- 结构化日志
- 日志级别使用
- Trace/Span 支持

**常见 Patterns**:

- Structured JSON logging
- Request ID propagation
- Log levels: debug, info, warn, error

**Prompt 转化示例**:

```markdown
# Logging
- Use structured logging with JSON format
- Always include: timestamp, level, message, requestId, context
- Log levels: DEBUG for dev, INFO for business events, WARN for recoverable issues, ERROR for failures
- Never log sensitive data (passwords, tokens, PII)
- Use child loggers with context: logger.child({ userId, requestId })
```

---

## 🏛️ Level 3: 架构设计 (Architecture)

### 3.1 模块边界 (Module Boundaries)

**评估维度**:

- 模块间依赖清晰度
- 循环依赖情况
- Public API 明确性

**常见 Patterns**:

- Barrel exports (index.ts)
- Dependency injection
- 内部 vs 外部 API 区分

---

### 3.2 API 设计 (API Design)

**评估维度**:

- 一致性
- 版本策略
- 文档完整度

**常见 Patterns**:

- RESTful conventions
- GraphQL schema design
- OpenAPI/Swagger 规范

**Prompt 转化示例**:

```markdown
# API Design
- Use RESTful conventions: GET for read, POST for create, PUT for full update, PATCH for partial
- Response format: { data: T, meta?: { pagination }, error?: { code, message } }
- Use plural nouns for resources: /users, /orders
- Version in URL: /api/v1/
- Always return consistent error format with HTTP status codes
```

---

### 3.3 数据模型 (Data Modeling)

**评估维度**:

- Schema 定义清晰度
- 数据验证策略
- Migration 策略

**常见 Patterns**:

- Schema-first design
- Soft delete vs hard delete
- Audit fields (createdAt, updatedAt, createdBy)

---

### 3.4 状态管理 (State Management)

**评估维度**:

- 状态范围划分
- 状态更新可预测性
- 持久化策略

**常见 Patterns**:

- Local vs Global state 边界
- Server state vs Client state
- Optimistic updates

---

## ✅ Level 4: 可靠性 (Reliability)

### 4.1 测试策略 (Testing Strategy)

**评估维度**:

- 测试金字塔比例
- 测试覆盖率
- 测试可维护性

**常见 Patterns**:

- Unit / Integration / E2E 分层
- Test fixtures 组织
- Mock 策略

**Prompt 转化示例**:

```markdown
# Testing Strategy
- Test pyramid: 70% unit, 20% integration, 10% e2e
- Unit tests: test pure functions and isolated logic
- Integration tests: test API endpoints and database operations
- E2E tests: critical user flows only
- Use factories for test data, not fixtures
- Mock external services, never mock internal modules
- Test file naming: {name}.test.ts colocated with source
```

---

### 4.2 输入验证 (Input Validation)

**评估维度**:

- 验证层次（API层、业务层、数据层）
- 验证错误的用户友好度
- 验证规则复用

**常见 Patterns**:

- Zod/Joi/Yup schema
- 验证在边界进行
- 类型收窄

---

### 4.3 容错与恢复 (Fault Tolerance)

**评估维度**:

- 重试策略
- 降级策略
- 超时处理

**常见 Patterns**:

- Exponential backoff
- Circuit breaker
- Graceful degradation

---

## 🚀 Level 5: 运维 (Operations)

### 5.1 CI/CD Pipeline

**评估维度**:

- Pipeline 完整性
- 构建速度
- 部署频率

**常见 Patterns**:

- GitHub Actions / GitLab CI 配置
- 并行化策略
- Cache 策略

**Prompt 转化示例**:

```markdown
# CI/CD
- GitHub Actions workflow in .github/workflows/
- On PR: lint, typecheck, test (parallelized)
- On merge to main: build, deploy to staging
- On release tag: deploy to production
- Cache node_modules and build artifacts
- Fail fast: run lint before tests
```

---

### 5.2 部署策略 (Deployment)

**评估维度**:

- 零停机部署
- 回滚能力
- 环境一致性

**常见 Patterns**:

- Blue-green deployment
- Canary releases
- Feature flags

---

### 5.3 安全实践 (Security)

**评估维度**:

- 依赖漏洞扫描
- Secrets 管理
- 认证/授权实现

**常见 Patterns**:

- OWASP 最佳实践
- JWT/Session 策略
- RBAC/ABAC

---

## 📚 Level 6: 开发体验 (Developer Experience)

### 6.1 文档 (Documentation)

**评估维度**:

- README 完整度
- API 文档
- Architecture Decision Records (ADR)

**常见 Patterns**:

- README 模板
- Docusaurus/VitePress 文档站
- Inline JSDoc/TSDoc

---

### 6.2 本地开发 (Local Development)

**评估维度**:

- 首次设置体验 (time to first run)
- 热重载支持
- 调试体验

**常见 Patterns**:

- Docker Compose for deps
- Make/Task 脚本
- VS Code launch.json

---

### 6.3 贡献指南 (Contributing)

**评估维度**:

- PR 模板
- Commit 约定
- Code review 流程

**常见 Patterns**:

- Conventional commits
- PR checklist
- CODEOWNERS

---

## 🔗 Level 7: 集成模式 (Integration Patterns)

### 7.1 外部服务集成 (External Service Integration)

**评估维度**:

- SDK 封装质量
- 错误处理
- 重试/超时配置

**常见 Patterns**:

- Adapter pattern
- 统一的 HTTP client 配置
- Rate limiting 处理

**Prompt 转化示例**:

```markdown
# External Service Integration
- Wrap all external SDKs in adapter classes
- Adapter interface: domain-specific, SDK implementation: infrastructure
- All external calls must have: timeout (30s default), retry (3x with backoff), error mapping
- Log all external requests with requestId, duration, status
- Use circuit breaker for unreliable services
```

---

### 7.2 数据库访问 (Database Access)

**评估维度**:

- ORM/Query builder 使用
- 连接池管理
- Migration 流程

**常见 Patterns**:

- Repository pattern
- Prisma/Drizzle 配置
- Transaction handling

---

### 7.3 消息队列 (Message Queue)

**评估维度**:

- 消息格式标准化
- 幂等性处理
- Dead letter 处理

---

## 📊 评估矩阵模板

| 维度 | 权重 | 评分 (1-5) | 加权分 | 提取 Priority |
| --- | --- | --- | --- | --- |
| 项目结构 | 0.8 |  |  |  |
| 依赖管理 | 0.6 |  |  |  |
| 构建系统 | 0.6 |  |  |  |
| 环境配置 | 0.7 |  |  |  |
| 代码风格 | 0.7 |  |  |  |
| 类型系统 | 0.9 |  |  |  |
| 错误处理 | 1.0 |  |  |  |
| 日志 | 0.7 |  |  |  |
| 模块边界 | 0.8 |  |  |  |
| API 设计 | 0.9 |  |  |  |
| 数据模型 | 0.8 |  |  |  |
| 状态管理 | 0.7 |  |  |  |
| 测试策略 | 1.0 |  |  |  |
| 输入验证 | 0.8 |  |  |  |
| 容错恢复 | 0.7 |  |  |  |
| CI/CD | 0.8 |  |  |  |
| 部署策略 | 0.6 |  |  |  |
| 安全实践 | 0.9 |  |  |  |
| 文档 | 0.7 |  |  |  |
| 本地开发 | 0.6 |  |  |  |
| 贡献指南 | 0.5 |  |  |  |
| 外部集成 | 0.8 |  |  |  |
| 数据库访问 | 0.8 |  |  |  |

**权重说明**:

- 1.0 = 核心维度，几乎所有项目都需要
- 0.8 = 重要维度，大多数项目需要
- 0.6 = 常见维度，多数项目会用到
- 0.5 = 可选维度，特定类型项目需要

---

## 🎯 使用流程

### Step 1: 分析开源项目

```
1. Clone 目标仓库
2. 对每个维度打分 (1-5)
3. 标记 "值得提取" 的维度 (评分 >= 4)
4. 记录具体实现位置
```

### Step 2: 提取 Best Practices

```
对于每个高分维度:
1. 找到具体实现代码/配置
2. 理解设计决策和权衡
3. 抽象成 Pattern 描述
4. 转化为 Prompt 格式 (简洁、可执行)
```

### Step 3: 构建 Prompt 库

```
prompts/
├── infrastructure/
│   ├── project-structure-nextjs.md
│   ├── project-structure-monorepo.md
│   └── dependency-management-pnpm.md
├── conventions/
│   ├── error-handling-result-pattern.md
│   ├── logging-structured-json.md
│   └── typescript-strict.md
├── architecture/
│   ├── api-design-restful.md
│   └── state-management-zustand.md
├── reliability/
│   ├── testing-vitest-react.md
│   └── validation-zod.md
└── operations/
    ├── ci-cd-github-actions.md
    └── deployment-vercel.md
```

### Step 4: 项目启动时组装

```
根据新项目需求，选择并组合 prompts:

new-project/
├── CLAUDE.md          # 组合多个 prompt 模块
├── .cursor/rules/     # Cursor 特定规则
├── ai-docs/           # 详细上下文文档
│   ├── architecture.md
│   ├── conventions.md
│   └── integrations.md
└── ...
```

---

## 🔄 维度演进

这个框架应该随着使用不断演进：

1. **新增维度**: 发现新的重要关注点时添加
2. **细化维度**: 某个维度过于宽泛时拆分
3. **调整权重**: 根据实际项目反馈调整
4. **丰富 Patterns**: 持续从优秀项目中提取新 pattern
5. **优化 Prompts**: 根据 agent 实际表现调整 prompt 格式