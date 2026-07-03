# Rules

`rules/` 只负责帮助 AI 判断页面主线、区域组织、模块边界与资产改写边界。

## 目录分工

- `page-types/`：判断当前需求属于哪类页面主线。
- `page-structure/`：定义页面区域组织、区域落位与冲突优先级。
- `modules/`：定义具体模块何时使用、承担什么职责、哪些关系不能破坏。
- `asset-boundaries/`：定义基于 `references/` 改写时哪些能改、哪些默认不要改。
## 不负责

- 默认样式说明
- 默认轻交互实现说明
- 控件尺寸与状态的实现补课
- 参考资产内部的长篇实现讲解
- 生成完成后的最终验收
- 内容区布局骨架资源本身

这些稳定默认实现优先由 `references/`、`design-systems/` 和 `runtime/` 承接，其中内容区骨架资源优先由 `references/layouts/` 承接。

## 读取顺序

1. 先读 `page-types/`
2. 再读 `page-structure/`
3. 再读相关 `modules/`
4. 再按 `asset-boundaries/` 约束改写 `references/`
5. 生成完成后再读根目录 `checklists/`
