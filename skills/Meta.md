# Skills — 知识提炼与应用

三条 pipeline：**调研**（从需求到模块）、**提炼**（从源码到模块）、**应用**（从模块到项目）。

## 文件索引

### 端到端（Cowork skill）

| Skill | 做什么 | 输入 → 输出 |
|-------|--------|-------------|
| [research/](research/SKILL.md) | 从需求出发，调研 + 提取 + 打包 | 需求描述 → output/{module}/ 可 apply 的知识模块 |

### 原子操作（Prism repo skill）

| Skill | 做什么 | 输入 → 输出 |
|-------|--------|-------------|
| [scan.md](scan.md) | 扫描代码库，推荐提取主题 | incoming/{repo} → 主题推荐列表 |
| [extract.md](extract.md) | 深入读源码，产出原始分析 | incoming/{repo} + topic → workspace/{analysis}.md |
| [distill.md](distill.md) | 去项目化，提炼为知识模块 | workspace/{analysis}.md → output/{module}/ 三件套 |
| [validate.md](validate.md) | 检查产出是否符合格式规范 | output/{module}/ → PASS / NEEDS FIXES |
| [apply.md](apply.md) | 把知识模块应用到目标项目 | output/{module}/ + target project → 更新后的项目 spec |

## Pipeline

```
调研：需求 → research（内部串联 scan → extract → distill → validate）
提炼：scan → extract → distill → validate（手动串行）
应用：validate → apply（模块必须先通过验证）
```
