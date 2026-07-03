# Layout References

本目录存放内容区布局骨架资源。

## 负责

- 主内容区内部的区域组织骨架
- 页面主线下的默认区域顺序
- 可直接改写的极简 HTML 结构示意

## 不负责

- 最外层页面壳
- topbar / sidebar / page-tabs 这类框架块
- 单个业务块的具体实现
- 完整整页实例

## 使用原则

- 这里的布局资源只承接内容区骨架，不承接壳层布局。
- 布局资源用于帮助 AI 更稳地组织页面主内容区，不替代 `rules/` 的判断职责。
- 真实区域实现仍优先继承 `references/blocks/` 与 `references/chrome/`。
