# Skills — 提炼工作流

知识提炼的四步 pipeline，每个 skill 定义一个阶段的输入、输出和执行规则。

## 文件索引

| Skill | 做什么 | 输入 → 输出 |
|-------|--------|-------------|
| [scan.md](scan.md) | 扫描代码库，推荐提取主题 | incoming/{repo} → 主题推荐列表 |
| [extract.md](extract.md) | 深入读源码，产出原始分析 | incoming/{repo} + topic → workspace/{analysis}.md |
| [distill.md](distill.md) | 去项目化，提炼为知识模块 | workspace/{analysis}.md → output/{module}/ 三件套 |
| [validate.md](validate.md) | 检查产出是否符合格式规范 | output/{module}/ → PASS / NEEDS FIXES |

## 执行顺序

scan → extract → distill → validate，严格串行。每一步的输出是下一步的输入。
