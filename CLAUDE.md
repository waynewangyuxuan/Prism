# Prism — AI Bootloader

> 这是 CLAUDE.md — AI 的启动指令（ABI）。内容路由请看 [Meta.md](Meta.md)。

## 你在哪

这是 **Prism**，一个知识提炼工厂。输入是开源项目源码，输出是标准化知识模块。

## 规则

1. **三条递归规则**：一切皆文件 → 太长变 folder → 每个 folder 有 Meta.md
2. **150 行限制**：任何单个文件尽量不超过 150 行，超了就拆
3. **知识模块三件套**：KNOWLEDGE.md + EVIDENCE.md + INTEGRATION_GUIDE.md
4. **去项目化**：distill 阶段必须去掉项目特定的类名/函数名，提炼为通用 pattern

## 工作流

```
/scan   → /extract → /distill → /validate
```

应用到目标项目：

```
/apply  output/{module}/ --target {project-path}
```

端到端调研（在 Cowork 中使用）：

```
/research  "需求描述" → 自动完成 scan→extract→distill→validate
```

Skill 定义在 [skills/Meta.md](skills/Meta.md)。

## 目录约定

- `incoming/` — clone 目标（.gitignored，不入库）
- `workspace/` — 中间产物（.gitignored，可重建）
- `output/` — 知识模块（核心资产，入库）
- `skills/` — 工作流 skill 定义
- `reference/` — 方法论文档
- `examples/` — 真实项目 spec 示例

## 导航入口

→ [Meta.md](Meta.md)（完整内容路由）
