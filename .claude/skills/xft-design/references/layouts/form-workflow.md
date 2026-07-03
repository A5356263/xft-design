# Form Workflow Layout

## 1. 定位

用于企业 B 端创建、编辑、提交、配置类页面的主内容区骨架。

该 layout 只定义表单主线，不定义具体字段控件实现。

## 2. Use When

适用于：

- 主任务是创建、编辑、提交、配置或补录信息。
- 页面主体由字段输入、字段分组、确认动作构成。
- 用户需要完成一个明确提交结果。

## 3. Must Not

禁止：

- 不承载批量结果浏览主线。
- 不把查询筛选区误写成表单主流程。
- 不把最终提交动作拆散到多个无关区域。
- 不在表单中混入不相关的数据列表主体。

## 4. Region Order

默认顺序：

```text
header -> form sections -> footer actions
```

可裁剪：

- 表单较短时，可收束为一个 form section。
- 表单较长时，可拆为多个 form section。
- 若存在步骤流程，可在 form sections 之前增加 step indicator，但不改变表单主任务。
- 若底部动作需要吸底，由具体 block 或 shell 能力承接，不在 layout 层定义实现。

## 5. Allowed Changes

允许改写：

- section 数量。
- 字段数量。
- 字段分组。
- 帮助说明。
- 校验说明文案。
- 提交、取消、保存等动作文案。

默认不改：

- 字段 label + control 基础关系。
- footer actions 作为最终动作区的位置。
- 控件尺寸、状态、错误样式。
- 表单提交主线。

## 6. Block Mapping

推荐映射：

- header：`references/blocks/page-header.html`
- form sections：`references/blocks/form-section.html`
- footer actions：`references/blocks/footer-actions.html`

如果对应 block 不存在，应优先补 block，而不是在 layout 中写完整控件实现。

## 7. HTML Skeleton

```html
<div class="xftv0-layout xftv0-layout-form-workflow">
  <section data-region="header">
    <!-- PAGE_HEADER_BLOCK -->
  </section>

  <section data-region="form-sections">
    <!-- FORM_SECTION_BLOCK -->
  </section>

  <section data-region="footer-actions">
    <!-- FOOTER_ACTIONS_BLOCK -->
  </section>
</div>
```

## 8. Checklist

生成后至少检查：

- 页面是否围绕一个明确提交任务展开。
- form sections 是否只承载录入、编辑、配置相关字段。
- footer actions 是否承担最终确认、保存、取消等动作。
- 是否没有把结果列表主体误放进表单主线。
