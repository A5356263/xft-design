---
name: xft-design
version: "16"
description: 基于页面组织规则、区域职责规则、稳定参考资产与设计系统，直接生成企业 B 端 HTML 高保真原型。
---

# XFT 设计技能

## 定位

本技能用于生成企业 B 端页面、弹层与局部区域的高保真 HTML 原型。

本技能不是：

- 模板检索系统
- 模板分配系统
- slot 填空系统
- schema 编译主线
- React 组件装配器
- 运行时组件库集成器

更准确地说：

> 系统先提供稳定的页面壳、内容骨架、功能模块、设计系统与轻交互契约，AI 再根据需求去选择、组合、裁剪、改写这些预制资产，输出页面原型。

这里的“改写”指的是：

> AI 先读取页面类型、页面组织、区域职责、模块边界与改写边界，再在稳定资产上做需求相关调整。

不是：

- 先命中模板再填空
- 先找相似块再机械套用
- 先自由生成再回头补样式

## 生成总纲

- `Design Spec` 或用户需求先决定本次有哪些界面设计对象要生成。
- `rules/` 决定这些对象如何组织。
- `references/` 提供稳定代码起点；匹配到稳定资产时，直接从资产代码起稿。
- `design-systems/` 提供视觉基线。
- `runtime/` 负责公共轻交互。
- 页面本地 JavaScript 只负责当前页面确定性业务状态。

## 执行模式：复制后修改

本技能的核心工作方式是**复制后修改**，不是参考后重写。

**正确做法（复制后修改）：**
1. 读取资产代码 → 原样写入输出文件，一个字符都不改
2. 在输出文件中找到 `<!-- EDITABLE -->` 区域
3. 只在 EDITABLE 区域内做需求相关的内容替换
4. FROZEN 区域保持与资产原文完全一致

```html
<!-- 输出文件中的 FROZEN 区域必须与资产原文逐字符一致 -->
<style>
  .xftv0-surface {
    background: var(--card-bg);        /* ← 与资产原文一致 */
    border: 1px solid var(--border-default);  /* ← 与资产原文一致 */
    border-radius: var(--radius-lg);   /* ← 与资产原文一致 */
    padding: var(--space-6);           /* ← 与资产原文一致 */
  }
</style>
```

**错误做法（参考后重写）——严禁：**
- 读完资产代码后，自己写一套"类似但不同"的 CSS
- 把 `var(--card-bg)` 改成 `#ffffff` 或 `var(--color-container-bg-neutral-bright)`
- 把 `var(--space-6)` 改成 `24px` 或 `var(--spacing-6)`
- 把 `var(--radius-lg)` 改成 `12px` 或 `8px`
- 自创 class 名（如 `.my-card`、`.content-area`）代替资产 class
- 以"看起来更好"或"适配需求"为由修改 FROZEN 区域的 CSS 属性值

```html
<!-- ❌ 错误示例：AI 自己重写了一套，没有复制资产 -->
<style>
  .my-card {
    background: #ffffff;          /* ← 硬编码，没用 token */
    padding: 20px;                /* ← 自创间距，没用 token */
    border-radius: 8px;           /* ← 自创圆角，没用 token */
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);  /* ← 自创阴影 */
  }
</style>
```

## 工作流

### Step 0：确定生成对象

读取用户需求或 `Design Spec`，列出本次明确要求生成的全部界面设计对象。

界面设计对象包括：

- 独立页面
- 页面所属的 Modal / Drawer
- 明确要求生成的独立区域
- 同一界面中的关键业务状态

默认生成 `Design Spec` 中被明确描述为设计对象的全部对象；只有明确标记"不生成"的内容排除。
不得使用"主生成 / 关联生成"重新划分需求范围。

以下内容不自动视为界面设计对象：

- 纯背景事实
- 外部系统名称
- 仅被提到的跳转目标
- 非界面实体
- 未被描述为设计对象的流程上下文

### Step 1：确定页面结构

读取 `rules/page-structure.md`，完成以下决策：

1. 确定页面类型（列表管理 / 表单 / 详情 / 弹窗）。
2. 确定区域列表（按页面类型的主线结构列出本次页面包含的区域）。
3. 确定页面壳选择（admin-side-shell 或 admin-top-shell）。

若存在冲突，按 `rules/page-structure.md` 末尾的冲突优先级处理。

若当前页面涉及特定模块（筛选区、操作区、详情区、弹层），读取 `rules/modules.md` 中对应章节，确认该模块的结构关系和禁止事项。

### Step 2：确定改写边界

读取 `rules/rewrite-boundaries.md`，明确：

- 当前页面的每个区域中，哪些内容属于需求变量（允许改写）。
- 哪些内容属于实现常量（不可改写）。
- 在什么条件下允许突破冻结。

