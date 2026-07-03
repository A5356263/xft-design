# 表格工具栏规则

## 1. 规则标识

- `Rule ID`：`MODULE.TABLE_TOOLBAR`
- 适用范围：列表页表格上方工具栏、结果区顶部操作栏

## 2. 触发条件

- 当前区域承担结果集相关的页面级操作职责
- 区域与表格、列表或结果区直接关联

## 3. 结构关系

必须：

- 表格工具栏只承载结果集相关操作，不承载查询字段主体。
- 主操作、次操作、批量操作可以同区组织，但必须保持明确分层。
- 工具栏中的操作必须直接作用于当前结果区，而不是全局系统设置。
- 页面主按钮唯一性仍受页面级一致性约束，不因工具栏存在而失效。

## 4. 禁止事项

- 禁止把完整筛选字段系统写入表格工具栏。
- 禁止把单条记录详情内容写入表格工具栏。
- 禁止把最终表单提交动作误写成表格工具栏主操作。
- 禁止让多个同层主按钮竞争当前窗口主任务。
- 禁止把表格工具栏误写成筛选区。
- 禁止在规则层重写真实 class 名和完整 HTML 实现。

## 5. 条件分支

- 若只有少量页面级操作，可以不做复杂分组。
- 若存在批量操作，必须与普通页面操作保持职责区分。
- 若当前区域主任务是查询条件输入，不套用本规则，优先判断是否属于 `filter-bar`。

## 6. Reference Binding

- Primary Reference：`references/blocks/action-bar.html`
- Related Reference：`references/blocks/table-region.html`
- Required Boundaries：
  - `rules/asset-boundaries/reference-rewrite-boundaries.md`
  - `rules/asset-boundaries/component-baselines.md`

## 7. Runtime Contract

默认不要求 runtime。

若存在更多操作、下拉显隐或弹层打开能力，只能使用 `runtime/README.md` 中已声明的契约。

## 8. Checklist Binding

- `checklists/page/page-consistency.md`

## 9. 失败回退

- 无法确认是否属于表格工具栏时，不强行套用本规则。
- 无法确认某个动作是否属于结果集操作时，优先不放入工具栏。
