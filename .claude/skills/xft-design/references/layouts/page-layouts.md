# XFT Content Layouts

内容区布局资源。  
用于帮助 AI 在已经确定页面类型后，直接选取最接近的内容区骨架来组织区域，而不是从零拼页面主内容。

## 使用前提

1. 先读 `rules/page-types/`，确定当前需求属于列表页、表单页、详情页还是弹窗页。
2. 再读 `rules/page-structure/`，确认区域落位、先后顺序与冲突优先级。
3. 再从下面选择最接近的内容区布局资源，优先改写，不从零发明区域顺序。
4. 单个区域的真实实现继续优先继承 `references/blocks/`、`references/chrome/` 与 `assets/shells/`。

## 选择原则

- 先保主线清晰，再保视觉密度。
- 先选更简单的骨架，再增加分段和切换。
- 布局资源只承接内容区骨架，不承接壳层布局。
- 布局资源不能替代 `rules/` 的判断职责。
- 如果需求只需要局部区域，不必强行套整页内容区骨架。

---

## 列表页内容区

### Layout L1 — 标准列表页

适用：

- 顶部有筛选
- 结果区是表格或列表
- 有页面级结果操作
- 需要分页

骨架：

```html
<section data-layout="list-standard">
  <header><!-- page-header --></header>
  <section><!-- filter-bar --></section>
  <section><!-- table-toolbar --></section>
  <main><!-- table-region / result-panel --></main>
  <footer><!-- pagination --></footer>
</section>
```

关键关系：

- `filter-bar` 在 `table-toolbar` 之前
- `table-toolbar` 紧贴结果区
- `pagination` 跟随结果区，不上浮到头部

### Layout L2 — 轻筛选列表页

适用：

- 查询条件较少
- 结果操作不复杂
- 结果区仍然是主内容

骨架：

```html
<section data-layout="list-light-filter">
  <header><!-- page-header --></header>
  <section><!-- compact filter-bar --></section>
  <main><!-- table-region / result-panel --></main>
  <footer><!-- pagination --></footer>
</section>
```

关键关系：

- 查询条件可以轻量收束，但职责仍属于筛选区
- 不因为布局压缩而把筛选动作和结果操作混写

### Layout L3 — 无筛选列表页

适用：

- 不存在查询条件
- 页面主任务是结果浏览与页面级操作

骨架：

```html
<section data-layout="list-no-filter">
  <header><!-- page-header --></header>
  <section><!-- table-toolbar --></section>
  <main><!-- table-region / result-panel --></main>
  <footer><!-- pagination / supporting actions --></footer>
</section>
```

关键关系：

- 省略筛选区不等于省略结构层级
- 工具栏直接贴结果区，但职责仍仅限结果操作

### Layout L4 — 列表页带摘要条

适用：

- 列表页需要在结果区前给出轻量摘要
- 摘要用于帮助判断结果，不是详情主体

骨架：

```html
<section data-layout="list-with-summary">
  <header><!-- page-header --></header>
  <section><!-- filter-bar --></section>
  <section><!-- summary strip / stat row --></section>
  <section><!-- table-toolbar --></section>
  <main><!-- table-region --></main>
  <footer><!-- pagination --></footer>
</section>
```

关键关系：

- 摘要条属于结果辅助层，不得压过结果主体
- 摘要条与详情区不同，不承接单对象阅读主线

### Layout L5 — 列表页带双结果区

适用：

- 同一页需要主结果区 + 次结果区
- 例如主表格下方还有日志、明细或附属列表

骨架：

```html
<section data-layout="list-dual-result">
  <header><!-- page-header --></header>
  <section><!-- filter-bar --></section>
  <section><!-- table-toolbar --></section>
  <main>
    <section><!-- primary table-region --></section>
    <section><!-- secondary result-panel --></section>
  </main>
  <footer><!-- pagination --></footer>
</section>
```

关键关系：

- 主结果区必须先于次结果区
- 次结果区不能把主结果区挤成辅助内容

---

## 表单页内容区

### Layout F1 — 标准表单页

适用：

- 主任务是创建、编辑、配置或补录
- 提交动作清晰

骨架：

```html
<section data-layout="form-standard">
  <header><!-- page-header --></header>
  <main><!-- form-sections --></main>
  <footer><!-- footer-actions --></footer>
</section>
```

关键关系：

- `form-sections` 承担字段主线
- `footer-actions` 承担最终确认、保存、取消

### Layout F2 — 分段表单页

适用：

- 字段较多
- 需要按业务分区组织

骨架：

```html
<section data-layout="form-sectioned">
  <header><!-- page-header --></header>
  <main>
    <section><!-- form-section A --></section>
    <section><!-- form-section B --></section>
    <section><!-- form-section C --></section>
  </main>
  <footer><!-- footer-actions --></footer>
</section>
```

关键关系：

- 分区用于提高清晰度，不用于拆散流程
- 多个 `form-section` 仍服务同一提交主线

### Layout F3 — 表单页带说明摘要

适用：

- 提交前需要先给上下文说明
- 页面不是详情页，只是需要录入前说明

骨架：

```html
<section data-layout="form-with-summary">
  <header><!-- page-header --></header>
  <section><!-- summary / instruction block --></section>
  <main><!-- form-sections --></main>
  <footer><!-- footer-actions --></footer>
</section>
```