同时读取 `rules/rewrite-examples.md`，了解最常见的改写错误，避免在 Step 4 中重蹈覆辙。

### Step 3：读取资产基线

**优先读取 `references/assembled/` 下的预组装文件。** 若匹配到预组装文件（如 `admin-shell-complete.html`），直接复制该文件获得完整 shell + topbar + sidebar + page-tabs，跳过对应的单独资产读取。

然后按当前页面涉及的区域，依次读取：

1. 对应的 `references/layouts/` 文件，获取主内容区骨架和资产映射关系。
2. 若未使用预组装文件：`references/shells/` → `references/chrome/` 获取页面壳和框架级界面块。
3. 对应的 `references/blocks/` 文件，获取业务区域块代码。
4. 先读取 `references/asset-catalog.md` 了解全部可用资产。再读取对应的 `references/components/ant/` 下 component.html 获取实现代码。
5. `design-systems/` 下相关文件，获取 token 和视觉边界。
6. `runtime/README.md`，获取可用交互契约。

只读当前页面涉及的资产，不读全集。layout 文件的 "Asset Mapping" / "Block Mapping" 节列出了需要读取的具体资产文件。

### Step 4：生成 HTML

对每个待生成界面对象，分两个阶段执行。**两个阶段不可合并、不可跳过、不可交叉执行。**

---

#### Phase A — 纯搬运

**目标：把匹配到的资产代码原样写入输出文件。不思考、不判断、不改任何一个字符。**

对 Step 3 确定的资产清单中的每个文件，执行以下操作：

1. 读取资产文件的全部代码（`<style>` + HTML + `<script>`）。
2. 将代码原样写入输出文件。不做任何修改——不改 class 名、不改属性值、不改注释、不调整格式。
3. 包括 FROZEN 区域和 EDITABLE 区域全部原样写入。EDITABLE 区域中的示例内容也原样写入，Phase B 再替换。

一口气搬完清单中所有资产，中间不停顿、不逐个验证。FROZEN 完整性统一在 Phase B 结束后由 Loop 3 兜底。

**补搬**：Phase B 合成时如果发现需要额外资产（如合成到一半才确定需要某个 modal），允许暂停 Phase B → 复制该资产到输出文件 → 继续 Phase B。这是受控的例外，不是打破 Phase 分离。

---

#### Phase B — 定向修改

**目标：只在 EDITABLE 区域内做需求相关的内容替换。FROZEN 区域碰都不碰。**

1. 在输出文件中定位所有 `<!-- EDITABLE -->` 区域。
2. 在 EDITABLE 区域内，按需求做内容替换：改字段名称、字段数量、文案、数据行等。
3. 按当前 layout 骨架的 Composition 规则，在资产之间用 `.xftv0-surface` 包裹区域组，用 `.xftv0-wrapper` 控制内部间距。合成层的所有样式必须使用 `design-systems/token-recipes.md` 中的 token。
4. 扫描同一可视视窗内的所有主按钮（`.xft-btn-primary`、`.btn-primary`、`.xftv0-button-primary`）。只保留 1 个 primary，其余去掉 primary class 降为默认按钮。优先级：弹窗确认按钮 > action-bar 主操作 > filter 查询按钮。

> **Loop 2 — Token 合规扫描**
>
> Phase B 完成后，全页面扫描合成层和 EDITABLE 区域的 CSS：
> 1. 检查是否存在硬编码颜色值（如 `#fff`、`#333`、`rgba(0,0,0,...)`）。
> 2. 检查是否存在硬编码间距值（如 `16px`、`20px`、`24px`）。
> 3. 检查是否存在硬编码圆角值（如 `8px`、`6px`）。
> 4. 发现硬编码值 → 替换为对应的 token 变量（查 `design-systems/token-recipes.md`）。
> 5. 通过标准：合成层和 EDITABLE 区域零硬编码值。
>
> **硬规则**：FROZEN 标记内的内容不扫描、不修改。即使 FROZEN 内存在硬编码值也跳过（FROZEN 的 token 合规由资产原文保证，不由 Loop 2 负责）。
>
> **迭代上限**：最多 2 轮。第 2 轮仍有硬编码值 → 停下来在输出文件末尾标注 `<!-- TOKEN_CHECK: 未通过，剩余问题 [列出] -->`，不继续循环。

> **Loop 3 — FROZEN 完整性回验**
>
> Token 合规扫描完成后，重新验证所有 FROZEN 区域。**验证方式：重新生成，不是对比。**
> 1. 重新读取每个资产的原文。
> 2. 以 FROZEN 标记为完整单位，将输出文件中对应的 FROZEN 区域**整体重新输出一次**（从资产原文重新生成该 FROZEN 块的全部内容，覆盖输出文件中的对应位置）。
> 3. 替换时只替换 FROZEN 标记之间的内容，不动 EDITABLE 标记之间的内容。
> 4. 最多迭代 2 轮。第 2 轮仍有问题 → 停下来标注 `<!-- FROZEN_CHECK: 未通过，受影响资产 [列出] -->`，不继续循环。
>
> 此 Loop 防止 Phase B 修改 EDITABLE 区域时"顺手"改了 FROZEN 代码。采用"重新输出"而非"对比差异"，因为 LLM 的生成任务比判别任务更可靠。

