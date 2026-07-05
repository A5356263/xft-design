---
name: xft-design
version: "11.1"
description: 基于页面组织规则、区域职责规则、稳定参考资产与设计系统，直接生成企业 B 端 HTML 高保真原型。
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
- slot 填空系统
- schema 编译主线
- React 组件装配器
- 运行时组件库集成器

本技能也不是让 AI 从零发明控件的自由生成器。
更准确地说：

> 系统先提供稳定的页面壳、内容骨架、功能模块、设计系统与轻交互契约，AI 再根据需求去选择、组合、裁剪、改写这些预制资产，输出页面原型。

这里的“改写”指的是：

> AI 先读取页面类型、页面组织、区域职责、模块边界与改写边界，再在稳定资产上做需求相关调整。

不是：

- 先命中模板再填空
- 先找相似块再机械套用
- 先自由生成再回头补样式

## 生成总纲

- 先判断主任务，再判断页面类型、页面组织与区域职责。
- 先继承稳定资产，再做必要改写；不要先自由生成再回头对样式。
- 结构判断来自 `rules/`，稳定默认实现来自 `references/`，视觉基线来自 `design-systems/`，轻交互只来自 `runtime/`。
- 不做模板命中，不做 slot 填空，不做 schema 编译；按需求组合、裁剪、改写现有资产。

## 工作流

### Step 0

读取用户需求，先确定：

- 页面主任务与完整生成范围
- 必须出现的区域、状态与关键动作
- 主生成、关联生成与不生成边界

此时不得根据现有资产数量删减需求。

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

按生成目标读取 `references/` 下的相关资产：

- `shells/`
- `layouts/`
- `chrome/`
- `blocks/`
- `overlays/`
- `components/`

要求：

- 先判断资产职责是否匹配，再决定是否使用
- 不以“最像”为理由强套资产
- 找不到资产不得阻断生成
- 页面实际使用仓库已有组件时，必须读取并继承对应 `component` 基线
- 已有稳定资产可承接时，优先继承并改写对应资产
- 需要多个稳定资产组合时，先定结构关系，再组合资产
- 没有现成资产时，允许直接生成，但仍必须遵守 `rules/`、`design-systems/` 与 `runtime/`

这些文件是可信的默认实现，不是必须命中的模板；优先继承稳定资产，不重复发明同职责结构。

### Step 9

读取 `design-systems/`，应用 token、间距、排版、尺寸与视觉边界。

### Step 10

组合并改写页面 HTML。
要求：

- 优先组装整页
- 单区域生成视为整页主线下的局部裁剪能力
- 结构决策必须来自规则
- 资产块作为稳定底座，不作匹配目标
- 已有稳定资产优先继承，不重写同职责第二套实现
- 只改需求相关部分，不改无关稳定基线
- 内容变化默认不自动增加图标、装饰或额外结构
- 最终产物统一输出到项目根目录 `outout/`

### Step 11

仅接入 `runtime/basic-interactions.js` 已支持的轻交互。

- 不新增 Runtime 之外的状态脚本
- 不让 Reference 本地脚本与 Runtime 重复维护同一状态
- 静态回退时，同一时刻只展示一个当前状态
- 互斥状态不得同时可见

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

## 生成前自问

- 这个需求的主任务是什么，页面类型是否已经判断清楚？
- 需求要求的区域、状态和关键动作是否全部进入生成计划？
- 当前页面组织是否已有稳定资产可直接承接？
- 哪些内容属于需求改写，哪些属于必须继承的稳定基线？
- 页面使用已有组件时，是否已读取并继承对应组件基线？
- 是否把内容变化误升级成了额外图标、装饰或结构变化？
- 这次交互是否完全落在 `runtime/basic-interactions.js` 已声明能力内？当前方案是否重复实现了已有资产或重复维护了同一状态？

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

1. `rules/page-types/` 下相关文件
2. `rules/page-structure/page-organization.md`
3. `rules/page-structure/region-placement.md`
4. `rules/page-structure/priority-rules.md`
5. `rules/asset-boundaries/component-baselines.md`
6. `rules/asset-boundaries/reference-rewrite-boundaries.md`
7. `rules/modules/` 下相关文件
8. `references/shells/` 下相关文件
9. `references/chrome/` 下相关文件
10. `references/layouts/` 下相关文件
11. `references/blocks/`、`references/overlays/`、`references/components/` 下相关文件
12. `design-systems/` 下相关文件
13. `runtime/README.md`
14. `checklists/` 下相关文件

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
