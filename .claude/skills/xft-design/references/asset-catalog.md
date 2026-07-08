# 资产目录

本文件列出所有可用的预制资产，供 Phase A 搬运时查阅。

**重要声明：本目录是资产说明书，不是资产分配表（非硬匹配）。**
- 只描述"有什么、干什么用"，不规定"你应该用哪些"。
- 真实需求中，资产不可能 100% 覆盖所有场景。未列出的功能区域，AI 按 `rules/` + `design-systems/` 自行生成。
- 禁止用不匹配的资产代替缺失资产。如果现有资产不适用于当前需求，不要用错误的资产凑合——直接按规则自行生成。

---

## 预组装壳（assembled/）

已拼合的完整页面壳，复制 1 个文件即获得 shell + topbar + sidebar + page-tabs。

| 文件 | 说明 |
|------|------|
| `assembled/admin-shell-complete.html` | 侧边导航壳：admin-side-shell + topbar + sidebar-menu + page-tabs 已拼合，含完整 token。FROZEN = 壳结构 + 样式，EDITABLE = 菜单项、页签名称、用户信息、弹层区域。 |
| `assembled/admin-top-shell-complete.html` | 顶部导航壳：admin-top-shell + topbar + page-tabs 已拼合，含完整 token。FROZEN = 壳结构 + 样式，EDITABLE = 导航入口、页签名称、用户信息、弹层区域。 |

---

## 页面壳（shells/）

若已使用预组装壳，跳过此节。

| 文件 | 说明 |
|------|------|
| `shells/admin-side-shell.html` | 侧边导航页面壳。提供 topbar/sidebar/page-tabs/content/overlay 五个 slot。含 .xftv0-surface / .xftv0-wrapper 基础样式。 |
| `shells/admin-top-shell.html` | 顶部导航页面壳。提供 topbar/content/overlay 三个 slot。含 .xftv0-surface / .xftv0-wrapper 基础样式。 |

---

## 框架级界面块（chrome/）

若已使用预组装壳，跳过此节。

| 文件 | 说明 |
|------|------|
| `chrome/topbar.html` | 顶部导航栏。品牌名 + 企业切换 + 应用中心 + 全局搜索 + 消息/帮助 + 用户信息。使用自有 --xftv0-topbar-* 变量。 |
| `chrome/sidebar-menu.html` | 左侧菜单。支持一级项、分组折叠、二级项、active 状态。 |
| `chrome/page-tabs.html` | 页面页签栏。支持多页签、关闭按钮、前进/后退/更多操作。 |

---

## 业务区域块（blocks/）

| 文件 | 说明 |
|------|------|
| `blocks/filter-bar.html` | 筛选条件区域。支持展开/收起、重置、查询按钮。内含多种筛选控件（输入框、选择器、日期选择器等）。 |
| `blocks/action-bar.html` | 操作区域。支持主按钮、默认按钮、文字按钮、危险按钮、批量操作。 |
| `blocks/result-panel.html` | 结果展示区。支持空状态、加载态、数据展示。 |
| `blocks/detail-section.html` | 详情字段排布。两列/三列布局，label-value 对。 |
| `blocks/page-header.html` | 页面标题区。标题 + 可选操作按钮。 |
| `blocks/footer-actions.html` | 页面底部固定操作区。 |

---

## 组件（components/ant/）

每个组件目录下只有 `component.html` 一个文件，包含完整的样式和 HTML 结构。

### button
按钮组。含 primary / default / text / danger 四种类型。默认中号。主按钮只用于当前窗口主任务，次级动作默认降级。
- 可改：文案、图标、有无前后缀、局部并排关系。
- 不改：尺寸档位、状态表现、基础视觉层级。

### datepicker
日期选择器。用于日期、日期范围、日期时间的结构化选择。属于输入框族扩展控件。
- 可改：placeholder、显示格式、日期类型、范围模式、局部宽度。
- 不改：触发器与面板基础关系、尺寸档位、选中层级。

### drawer
抽屉。右侧全高容器，保留当前页面上下文完成临时任务。宽度档位 480/740/1060/1200。
- 可改：标题、body 内容、宽度档位、底部动作文案。
- 不改：右侧贴边、全高关系、header/body/footer 结构、overlay 契约。

### form
表单。用于录入、编辑、配置。负责组织字段项、字段关系、帮助/错误信息。不承担纯详情展示。查询筛选用 filter-bar。
- 可改：字段数量、字段类型、水平/垂直布局、字段分组、帮助/错误文案。
- 不改：label+control 基础关系、必填层级、控件默认档位。

### input
输入框。单行文本、数字、密码等自由输入。是表单与筛选区最基础的录入控件。
- 可改：placeholder、默认值、输入类型、前后缀、清除入口、局部宽度。
- 不改：尺寸档位、状态表现、基础边框与焦点反馈。

### modal
弹窗。遮罩聚焦的临时任务、确认动作与轻量表单。宽度档位 480/740/1060/1200。header+body+footer 三段结构。
- 可改：标题、body 内容、宽度档位、底部动作文案。
- 不改：overlay 层级关系、header/body/footer 结构、body 滚动方式、footer 位置。

### pagination
分页。多页结果浏览与页码切换。属于结果区导航控件。
- 可改：总数字段、页码数量、是否显示页大小切换、局部布局对齐。
- 不改：当前页高亮层级、上一页/下一页基础关系。

### select
选择器。从预定义选项集合中完成结构化选择。替代自由输入，不承担开放文本录入。
- 可改：placeholder、选项文案/数量、分组结构、多选标签、局部宽度。
- 不改：尺寸档位、触发器与面板基础关系、状态表现。

### table
表格。结构化结果数据展示。负责数据展示、行列结构、选择状态和表格内部操作。
- 可改：列数量/标题、行数据、列宽、选择列、行操作、单元格内容类型、空/加载状态。
- 不改：表头与表体基础关系、密度档位、行 hover/selected 状态基线。

### tabs
标签页。同一内容区域内切换不同视图或内容分组。是区域内切换控件，不承担全局导航。
- 可改：标签数量/文案、line/card 形态、是否可关闭、局部宽度。
- 不改：导航栏与内容区基础关系、激活层级、切换语义。

### tag
标签。最小粒度的状态、分类与结果标记。辅助识别，不承担主操作或导航。
- 可改：文案、状态语义、是否可关闭、是否带前置图标。
- 不改：标准尺寸、基础圆角、状态层级。

---

## 覆盖层（overlays/）

| 文件 | 说明 |
|------|------|
| `overlays/copy-modal.html` | 复制操作弹窗示例。含 overlay 遮罩 + modal 结构 + footer 操作。 |

---

## 布局骨架（layouts/）

按页面类型选择对应的 layout 文件。layout 文件定义主内容区的区域组织和资产映射。

| 文件 | 适用页面类型 |
|------|-------------|
| `layouts/list-management.md` | 列表管理页（筛选+操作+表格+分页） |
| `layouts/form-workflow.md` | 表单页（字段录入+提交） |
| `layouts/detail-reading.md` | 详情阅读页（字段展示） |
| `layouts/dashboard-overview.md` | 工作台/概览页（多卡片聚合） |
| `layouts/master-detail.md` | 主从详情页（列表+详情联动） |
| `layouts/modal-task.md` | 弹窗任务页（确认/补录/选择） |