---

#### 约束

**FROZEN 区域（Phase A 和 Phase B 均不可修改）：**

- 不新增 CSS 规则。
- 不修改已有 CSS 的属性值。
- 不添加装饰性元素。
- 不以"看起来更好"或"适配需求"为由修改任何 FROZEN 区域的代码。

**合成层（资产之间的包裹和组合）：**

- 必须按当前 layout 骨架的 Composition 规则，使用 `.xftv0-surface` 包裹区域组。
- 合成层的所有样式必须使用 `design-systems/` 的 token，禁止硬编码值。
- 合成层禁止自创 CSS class（使用 `.xftv0-surface`、`.xftv0-surface--nested`、`.xftv0-wrapper`）。
- 合成层禁止添加装饰性元素。

**全局：**

- 页面对象必须完整生成页面。非页面对象不主动扩成整页。
- 已有稳定资产优先继承，不重写同职责第二套实现。
- 最终产物统一输出到项目根目录 `outout/`。
- 全页面禁止自创 CSS class。有资产的区域用资产 class；无资产的区域优先复用 overlay / component 已有的 class（如 `.xftv0-inline-note`、`.xftv0-checkbox-group`、`.xftv0-tag-row`、`.xft-btn`、`.xft-tag`），配合 token inline style 组织内容。仅在已有 class 确实无法覆盖时允许新建，新建 class 必须使用 token 变量。

**无匹配资产的区域：**

按 `rules/page-structure.md` 的区域规则 + `design-systems/` 的 token 体系直接生成。此情况下不受 EDITABLE/FROZEN 约束（因为没有资产可继承），但必须优先复用当前页面已加载的 overlay / component class，不足时才允许新建 class。新建 class 必须使用 token 变量，禁止硬编码值。

**Loop 不覆盖的内容：**

- **页面好不好看**：Loop 2 只检查 token 是否使用了变量，不检查视觉节奏、间距韵律、层级关系是否合理。Loop 3 只检查 FROZEN 代码是否与原文一致，不检查布局是否正确。页面好不好看取决于 Phase B 的合成质量——即 AI 对 layout Composition 规则的执行程度，不取决于 Loop 的检查结果。
- **交互有没有乱写**：当前技能生成静态 HTML，交互行为由 runtime 层处理。Loop 不验证交互是否正确。如果 AI 在 EDITABLE 区域改了控件结构导致交互异常，应通过 rules/ 和组件资产中的 data-* 属性约定来约束，不通过 Loop 兜底。
- **内容是否匹配需求**：AI 是否正确理解了 PRD、是否选了合适的资产、是否组织了正确的信息架构——这些是推理层面的事，Loop 不检查。

**Loop 的真正价值**：确保 FROZEN 代码不被篡改 + 确保合成层不出现硬编码值。这两件事是机械可判定的，所以用 Loop 兜底。其余维度靠规则本身的完整度和 AI 的推理能力。

### Step 5：交互接入

交互职责按三层处理：

- 公共轻交互使用 `runtime/basic-interactions.js`（tabs、collapse、menu、overlay、disclosure、switch、anchor）。
- `references/` 本地脚本只做只读适配（已在 FROZEN 区域中，不修改）。
- 页面本地 JavaScript 只负责当前页面确定性业务状态。

页面本地 JavaScript 只允许三种操作：

- 调用 `runtime/` 提供的函数或 data-* 契约。
- 切换 DOM 元素的 class 或 data-* 属性。
- 响应 `runtime/` 派发的事件。

页面本地 JavaScript 不得：

- 重写 Runtime 已有能力。
- 新增公共状态框架。
- 伪造真实网络、数据库、权限服务或真实后端过程。
- 使用 fetch、setTimeout 模拟异步操作。
- 实现自定义路由跳转逻辑。

### Step 6：自检与输出

读取以下清单，逐项自检并修正：

- `references/ui-review.md`（**P0 必须全部通过，P1 应该通过**）
- `checklists/modules/`
- `checklists/page/`
- `checklists/demand/`

重点验证（在现有 checklist 基础上新增的检查项，详见任务 E）：

- FROZEN 区域代码是否未被修改（对比资产原文）。
- CSS 变量名和值是否与资产一致。
- 是否只修改了 EDITABLE 区域内的内容。

自检通过后，按独立页面分别输出最终 HTML。

