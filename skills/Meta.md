# Skills — 知识提炼与应用

两条 pipeline：**提炼**（从源码到知识模块）和**应用**（从知识模块到目标项目）。

## 文件索引

| Skill | 做什么 | 输入 → 输出 |
|-------|--------|-------------|
| [scan.md](scan.md) | 扫描代码库，推荐提取主题 | incoming/{repo} → 主题推荐列表 |
| [extract.md](extract.md) | 深入读源码，产出原始分析 | incoming/{repo} + topic → workspace/{analysis}.md |
| [distill.md](distill.md) | 去项目化，提炼为知识模块 | workspace/{analysis}.md → output/{module}/ 三件套 |
| [validate.md](validate.md) | 检查产出是否符合格式规范 | output/{module}/ → PASS / NEEDS FIXES |
| [apply.md](apply.md) | 把知识模块应用到目标项目 | output/{module}/ + target project → 更新后的项目 spec |

## Pipeline

```
提炼：scan → extract → distill → validate（串行）
应用：validate → apply（模块必须先通过验证）
```
