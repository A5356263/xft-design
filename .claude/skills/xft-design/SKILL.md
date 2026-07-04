---
name: xft-design
version: "11.0"
description: 基于页面组织规则、区域职责规则、稳定资产块与设计系统，直接生成企业 B 端 HTML 高保真原型。
---

# XFT 设计技能

## 定位

本技能用于生成企业 B 端页面的高保真 HTML 原型。

本技能同时支持：

- 单区域生成
- 整页生成

但主线优先以整页组装为目标。

本技能不是：

- 模板检索系统
- 模板分配系统
- slot 填充系统
- schema 编译主线
- React 组件装配器
- 运行时组件库集成器

本技能也不是让 AI 从零发明控件的自由生成器。

更准确地说：

> 系统先提供稳定的页面壳、区域块、设计系统和轻交互契约，AI 再根据需求选择、组合、改写这些预制资产，输出页面原型。

这里的“改写”必须理解为：

> AI 先读取页面组织规则、区域职责规则和布局硬规则，再以稳定资产块为可信底座进行精准改写。

不是：

- 先匹配最像的块再机械套用
- 先命中模板再填空
- 先找相似结构再局部替换文案

## 工作流

### Step 0

读取 `SYSTEM.md` 与用户需求，先判断页面主任务与生成范围。

### Step 1

读取 `rules/page-types/` 下相关文件，确定页面类型。

### Step 2

读取 `rules/page-structure/page-organization.md`，确定页面组织方式。

### Step 3

读取 `rules/page-structure/region-placement.md`，确定区域列表与区域职责。

### Step 4

读取 `rules/page-structure/priority-rules.md`，处理区域优先级、冲突与回退。

### Step 5

读取 `rules/asset-boundaries/component-baselines.md`，确定哪些内容属于实现常量，必须继承稳定基线。

### Step 6

读取 `rules/asset-boundaries/reference-rewrite-boundaries.md`，确定哪些 `references` 内容允许改写，哪些默认冻结。

### Step 7

按页面涉及的模块读取 `rules/modules/` 下的相关文件。

### Step 8

读取 `references/` 下的相关资产：

- `shells/`
- `layouts/`
- `chrome/`
- `blocks/`
- `overlays/`
- `components/`

这些文件是可信的预制资产，不是必须命中的模板。
其中稳定默认实现优先继承 `references/`，结构取舍仍由 `rules/` 决定。

### Step 9

读取 `design-systems/`，应用 token、间距、排版、尺寸与视觉边界。

### Step 10

组合并改写页面 HTML。

要求：

- 优先组装整页
- 单区域生成视为整页主线下的局部裁剪能力
- 结构决策必须来自规则
- 资产块只能作为稳定底座，不作为匹配目标
- 控件实现必须继承稳定基线，不自由重写
- 最终产物统一输出到项目根目录 `outout/`

### Step 11

仅接入 `runtime/basic-interactions.js` 已支持的轻交互。

### Step 12

读取 `checklists/` 下的相关清单，自检并修正：

- `checklists/modules/`
- `checklists/page/`
- `checklists/demand/`

### Step 13

输出最终 HTML。

## 输入

本技能读取：

- 用户需求
- `design-systems/`
- `SYSTEM.md`
- `rules/`
- `references/`
- `runtime/`
- `assets/`
- `test-inputs/`（用于固定测试输入时）

## 输出

默认输出为：

- 可预览的 HTML
- 遵循 `design-systems/` 的样式
- 仅使用 `runtime/basic-interactions.js` 支持的轻交互
- 满足对应 `checklists/` 的结构、视觉与交互自检
- 统一落到项目根目录 `outout/`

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

补充边界：

- 若某条信息主要用于避免 AI 写漂，而不是避免 AI 判断错，应优先沉到 `references/`

### `references/`

负责：

- 稳定的最外层页面壳
- 稳定的框架级界面块
- 内容区布局骨架资源
- 稳定的区域资产块
- 稳定的弹层参考
- 本地组件参考资料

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

不是：

- 硬匹配模板
- 必须命中的块
- 机械填空入口

### `runtime/`

负责：

- 预览级轻交互胶水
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

它是测试辅助层，不是核心知识资产层。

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

1. `SYSTEM.md`
2. `rules/page-types/` 下相关文件
3. `rules/page-structure/page-organization.md`
4. `rules/page-structure/region-placement.md`
5. `rules/page-structure/priority-rules.md`
6. `rules/asset-boundaries/component-baselines.md`
7. `rules/asset-boundaries/reference-rewrite-boundaries.md`
8. `rules/modules/` 下相关文件
9. `references/shells/` 下相关文件
10. `references/chrome/` 下相关文件
11. `references/layouts/` 下相关文件
12. `references/blocks/`、`references/overlays/`、`references/components/` 下相关文件
13. `checklists/` 下相关文件

## 不可违反的约束

- 不要重新引入模板检索与模板分发逻辑
- 不要把参考块当成必须命中的模板
- 不要把稳定资产块当成匹配目标
- 不要创建类似 `foundation.css` 的第二层样式抽象
- 不要在 `runtime/` 之外发明新的交互系统
- 不要为了“更聪明”不断叠加中间机制
- 不要让不同目录共同承担同一类决策职责
- 稳定性来自硬规则、稳定资产块和设计系统，不来自模板匹配

## 自检要求

- 页面组织方式必须匹配主任务
- 每个区域必须只有清晰职责
- 布局决策必须来自显式规则
- token 必须来自 `design-systems/`
- 视觉节奏不得偏离 `design-systems/`
- 交互能力不得超出 `runtime/`
- 最终输出必须通过对应 checklist
