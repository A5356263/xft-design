# 表单区块规则

## 1. 规则标识

- `Rule ID`：`MODULE.FORM_SECTION`
- 适用范围：整页表单、弹窗表单、配置区块、信息录入区块

## 2. 触发条件

- 当前区域承担字段录入、编辑、配置或补录职责
- 区域内由多个字段项、字段分组、说明信息或局部动作组成

## 3. 结构关系

必须：

- 表单区块必须承载录入或配置相关字段，不得退化成纯展示摘要区。
- 同一字段项必须保持 `label + control` 的基础关系。
- 同一组字段可以分组，但字段分组仍需服务同一表单任务。
- 帮助信息、校验信息、补充说明必须依附对应字段或对应字段组。

## 4. 禁止事项

- 禁止把结果列表主体、详情摘要主体或批量操作区写成表单区块。
- 禁止把最终提交流程拆散到多个无关区域。
- 禁止把字段标签、控件、说明信息写成互相脱离的并列内容块。
- 禁止在规则层重写真实 class 名和完整 HTML 实现。

## 5. 条件分支

- 字段较少时，可以收束为单个表单区块。
- 字段较多时，可以拆成多个 section，但仍服务同一表单主线。
- 若当前区域只是查询条件输入，不套用本规则，优先判断是否属于 `filter-bar`。

## 6. Reference Binding

- Primary Reference：`references/blocks/form-section.html`
- Required Boundaries：
  - `rules/asset-boundaries/reference-rewrite-boundaries.md`
  - `rules/asset-boundaries/component-baselines.md`

## 7. Runtime Contract

默认不要求 runtime。

若表单区块内包含展开收起、开关、弹层选择等能力，只能使用 `runtime/README.md` 中已声明的契约。

## 8. Checklist Binding

- 若存在对应表单模块 checklist，则绑定对应文件。
- 若暂无模块 checklist，则至少使用 `checklists/page/page-consistency.md` 做页面级检查。

## 9. 失败回退

- 无法确认是否属于表单区块时，不强行套用本规则。
- 无法确认字段是否需要分组时，优先保持单主线与少分组。