关键关系：

- 摘要只作为录入前说明，不承接详情阅读主线
- 说明区不应压过表单主区

### Layout F4 — 双栏表单页

适用：

- 左右存在明确主辅关系
- 一侧是主字段区，一侧是辅助信息、说明或预览

骨架：

```html
<section data-layout="form-two-column">
  <header><!-- page-header --></header>
  <main>
    <section><!-- primary form-sections --></section>
    <aside><!-- supporting panel / preview / notes --></aside>
  </main>
  <footer><!-- footer-actions --></footer>
</section>
```

关键关系：

- 主字段区必须是主视觉主体
- 辅助侧栏不承接最终提交流程

### Layout F5 — 内联查询式表单页

适用：

- 表单本身较短
- 字段适合更紧凑地横向组织

骨架：

```html
<section data-layout="form-inline-compact">
  <header><!-- page-header --></header>
  <main><!-- compact form-section / inline fields --></main>
  <footer><!-- footer-actions --></footer>
</section>
```

关键关系：

- 即便紧凑排列，字段关系仍稳定
- 不因为紧凑而把筛选区和正式表单混为一体

---

## 详情页内容区

### Layout D1 — 标准详情页

适用：

- 主任务是查看单条对象、结果或配置详情

骨架：

```html
<section data-layout="detail-standard">
  <header><!-- page-header --></header>
  <section><!-- summary block --></section>
  <main><!-- detail-sections --></main>
  <footer><!-- secondary actions / supporting info --></footer>
</section>
```

关键关系：

- `summary` 在 `detail-sections` 之前
- 摘要先给核心判断，再给展开细节

### Layout D2 — 详情页带内容切换

适用：

- 单对象详情有多个内容分组
- 需要切换日志、附件、记录等子视图

骨架：

```html
<section data-layout="detail-with-tabs">
  <header><!-- page-header --></header>
  <section><!-- summary block --></section>
  <section><!-- tabs --></section>
  <main><!-- detail panel by active tab --></main>
</section>
```

关键关系：

- `tabs` 只切换同一对象下的相邻内容
- 不把不同页面主任务塞进同一组 tabs

### Layout D3 — 详情页带侧边辅助区

适用：

- 主详情区之外需要展示状态、时间线、关联信息或操作提示

骨架：

```html
<section data-layout="detail-with-aside">
  <header><!-- page-header --></header>
  <section><!-- summary block --></section>
  <main>
    <section><!-- detail-sections --></section>
    <aside><!-- supporting detail panel / timeline / notes --></aside>
  </main>
</section>
```

关键关系：

- 主详情区是阅读主线
- 侧边辅助区只做补充，不替代主体

### Layout D4 — 详情页带流程记录

适用：

- 详情主任务之外，需要展示审批、处理、操作过程

骨架：

```html
<section data-layout="detail-with-log">
  <header><!-- page-header --></header>
  <section><!-- summary block --></section>
  <main>
    <section><!-- detail-sections --></section>
    <section><!-- process log / timeline --></section>
  </main>
</section>
```

关键关系：

- 流程记录属于详情辅助层，不应压过主详情区
- 日志区在主体详情之后展开

---

## 弹窗内容区

### Layout M1 — 标准弹窗

适用：

- 需要确认、轻量编辑或局部补录

骨架：

```html
<section data-layout="modal-standard">
  <header><!-- modal header --></header>
  <main><!-- modal body / form-section / detail-section --></main>
  <footer><!-- footer-actions --></footer>
</section>
```

关键关系：

- 头体脚三段稳定
- 主按钮只服务当前弹窗任务

### Layout M2 — 结果提示型弹窗

适用：

- 核心任务是确认结果、警告或下一步指引

骨架：

```html
<section data-layout="modal-result">
  <header><!-- modal header --></header>
  <main><!-- result message / supporting note --></main>
  <footer><!-- footer-actions --></footer>
</section>
```

关键关系：

- 正文以结果表达为主，不扩成复杂表单
- 底部动作数量保持克制

### Layout M3 — 表单型弹窗

适用：

- 需要在弹窗内完成轻量字段录入

骨架：

```html
<section data-layout="modal-form">
  <header><!-- modal header --></header>
  <main><!-- form-section --></main>
  <footer><!-- footer-actions --></footer>
</section>
```

关键关系：

- 字段数量保持克制
- 若字段过多，优先升级为抽屉或整页

### Layout M4 — 详情型弹窗

适用：

- 需要在覆盖层内快速查看单对象关键信息

骨架：

```html
<section data-layout="modal-detail">
  <header><!-- modal header --></header>
  <main>
    <section><!-- summary block --></section>
    <section><!-- detail-section --></section>
  </main>
  <footer><!-- footer-actions / close action --></footer>
</section>
```

关键关系：

- 弹窗内的详情仍保持短主线
- 不在弹窗内展开成长详情页

---

## 组合节奏

当不确定时，优先遵守：

1. 列表页：`header -> filter -> toolbar -> result -> pagination`
2. 表单页：`header -> form -> footer-actions`
3. 详情页：`header -> summary -> detail`
4. 弹窗页：`header -> body -> footer-actions`

不要连续叠加多个同层辅助区。  
不要让 tabs、summary、toolbar 同时争夺主内容区入口。  
不要让布局资源替代 `rules/` 对页面类型的判断。