## 输入

本技能读取：

- 用户需求 / `Design Spec`
- `design-systems/`
- `rules/`
- `references/`
- `runtime/`
- `assets/`
- `test-inputs/`（用于固定测试输入时）

## 输出

默认输出为：

- 可预览的 HTML
- 遵循 `design-systems/` 的样式
- 公共轻交互使用 Runtime
- 需求特有业务状态使用页面本地 JavaScript
- 满足对应 `checklists/` 的结构、视觉与交互自检
- 全部文件统一落到项目根目录 `outout/`

输出约束：

- 按独立页面分别输出 HTML
- 页面所属弹层与页面内状态保留在所属页面文件中
- 不把多个独立页面合并成一个超级 HTML

## 生成前确认

- `Design Spec` 中的界面设计对象是否都已纳入输出，且只排除了明确不生成的内容？
- 有稳定资产的部分是否真的复制了资产代码（不是自己重写了一套相似的）？
- FROZEN 区域代码是否与资产原文一致？
- 当前实现是否保持了需求业务语义，没有为了迁就资产或 Runtime 改写需求？
- **合成层是否按 layout 骨架的 Composition 规则包裹了 Surface？所有合成层样式是否使用了 token？**

## 资产边界

### `design-systems/`

负责：

- 视觉 token
- 间距尺度
- 排版规则
- 组件尺寸规则
- 产品视觉语言

不负责：

- 页面结构组织
- 区域职责判断
- 布局组合决策

### `rules/`

负责：

- 页面类型判断
- 页面组织与区域落位
- 模块边界规则
- 资产改写护栏

不负责：

- 视觉样式实现
- 参考代码存档
- 轻交互实现
- 大部分稳定默认实现说明

### `references/`

负责：

- 稳定的页面壳
- 稳定的框架级界面块
- 内容区布局骨架资源
- 稳定的功能模块块
- 稳定的覆盖层参考
- 本地组件参考资产

这些文件的长期定位是：

> AI 允许拿来组合和改写的预制块资产。

同时它也承担一部分稳定默认实现职责，例如：

- menu / topbar / page-tabs 这类固定落位框架块
- 内容区默认区域顺序与组合骨架
- 区域默认骨架
- 稳定的字段排布写法
- 已验证过的动作区落位
- 不需要每次重新推理的结构默认值
- 已支持轻交互的默认接法

### `runtime/`

负责：

- 公共、重复、稳定的轻交互
- 稳定的 `data-*` 行为契约

### `assets/`

负责：

- 图标
- 图片
- Logo
- 插画
- 其他仅引用、不参与结构推理与改写的原始静态资源

### `test-inputs/`

负责：

- 固定 Skill 测试输入
- 保持测试口径一致

## 目录约束

当前技能目录只保留以下结构：

- `SYSTEM.md`
- `design-systems/`
- `assets/icons/`
- `checklists/`
- `runtime/`
- `references/`
- `rules/`
- `test-inputs/`

以下旧结构已废弃，不允许重新引入：

- 检索注册表
- 模板分配主线
- schema 编译
- slot 改写系统
- `foundation.css` 这类额外样式抽象层
- 额外的双入口说明文件

## 必读顺序

1. `rules/page-structure.md`
2. `rules/rewrite-boundaries.md`
3. `rules/rewrite-examples.md`
4. `rules/modules.md`（只读当前页面涉及的模块章节）
5. `references/layouts/` 下匹配的文件（**特别注意 Section 7.1 Composition**）
6. `references/shells/` 下匹配的文件
7. `references/chrome/` 下匹配的文件
8. `references/blocks/` 下匹配的文件
9. `references/asset-catalog.md`（**资产目录，了解全部可用资产**）→ 匹配的 `references/components/ant/` 下 component.html
10. `design-systems/token-recipes.md`（**合成层 token 配方，生成时直接查表**）
11. `design-systems/` 下其他相关文件
12. `runtime/README.md`
13. `checklists/` 下相关文件

## 不可违反的约束

- 不要重新引入模板检索与模板分发逻辑
- 不要把参考块当成必须命中的模板
- 不要把稳定资产块当成匹配目标
- 不要创建类似 `foundation.css` 的第二层样式抽象
- 不要在 `runtime/` 之外发明新的交互系统
- 不要让页面本地 JavaScript 演变成第二套 Runtime
- 不要为了“更聪明”不断叠加中间机制
- 不要让不同目录共同承担同一类决策职责

## 自检要求

- 页面组织方式必须匹配主任务
- 每个区域必须只有清晰职责
- 布局决策必须来自显式规则
- token 必须来自 `design-systems/`
- 视觉节奏不得偏离 `design-systems/`
- 公共轻交互必须走 `runtime/`
- 最终输出必须通过对应 checklist
