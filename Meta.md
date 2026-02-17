# Prism — 知识提炼工厂

> 从优秀开源项目中提炼软件工程 practice，产出标准化知识模块。

## 导航

| 目录 | 是什么 | 什么时候读 |
|------|--------|-----------|
| [skills/](skills/Meta.md) | 提炼工作流定义（scan → extract → distill → validate） | 要执行提炼时 |
| [output/](output/Meta.md) | 已产出的知识模块（核心资产） | 要查阅或集成知识时 |
| [reference/](reference/Meta.md) | 方法论文档（Context OS、协作方案、提取框架） | 需要理解"为什么这样做"时 |
| [examples/](examples/Meta.md) | 真实项目 spec 示例 | 需要参考具体案例时 |
| [incoming/](incoming/) | clone 的目标项目（.gitignored） | 执行 /scan 或 /extract 时 |
| [workspace/](workspace/) | 提炼中间产物（.gitignored，可重建） | 执行 /distill 时 |

## 工作流概览

```
incoming/{repo}  →  /scan   →  推荐提取主题
                 →  /extract →  workspace/{analysis}.md
                 →  /distill →  output/{module}/（三件套）
                 →  /validate → PASS / NEEDS FIXES
```

## 知识模块三件套

每个 output 模块包含：KNOWLEDGE.md（知识本体）+ EVIDENCE.md（来源证据）+ INTEGRATION_GUIDE.md（集成指南）。

详细规范 → [reference/knowledge-extraction/05-integration-skill-spec.md](reference/knowledge-extraction/05-integration-skill-spec.md)
