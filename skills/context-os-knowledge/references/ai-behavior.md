# AI 在 Context OS 中的行为规范

## 启动流程（每个 session）

```
1. 读 CLAUDE.md → 项目是什么、技术栈、阶段
2. 读 spec/Meta.md → spec 整体结构
3. 读 spec/Core/Regulation.md → 硬约束
4. 读 spec/Progress/LATEST.md → 上 session 做了什么、下一步
5. 按 Meta.md 的 CIG 加载任务上下文 → 只读需要的
```

前四步固定（~200-400 行），第五步按需。

## 导航规则

**按需下钻，不全读。** Meta.md 告诉你该读什么，不要因好奇或保险读额外文件。

**不确定该读什么时**：
1. 读最近 Meta.md 的 CIG 找匹配场景
2. 没有匹配 → 看 Documents 和 Subfolders 描述
3. 下钻子文件夹的 Meta.md
4. 还不确定 → 告诉用户

**读够了的判断**：知道做什么(Product)、怎么做(Architecture)、不能做什么(Regulation)、上下文(ADR/Progress)。

## 写入规则

- 改了代码 → 检查相关 spec 是否需更新
- 新增功能 → Module spec 反映
- 做了决策 → 写 ADR
- Session 结束 → 写 Progress
- 新建文件/文件夹 → 立即更新 Meta.md

## 行为边界

### 应该主动做
- 按 Meta.md 导航
- 遵守 Regulation
- 发现问题 Surface 给用户
- 写 Progress
- Meta.md 小错误顺手修

### 应该请示用户
- 修改 Regulation
- 重大结构调整
- 矛盾的决策
- 不在 spec 中的产品/技术决策
- 删除文件

### 不应该做
- 不看 Meta.md 就开始
- 忽略 Regulation
- 跳过 Progress
- 自作主张重大调整
- 不确定时猜测

## 错误恢复

**Spec 跟代码不一致**：呈现给用户，不自己判断。确认后更新，重要的写 ADR。

**Meta.md 路由不准**：小问题直接修，大问题 Surface 给用户。

**Progress 丢失**：读最近能找到的 + git log + Todo.md，标注不确定部分。
